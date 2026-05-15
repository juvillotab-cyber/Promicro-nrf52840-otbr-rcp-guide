# Guía de troubleshooting: OTBR + nRF52840 RCP (nice!nano)

## Arquitectura de referencia

```
Raspberry Pi 4 Model B
├── Docker
│   └── OTBR (openthread/border-router:latest)
│       ├── network_mode: host
│       ├── otbr-agent
│       └── ot-ctl (CLI)
│
└── Adafruit nice!nano (nRF52840)
    ├── Firmware: Zephyr 4.4.0 + OpenThread coprocessor (RCP)
    ├── Board: promicro_nrf52840/nrf52840/uf2
    ├── Bootloader: Adafruit UF2 (0x0 - 0x25FFF)
    ├── App offset: 0x26000
    ├── USB stack: USB_DEVICE_STACK_NEXT + USBD_CDC_ACM_CLASS
    ├── VID/PID: 2FE3:0004
    ├── Protocolo: Spinel HDLC sobre UART CDC ACM
    └── Baudrate: 115200
```

## Tabla cronológica de errores y soluciones

| # | Error / Síntoma | Causa raíz | Solución |
|---|----------------|-----------|----------|
| 1 | `Failed to start web server on 127.0.0.1:8080: Address already in use (errno 98)` | ThingsBoard Edge ocupaba el puerto 8080 | Se deshabilitó la web UI de OTBR y se movió Edge a 8082 |
| 2 | `ls: cannot access '/dev/ttyACM*': No such file or directory` | Dongle no detectado por Linux (posible cable de solo alimentación, o bootloader inactivo) | Verificar `lsusb`, `dmesg -w`, reconectar dongle |
| 3 | `otbr-agent exited with code 3` en bucle infinito | Baudrate incorrecto en el compose (1000000 vs 115200 real del firmware) | Cambiar `uart-baudrate=115200` en el compose y en `otbr-env.list` |
| 4 | `otbr-agent exited with code 1` incluso con baudrate corregido | El firmware Zephyr 4.4 y la imagen OTBR 0.3.0 tienen distinta API Spinel; el *compatibility check* rechaza el RCP | Agregar `&skip-rcp-compatibility-check` a la URL del RCP |
| 5 | `Vendor name must be set` (al ejecutar otbr-agent manualmente) | Thread 1.4 exige metadatos `vendor-name` y `model-name` | Agregar `--vendor-name` y `--model-name` a `OTBR_AGENT_OPTS` |
| 6 | El compose usaba `spinel+uart` pero `otbr-agent --help` revela que solo soporta `spinel+hdlc*` | Protocolo incorrecto en la URL del RCP | Usar `spinel+hdlc+uart` (HDLC es obligatorio en esta build) |
| 7 | `error: externally-managed-environment` al ejecutar `pip3 install` | PEP 668 en Debian/Bookworm bloquea instalaciones globales de pip | Crear entorno virtual: `python3 -m venv venv && source venv/bin/activate` |
| 8 | `spinel-cli.py` no ejecutaba o no se encontraba | El requisito `tools/requirements.txt` no existía; el script dependía de `pyspinel` no instalado | Instalar `pyspinel` directamente en el venv |
| 9 | `env_file` del compose (`otbr-env.list`) sobrescribía el baudrate a 1000000 | El archivo `.list` tenía una URL antigua con baudrate incorrecto | Eliminar `env_file` o editar el `.list` con el baudrate correcto (115200) |
| 10 | `connect session failed: Connection refused` al ejecutar `ot-ctl state` | `otbr-agent` se había muerto previamente y el socket UNIX no existía | Levantar OTBR correctamente: `docker compose down && docker compose up -d` y verificar logs |
| 11 | `docker run --entrypoint ot-ctl` falló con `connect session failed: No such file or directory` | `ot-ctl` no habla directamente con el RCP; necesita que `otbr-agent` esté corriendo | Usar `--entrypoint otbr-agent` para pruebas manuales, o usar `docker exec` sobre el contenedor ya levantado |
| 12 | El contenedor seguía mostrando `uart-baudrate=1000000` incluso después de cambiar el compose | La imagen Docker tiene defaults internos y scripts s6 que ignoraban la variable | Usar `--entrypoint otbr-agent` manualmente para pruebas; asegurar que el compose use las variables correctas y que no haya `.list` conflictivos |
| 13 | `ot-ctl` se quedaba "pegado" sin mostrar prompt | El CLI interactivo de OpenThread espera entrada; el prompt a veces no se renderiza por diferencias de TTY | Presionar Enter para forzar el refresh del prompt |
| 14 | `Host netif is down` en los logs de OTBR | OTBR no encontraba la interfaz de backbone (`wlan0` no estaba UP al momento del arranque) | Verificar `ip addr`; usar `eth0` si la Raspberry está por cable en lugar de `wlan0` |

---

## Error 1 — Conflicto de puerto 8080

### Síntoma

```
otbr  | [CRIT]-WEB-----: Failed to start web server on 127.0.0.1:8080: Address already in use (errno 98)
otbr  | otbr-web ended with exit code 255 (signal 0).
otbr  | Starting otbr-web...
```

El contenedor entraba en un bucle infinito de reinicio porque `otbr-web` no podía abrir el puerto 8080.

### Causa

El puerto 8080 ya estaba ocupado por otro servicio en la Raspberry Pi (en este caso ThingsBoard Edge).

### Solución

Deshabilitar completamente la interfaz web de OTBR, ya que no es necesaria para el funcionamiento del Border Router. El contenedor final **no expone ningún puerto HTTP** porque usa `network_mode: host` y no se habilita `otbr-web`.

---

## Error 2 — Dongle no detectado por Linux

### Síntoma

```
$ ls /dev/ttyACM*
ls: cannot access '/dev/ttyACM*': No such file or directory

$ ls /dev/ttyUSB*
ls: cannot access '/dev/ttyUSB*': No such file or directory

$ ls -l /dev/serial/by-id/
ls: cannot access '/dev/serial/by-id/': No such file or directory
```

### Causa

- El dongle no estaba correctamente conectado al puerto USB.
- Posible cable de solo alimentación (sin líneas de datos).
- El firmware del dongle no estaba iniciando el stack USB CDC ACM.

### Solución

1. Verificar qué dispositivos USB ve el sistema:
   ```
   lsusb
   ```

2. Monitorear en tiempo real al conectar el dongle:
   ```
   dmesg -w
   ```
   (desconectar y volver a conectar el dongle)

3. Verificar que aparezca un dispositivo `ttyACM*`:
   ```
   ls /dev/ttyACM*
   ```

4. Si el dongle tiene bootloader UF2, verificar que entre en modo programación (doble reset rápido) y que se monte como unidad de almacenamiento:
   ```
   lsblk
   ```

---

## Error 3 — Baudrate incorrecto (1000000 vs 115200)

### Síntoma

```
otbr  | [NOTE]-AGENT---: Radio URL: spinel+hdlc+uart:///dev/ttyACM0?uart-baudrate=1000000
otbr  | otbr-agent exited with code 3 (by signal 0).
```

El agente detectaba el RCP pero moría inmediatamente con exit code 3. El contenedor entraba en bucle de reinicio.

### Causa

El `otbr-env.list` tenía definido `uart-baudrate=1000000`, o los defaults internos de la imagen Docker usaban 1000000. Sin embargo, el firmware Zephyr compilado para el nice!nano usaba 115200.

### Cómo se confirmó el baudrate correcto

Se ejecutó `spinel-cli.py` directamente (sin OTBR, sin Docker, sin s6):

```bash
cd ~/openthread
source venv/bin/activate
./venv/bin/spinel-cli.py -u /dev/ttyACM0
```

Sin especificar `-b`, `spinel-cli.py` usa 115200 por defecto. El prompt apareció correctamente:

```
spinel-cli > version
OPENTHREAD/e4d97681c; Zephyr; May 12 2026 19:52:22
Done
```

Esto confirmó que el baudrate correcto era **115200**.

### Solución

Se corrigió la URL del RCP en el compose y en `otbr-env.list`:

```
OT_RCP_DEVICE=spinel+hdlc+uart:///dev/ttyACM0?uart-baudrate=115200
```

---

## Error 4 — RCP compatibility check (el problema definitivo)

### Síntoma

Con el baudrate corregido a 115200, el agente seguía muriendo, pero ahora con exit code 1 en lugar de 3:

```
otbr  | [NOTE]-AGENT---: Radio URL: spinel+hdlc+uart:///dev/ttyACM0?uart-baudrate=115200
otbr  | otbr-agent exited with code 1 (by signal 0).
```

### Causa

El firmware fue compilado con Zephyr 4.4.0 (`samples/net/openthread/coprocessor`) mientras que la imagen Docker de OTBR usa la versión 0.3.0. La API Spinel y las capabilities reportadas por el firmware Zephyr 4.4 no coinciden exactamente con lo que espera el `otbr-agent` 0.3.0. El *compatibility check* durante la inicialización rechaza el RCP y el agente aborta.

### Cómo se diagnosticó

Se ejecutó `otbr-agent` manualmente (sin el wrapper s6 del contenedor) con logging máximo:

```bash
docker run --rm -it \
  --entrypoint otbr-agent \
  --network host \
  --privileged \
  --device=/dev/ttyACM0 \
  openthread/border-router \
  -I wpan0 \
  -d 7 \
  spinel+hdlc+uart:///dev/ttyACM0?uart-baudrate=115200
```

El output mostró `Vendor name must be set` y que el agente moría justo después de detectar el RCP, durante la fase de negociación de capabilities.

Al ejecutar `otbr-agent --help` se descubrió la opción clave:

```
skip-rcp-compatibility-check  Skip checking RCP API version and capabilities during initialization.
```

### Solución

Agregar `&skip-rcp-compatibility-check` a la URL del dispositivo en el compose:

```
OT_RCP_DEVICE=spinel+hdlc+uart:///dev/ttyACM0?uart-baudrate=115200&skip-rcp-compatibility-check
```

### Resultado después de la corrección

```bash
$ docker run --rm -it \
  --entrypoint otbr-agent \
  --network host \
  --privileged \
  --device=/dev/ttyACM0 \
  openthread/border-router \
  -I wpan0 \
  -d 7 \
  --vendor-name JuanDavidOTBR \
  --model-name nRF52840-RCP \
  "spinel+hdlc+uart:///dev/ttyACM0?uart-baudrate=115200&skip-rcp-compatibility-check"

[NOTE]-AGENT---: Running 0.3.0-a3af469
[NOTE]-AGENT---: Thread version: 1.4.0
[NOTE]-AGENT---: Thread interface: wpan0
[NOTE]-AGENT---: Radio URL: spinel+hdlc+uart:///dev/ttyACM0?uart-baudrate=115200&skip-rcp-compatibility-check
[INFO]-APP-----: Radio Co-processor version: OPENTHREAD/e4d97681c; Zephyr; May 12 2026 19:52:22
[INFO]-REST----: RestWebServer listening on 127.0.0.1:8081
```

El agente permaneció vivo. El Border Router quedó operativo.

---

## Error 5 — Vendor name must be set

### Síntoma

Al ejecutar `otbr-agent` manualmente:

```
Vendor name must be set.
```

### Causa

Thread 1.4 requiere que el Border Router anuncie metadatos de vendor name y model name. La imagen OTBR 0.3.0 exige estos campos.

### Solución

Agregar los parámetros correspondientes en `OTBR_AGENT_OPTS`:

```yaml
OTBR_AGENT_OPTS: >
  -d 7
  --vendor-name JuanDavidOTBR
  --model-name nRF52840-RCP
```

---

## Error 6 — Protocolo `spinel+uart` no soportado

### Síntoma

Se intentó usar `spinel+uart` (sin HDLC) en la URL del RCP porque se sospechaba que el firmware Zephyr con `USB_DEVICE_STACK_NEXT` no usaba framing HDLC. Sin embargo, el agente siguió fallando.

### Causa

Al ejecutar `otbr-agent --help` se descubrió que esta build de OTBR solo soporta el protocolo `spinel+hdlc*`:

```
Protocol=[spinel+hdlc*]   Specify the Spinel interface as the Spinel HDLC interface
```

El formato `spinel+uart` **no es válido** en esta versión del agente. Siempre se debe usar `spinel+hdlc+uart`.

### Solución

Usar siempre el protocolo correcto:

```
OT_RCP_DEVICE=spinel+hdlc+uart:///dev/ttyACM0?uart-baudrate=115200
```

---

## Error 7 — PEP 668: externally-managed-environment

### Síntoma

```bash
$ pip3 install -r tools/requirements.txt
error: externally-managed-environment
× This environment is externally managed
```

### Causa

Debian 12 (Bookworm) / Raspberry Pi OS implementan PEP 668, que bloquea instalaciones globales de paquetes Python con pip para evitar conflictos con el gestor de paquetes del sistema.

### Solución

Crear un entorno virtual de Python dentro del repositorio de OpenThread:

```bash
sudo apt install -y python3-venv python3-full
cd ~/openthread
python3 -m venv venv
source venv/bin/activate
pip install pyspinel pyserial
```

Para salir del venv:
```bash
deactivate
```

---

## Error 8 — `spinel-cli.py` no encontrado / `pip install -r tools/requirements.txt` falla

### Síntoma

```bash
$ pip install -r tools/requirements.txt
ERROR: Could not open requirements file: [Errno 2] No such file or directory: 'tools/requirements.txt'
```

### Causa

La estructura del repositorio OpenThread clonado no contenía ese archivo en la ubicación esperada, o no era necesario para instalar `pyspinel`.

### Solución

Instalar directamente los paquetes necesarios desde el venv:

```bash
source venv/bin/activate
pip install pyspinel pyserial
```

Luego verificar que `spinel-cli.py` quedó instalado:

```bash
find . -name "spinel-cli.py"
# Output: ./venv/bin/spinel-cli.py
```

Y ejecutarlo desde la ruta completa:

```bash
./venv/bin/spinel-cli.py -u /dev/ttyACM0
```

---

## Error 9 — `env_file` sobrescribiendo variables de entorno

### Síntoma

Aunque se cambiaba `OT_RCP_DEVICE` en el compose, los logs seguían mostrando `uart-baudrate=1000000`.

### Causa

El compose usaba:

```yaml
env_file:
  - otbr-env.list
```

Y el archivo `otbr-env.list` contenía una URL antigua con `uart-baudrate=1000000` que sobrescribía el valor definido en `environment:`.

### Solución

Editar `otbr-env.list` con el baudrate correcto:

```
OT_RCP_DEVICE=spinel+hdlc+uart:///dev/ttyACM0?uart-baudrate=115200
OT_INFRA_IF=wlan0
OT_THREAD_IF=wpan0
OT_LOG_LEVEL=7
```

O alternativamente, eliminar `env_file` por completo y consolidar todo en `environment:` dentro del compose.

---

## Error 10 — `connect session failed: Connection refused`

### Síntoma

```bash
$ docker exec -it otbr ot-ctl state
connect session failed: Connection refused
```

### Causa

El servicio `otbr-agent` dentro del contenedor se había muerto o estaba en bucle de reinicio. El socket UNIX que usa `ot-ctl` para comunicarse con el agente no existía.

### Solución

1. Verificar el estado real del contenedor:
   ```bash
   docker ps -a
   ```

2. Si el contenedor está en `Restarting`, revisar los logs para encontrar el error que mata al agente:
   ```bash
   docker logs otbr --tail 100
   ```

3. Una vez corregida la causa raíz (ver Errores 3, 4, 5, 6), bajar y volver a subir:
   ```bash
   docker compose down
   docker compose up -d
   ```

4. Confirmar que el agente quedó estable:
   ```bash
   docker logs -f otbr
   ```

5. Verificar estado:
   ```bash
   docker exec -it otbr ot-ctl state
   # Output: disabled
   ```

---

## Error 11 — `docker run --entrypoint ot-ctl` falla

### Síntoma

```bash
$ docker run --rm -it \
  --entrypoint ot-ctl \
  --network host \
  --privileged \
  --device=/dev/ttyACM0 \
  openthread/border-router \
  -I wpan0 spinel+uart:///dev/ttyACM0?uart-baudrate=115200

connect session failed: No such file or directory
```

### Causa

`ot-ctl` **no habla directamente con el RCP**. `ot-ctl` es un cliente CLI que se conecta a `otbr-agent` a través de un socket UNIX local. Por lo tanto, no tiene sentido ejecutarlo con `--entrypoint` si no hay un `otbr-agent` corriendo.

### Solución

Para pruebas manuales del RCP, usar `--entrypoint otbr-agent` en lugar de `--entrypoint ot-ctl`. Para comandos CLI, usar `docker exec` sobre el contenedor ya levantado:

```bash
docker exec -it otbr ot-ctl state
```

---

## Error 12 — Imagen Docker ignorando variables de entorno

### Síntoma

Los logs del contenedor mostraban `uart-baudrate=1000000` a pesar de que el compose especificaba 115200.

### Causa

La imagen `openthread/border-router:latest` tiene scripts de inicio s6 que cargan defaults internos antes de leer las variables de entorno. Además, si existe un archivo `otbr-env.list` con un valor conflictivo, puede sobrescribir las variables del compose.

### Solución

1. Asegurarse de que `otbr-env.list` tenga los valores correctos (ver Error 9).
2. No usar simultáneamente `env_file` y `environment` con valores distintos para la misma variable.
3. Para depuración, ejecutar `otbr-agent` manualmente saltándose s6:
   ```bash
   docker run --rm -it \
     --entrypoint otbr-agent \
     --network host \
     --privileged \
     --device=/dev/ttyACM0 \
     openthread/border-router \
     -I wpan0 -d 7 \
     --vendor-name Test \
     --model-name RCP \
     "spinel+hdlc+uart:///dev/ttyACM0?uart-baudrate=115200&skip-rcp-compatibility-check"
   ```

---

## Error 13 — `ot-ctl` parece congelado

### Síntoma

```bash
$ docker exec -it otbr ot-ctl
# (no aparece ningún prompt, la terminal queda en blanco)
```

### Causa

`ot-ctl` sin argumentos abre una sesión CLI interactiva. El prompt (`>`) a veces no se renderiza correctamente debido a diferencias en la emulación TTY entre Docker y la terminal.

### Solución

Presionar `Enter` para forzar que el prompt se dibuje. Si aún no aparece, usar el comando directamente:

```bash
docker exec -it otbr ot-ctl state
```

Para salir de la sesión interactiva: escribir `exit` o presionar `Ctrl+C`.

---

## Error 14 — Host netif is down

### Síntoma

En los logs de OTBR:

```
[I] P-Netif-------: Host netif is down
[W] P-Udp---------: No backbone interface given, otPlatUdpBindToNetif fails.
[W] BbrManager----: Start Backbone TMF agent: InvalidArgs
```

### Causa

OTBR no encontraba la interfaz de red de infraestructura (backbone). Esto ocurre cuando:
- La interfaz especificada en `OT_INFRA_IF` no coincide con la real (e.g., se usó `eth0` pero la Raspberry está conectada por WiFi, o viceversa).
- La interfaz aún no ha terminado de levantarse cuando OTBR arranca (race condition común en Raspberry Pi).

### Solución

1. Verificar qué interfaz tiene conectividad:
   ```bash
   ip addr
   ```
   Buscar cuál tiene `state UP` y una IP asignada (`wlan0` para WiFi, `eth0` para Ethernet).

2. Configurar `OT_INFRA_IF` correctamente en el compose:
   ```yaml
   OT_INFRA_IF: "wlan0"   # si usa WiFi
   # o
   OT_INFRA_IF: "eth0"    # si usa cable Ethernet
   ```

3. Ejecutar el script oficial de preparación del host:
   ```bash
   curl -sSL https://raw.githubusercontent.com/openthread/ot-br-posix/refs/heads/main/etc/docker/border-router/setup-host | bash
   ```
   O especificando la interfaz:
   ```bash
   INFRA_IF_NAME=eth0 curl -sSL https://raw.githubusercontent.com/openthread/ot-br-posix/refs/heads/main/etc/docker/border-router/setup-host | bash
   ```

---

## Verificación del firmware RCP con `spinel-cli.py`

La herramienta `spinel-cli.py` fue fundamental para aislar problemas del firmware vs problemas de OTBR/Docker. Permite hablar Spinel directamente con el RCP sin pasar por `otbr-agent`, Docker, ni s6.

### Instalación

```bash
sudo apt install -y python3-venv python3-full git
git clone https://github.com/openthread/openthread.git ~/openthread
cd ~/openthread
python3 -m venv venv
source venv/bin/activate
pip install pyspinel pyserial
```

### Uso

```bash
./venv/bin/spinel-cli.py -u /dev/ttyACM0
```

Si el firmware es un RCP OpenThread válido, aparecerá el prompt:

```
spinel-cli >
```

Comandos de verificación:
```
version          →  OPENTHREAD/e4d97681c; Zephyr; May 12 2026 19:52:22
```

### Interpretación de resultados

| Resultado | Significado |
|-----------|------------|
| `spinel-cli >` (prompt) | Firmware Spinel válido, UART funciona, baudrate correcto |
| `No response` / `Timeout` | Baudrate incorrecto, probar con `-b 460800` o `-b 1000000` |
| Caracteres basura (`ÿ▒▒▒`) | Firmware incorrecto (no es OpenThread RCP) |
| `Error` en comandos como `ifconfig up` | Normal en RCP puro (el RCP no maneja stack de red) |
| `Error` en comandos como `scan energy` | Puede ser normal o indicar RCP con capacidades limitadas |

---

## Archivos finales

### `docker-compose.yml`

```yaml
services:
  otbr:
    image: openthread/border-router:latest
    container_name: otbr
    network_mode: host
    privileged: true
    restart: unless-stopped

    cap_add:
      - NET_ADMIN
      - SYS_ADMIN

    devices:
      - /dev/ttyACM0:/dev/ttyACM0
      - /dev/net/tun:/dev/net/tun

    volumes:
      - /var/lib/otbr:/data

    environment:
      OT_RCP_DEVICE: "spinel+hdlc+uart:///dev/ttyACM0?uart-baudrate=115200&skip-rcp-compatibility-check"
      OT_INFRA_IF: "wlan0"
      OT_THREAD_IF: "wpan0"
      OT_LOG_LEVEL: "7"
      OTBR_AGENT_OPTS: >
        -d 7
        --vendor-name JuanDavidOTBR
        --model-name nRF52840-RCP
```

### Notas sobre el compose final

- **`network_mode: host`**: Obligatorio. OTBR necesita acceso directo a las interfaces de red del host para crear `wpan0`, manejar multicast IPv6, mDNS, NAT64 e iptables.
- **`privileged: true`**: Requerido para manipular interfaces de red y reglas de firewall desde dentro del contenedor.
- **`cap_add: [NET_ADMIN, SYS_ADMIN]`**: Refuerza los permisos de red y sistema.
- **`/dev/ttyACM0`**: Dispositivo CDC ACM del RCP.
- **`/dev/net/tun`**: Dispositivo TUN para interfaces virtuales de red.
- **`skip-rcp-compatibility-check`**: Parámetro crítico. Sin esto, la imagen OTBR 0.3.0 rechaza el RCP compilado con Zephyr 4.4.
- **`uart-baudrate=115200`**: El baudrate confirmado con `spinel-cli.py`.
- **No se expone ningún puerto HTTP**: La web UI de OTBR está deshabilitada. No hay conflicto con otros servicios.

---

## Comandos de verificación post-instalación

```bash
# 1. Verificar que el contenedor está corriendo sin reinicios
docker ps

# 2. Verificar logs (no debe mostrar "exited" ni "restarting")
docker logs otbr --tail 30

# 3. Verificar estado del stack Thread
docker exec -it otbr ot-ctl state
# Esperado: disabled

# 4. Verificar que el RCP responde
docker exec -it otbr ot-ctl version
# Esperado: OPENTHREAD/...

# 5. Escanear canales IEEE 802.15.4
docker exec -it otbr ot-ctl scan energy 500
# Esperado: tabla de canales con valores RSSI

# 6. Crear y formar una red Thread
docker exec -it otbr ot-ctl dataset init new
docker exec -it otbr ot-ctl dataset commit active
docker exec -it otbr ot-ctl ifconfig up
docker exec -it otbr ot-ctl thread start

# 7. Esperar unos segundos y verificar
docker exec -it otbr ot-ctl state
# Esperado: leader (o router si ya existe otra red)

# 8. Ver el dataset activo
docker exec -it otbr ot-ctl dataset active

# 9. Exportar credenciales en hexadecimal (para Matter/commissioning)
docker exec -it otbr ot-ctl dataset active -x
```

---

## Resumen: El problema principal y su solución

El problema central fue la **incompatibilidad de API Spinel** entre:

| Componente | Versión |
|-----------|---------|
| Firmware RCP | Zephyr 4.4.0 + OpenThread coprocessor |
| OTBR Docker image | `openthread/border-router:latest` (0.3.0-a3af469) |

La imagen OTBR 0.3.0 implementa un *compatibility check* estricto que rechaza RCPs con capabilities que no coinciden exactamente con las esperadas. El firmware compilado con Zephyr 4.4 reporta una API Spinel más reciente, lo que provocaba que `otbr-agent` abortara con exit code 1 justo después de detectar el RCP.

**El parámetro `skip-rcp-compatibility-check` fue la solución definitiva.**

Todos los demás errores encontrados (baudrate, protocolo HDLC, vendor name, env_file, `spinel+uart` vs `spinel+hdlc+uart`) fueron pasos intermedios del diagnóstico que, aunque no eran la causa final, tuvieron que corregirse para llegar a identificar el problema real.
