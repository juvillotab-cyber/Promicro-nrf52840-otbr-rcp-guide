# OpenThread Border Router — nRF52840 Pro Micro / nice!nano RCP

[![Thread Certified](https://img.shields.io/badge/Thread-1.4-blue)](https://openthread.io)
[![Zephyr](https://img.shields.io/badge/Zephyr-4.4.0-purple)](https://zephyrproject.org)
[![Docker](https://img.shields.io/badge/Docker-required-2496ED)](https://docs.docker.com)

Firmware y configuración lista para convertir una placa **nRF52840 en formato Pro Micro** (nice!nano, Tenstar, SuperMini, clones) en un **Thread Radio Co-Processor (RCP)** y levantar un **OpenThread Border Router** completo con Docker.

> **Probado con**: Tenstar Pro Micro nRF52840 (USB-C), nice!nano v1, SuperMini NRF52840 (AliExpress).  
> **Host**: Raspberry Pi 4 / cualquier Linux con Docker (x86_64 o arm64).

---

## Tabla de contenidos

- [¿Qué hace este repositorio?](#qué-hace-este-repositorio)
- [Requisitos de hardware](#requisitos-de-hardware)
- [Paso a paso: del flasheo a la red Thread](#paso-a-paso-del-flasheo-a-la-red-thread)
- [Verificación y monitoreo](#verificación-y-monitoreo)
- [Elementos no convencionales del docker-compose](#elementos-no-convencionales-del-docker-compose)
- [Recuperación de emergencia](#recuperación-de-emergencia)
- [Compilar el firmware desde fuente](#compilar-el-firmware-desde-fuente)
- [Nombres de interfaz en Ubuntu/Debian](#nombres-de-interfaz-en-ubuntudebian)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Troubleshooting rápido](#troubleshooting-rápido)
- [Referencias](#referencias)

---

## ¿Qué hace este repositorio?

```
┌─────────────────────────┐     USB CDC ACM      ┌──────────────────────┐
│  Pro Micro nRF52840     │◄────────────────────►│  Raspberry Pi / PC   │
│                         │   Spinel + HDLC      │                      │
│  Firmware: OpenThread   │   115200 baud        │  Docker OTBR         │
│  RCP (Radio Co-Proces.) │                      │  ┌────────────────┐  │
│                         │                      │  │ otbr-agent     │  │
│  Solo maneja la radio   │                      │  │ ot-ctl (CLI)   │  │
│  802.15.4, la lógica    │                      │  │ Thread 1.4     │  │
│  Thread vive en el host │                      │  └────────────────┘  │
└─────────────────────────┘                      │                      │
                                                 │  Interfaz wpan0 ←──►│
                                                 │  Red Thread local    │
                                                 └──────────────────────┘
```

- **`firmware/ot-rcp-promicro-v2.uf2`** — Firmware compilado: Zephyr 4.4.0 + OpenThread coprocessor RCP. USB CDC ACM. VID:PID `2FE3:0004`.
- **`docker-compose.yml`** — OTBR listo para producción con todas las opciones necesarias documentadas.
- **`firmware/promicro_nrf52840.config`** — Configuración Zephyr exacta del build funcional.
- **`docs/`** — Documentación detallada de flashing y troubleshooting OTBR.

---

## Requisitos de hardware y software

| Componente | Detalle |
|---|---|
| **Placa RCP** | nRF52840 en formato Pro Micro (nice!nano, Tenstar, SuperMini, etc.) |
| **Bootloader** | Adafruit nRF52 UF2 v0.10.0+ (incluido en `firmware/update_bootloader_nosd.uf2`) |
| **SoftDevice** | S140 v6.1.1 debe estar presente en flash |
| **Host** | Linux con Docker (Raspberry Pi 4/5, PC x86_64, Orange Pi) |
| **USB** | Cable USB-C/USB-Micro con datos (no solo carga) |
| **Backbone** | Interfaz de red con internet (Wi-Fi o Ethernet) |
| **ipset** | Paquete `ipset` instalado en el host (`sudo apt install ipset`) |

> **Importante**: El host debe tener `ipset` instalado y el kernel debe soportar IPv6 forwarding.  
> El Paso 3 configura esto automáticamente.

---

## Paso a paso: del flasheo a la red Thread

Todo el proceso desde cero en un solo bloque. Ejecuta cada paso en orden.

---

### Paso 1 — Clonar el repositorio

> **Este paso se ejecuta en el PC / Raspberry Pi que hará de servidor OTBR.**

```bash
# Instalar Docker si no está presente:
curl -sSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
# Cerrar sesión y volver a entrar para que el grupo docker aplique.

# Instalar ipset (requerido para NAT64):
sudo apt update && sudo apt install -y ipset

# Clonar el repositorio y quedarse en la raíz del repo:
git clone https://github.com/juvillotab-cyber/Promicro-nrf52840-otbr-rcp-guide.git
cd openthread-rcp-nrf52840

# Preparar el directorio de OTBR (el compose se usa en el Paso 3):
mkdir -p ~/otbr
cp docker-compose.yml ~/otbr/

# Si el host usa Ethernet en vez de Wi-Fi, editar la interfaz:
sed -i 's/OT_INFRA_IF: "wlan0"/OT_INFRA_IF: "eth0"/' ~/otbr/docker-compose.yml
```

> **Ubuntu / Debian — ¿tu interfaz no se llama `wlan0` ni `eth0`?**  
> En sistemas modernos las interfaces usan nombres como `wlo1`, `wlp2s0`,
> `enp1s0` o `end0`. Para saber el nombre exacto:
> ```bash
> ip route get 8.8.8.8 | awk '{print $5; exit}'
> ```
> Luego reemplaza `wlan0` por ese nombre en los comandos de esta guía
> y en `~/otbr/docker-compose.yml`.  
> Ver sección [Nombres de interfaz en Ubuntu/Debian](#nombres-de-interfaz-en-ubuntudebian).

---

### Paso 2 — Poner la placa en modo boot (UF2) y flashear el firmware

> **Este paso se ejecuta en CUALQUIER PC con USB.** No necesita Docker.  
> Solo necesitas el archivo `.uf2` del repositorio clonado en el Paso 1.  
> Si clonaste el repo en el mismo PC que usas para flashear, el `.uf2` ya está ahí.  
> Si no, copia solo el `.uf2` con un USB stick o `scp`.

```bash
# 2a. Conectar la placa nRF52840 al PC por USB.
#     Usar cable de DATOS (no solo carga).

# 2b. Doble-tap RST: tocar RST y GND con pinzas, 2 veces rápido (<1s).
#     Aparece la unidad "NICENANO":
lsblk | grep NICENANO
# → sda    32.1M  disk  /media/tu-usuario/NICENANO

# 2c. Copiar el firmware a la placa.
#     Ruta de ejemplo — ajústala a donde tengas el .uf2:
cp firmware/ot-rcp-promicro-v2.uf2 /media/$(whoami)/NICENANO/

# 2d. Esperar ~3 segundos. La placa se reinicia sola.
#     Verificar que el SO la reconoce como dispositivo USB CDC ACM:
lsusb | grep 2fe3
# → ID 2fe3:0004 NordicSemiconductor CDC ACM serial backend

ls /dev/ttyACM0
# → /dev/ttyACM0

# Path persistente (útil para udev rules):
ls /dev/serial/by-id/usb-Zephyr_CDC_ACM_serial_backend_*
```

> **Si la placa no entra en modo UF2** (el chip está bloqueado por APPROTECT):  
> consulta [Recuperación de emergencia](#recuperación-de-emergencia) más abajo.

> **Si el bootloader es antiguo** (v0.6.x, family `239A00B3`) y rechaza el UF2:  
> actualiza primero con `cp firmware/update_bootloader_nosd.uf2 /media/$(whoami)/NICENANO/` y luego repite el paso 2b-2c.

---

### Paso 3 — Configurar el host y levantar OTBR

> **Este paso se ejecuta EN el PC / Raspberry Pi que hará de servidor OTBR**  
> (el mismo donde clonaste el repo en el Paso 1).

```bash
# 3a. Conectar la placa (ya flasheada) al puerto USB del servidor.
#     Verificar que el host la detecta:
lsusb | grep 2fe3
ls /dev/ttyACM0

# 3b. Instalar ipset si no se hizo en el Paso 1:
sudo apt install -y ipset

# ─────────────────────────────────────────────────────────
# 3c. (Solo la primera vez) Configurar el kernel del host.
# ─────────────────────────────────────────────────────────

# 3c.1 — IPv4/IPv6 forwarding (permite rutear entre Thread e internet):
sudo sysctl -w net.ipv6.conf.all.forwarding=1
sudo sysctl -w net.ipv4.ip_forward=1
grep -q 'net.ipv6.conf.all.forwarding=1' /etc/sysctl.conf || \
  echo 'net.ipv6.conf.all.forwarding=1' | sudo tee -a /etc/sysctl.conf
grep -q 'net.ipv4.ip_forward=1' /etc/sysctl.conf || \
  echo 'net.ipv4.ip_forward=1' | sudo tee -a /etc/sysctl.conf

# 3c.2 — accept_ra=2 en la interfaz de backbone:
#        Permite que el host acepte rutas IPv6 anunciadas por OTBR.
sudo sysctl -w net.ipv6.conf.wlan0.accept_ra=2
sudo sysctl -w net.ipv6.conf.wlan0.accept_ra_rt_info_max_plen=64
cat <<EOF | sudo tee /etc/sysctl.d/60-otbr-accept-ra.conf
net.ipv6.conf.wlan0.accept_ra = 2
net.ipv6.conf.wlan0.accept_ra_rt_info_max_plen = 64
EOF

# 3c.3 — Verificar que todo se aplicó:
sudo sysctl net.ipv6.conf.all.forwarding
sudo sysctl net.ipv4.ip_forward
sudo sysctl net.ipv6.conf.wlan0.accept_ra

# 3d. (Solo la primera vez) Crear el directorio de datos persistentes:
sudo mkdir -p /var/lib/otbr

# 3e. Iniciar OTBR:
cd ~/otbr
docker compose up -d
```

> **¿Tu interfaz no se llama `wlan0`?** (Ubuntu/Debian: `wlo1`, `wlp2s0`, `enp1s0`...)  
> Reemplaza `wlan0` por tu nombre de interfaz en el paso 3c.2.  
> Ver [Nombres de interfaz en Ubuntu/Debian](#nombres-de-interfaz-en-ubuntudebian).

---

### Paso 4 — Revisar los logs hasta que el Border Router arranque

> **Este paso se ejecuta EN el servidor OTBR.**

```bash
docker logs otbr -f
```

Espera hasta ver estas líneas (puede tardar ~30 segundos):

```
[NOTE]-AGENT---: Running 0.3.0-...
[NOTE]-AGENT---: Thread version: 1.4.0
[NOTE]-AGENT---: Thread interface: wpan0
[INFO]-APP-----: Radio Co-processor version: OPENTHREAD/e4d97681c; Zephyr; May 12 2026 19:52:22
[NOTE]-AGENT---: Radio URL: spinel+hdlc+uart:///dev/ttyACM0?uart-baudrate=115200&skip-rcp-compatibility-check
```

`Ctrl+C` para salir de los logs. Verifica que el contenedor sigue vivo:

```bash
docker ps | grep otbr
```

---

### Paso 5 — Formar la red Thread

> **Este paso se ejecuta EN el servidor OTBR.**

```bash
# Entrar al CLI interactivo de OpenThread
docker exec -it otbr ot-ctl

# ──── Dentro de ot-ctl ────
dataset init new
dataset commit active
ifconfig up
thread start
state
# → "leader"

ipaddr
# → fdXX:XXXX:...  (dirección IPv6 mesh-local)
# → fdXX:XXXX:...  (dirección IPv6 link-local)
exit
# ───────────────────────────
```

La red Thread está activa. El Border Router es el **Leader**.

---

### Paso 6 — Conectar más dispositivos (joiners) a la red

```bash
# En el Border Router, exportar las credenciales en hex:
docker exec -it otbr ot-ctl dataset active -x
# → 0e080000000000010000000300000f35060000...

# En cada dispositivo joiner (otra placa RCP, sensor Matter, etc.),
# configurar el mismo dataset y unirse a la red:
dataset set active 0e080000000000010000000300000f35060000...
dataset commit active
ifconfig up
thread start
state
# → "child" o "router"
```

---

## Verificación y monitoreo

### Prueba de conectividad Thread (ping mesh-local)

```bash
# Obtener dirección IPv6 del Border Router
docker exec -it otbr ot-ctl ipaddr
# → fdde:ad00:beef:0:xxxx:xxxx:xxxx:xxxx

# Desde otro nodo en la red (o desde el mismo si tienes 2):
docker exec -it otbr ot-ctl ping fdde:ad00:beef:0:xxxx:xxxx:xxxx:xxxx
```

### Prueba de conectividad a internet (NAT64)

```bash
# Ping a Google DNS vía NAT64 (Thread → IPv4)
docker exec -it otbr ot-ctl ping 64:ff9b::8.8.8.8
```

### Monitoreo continuo

```bash
# Ver tabla de vecinos
docker exec -it otbr ot-ctl neighbor table

# Ver tabla de rutas
docker exec -it otbr ot-ctl router table

# Ver todos los dispositivos en la red
docker exec -it otbr ot-ctl child table
docker exec -it otbr ot-ctl router table
```

---

## Elementos no convencionales del docker-compose

Este compose contiene varias opciones que **no aparecen en la documentación oficial** de OpenThread o son poco convencionales en proyectos OTBR. Se documentan aquí porque fueron necesarias para que todo funcione.

### `&skip-rcp-compatibility-check`

```
spinel+hdlc+uart:///dev/ttyACM0?uart-baudrate=115200&skip-rcp-compatibility-check
                                                          ^^^^^^^^^^^^^^^^^^^^^^^^^^
```

**Problema que resuelve**: Cuando el firmware RCP se compila con **Zephyr** (usando el sample `coprocessor`) en lugar del árbol de fuentes exacto que usa la imagen OTBR Docker, las capabilities del protocolo Spinel reportadas por el RCP pueden **no coincidir exactamente** con las que espera `otbr-agent`. Sin este flag, el agente rechaza el RCP inmediatamente con **exit code 1**.

**Por qué ocurre**: La imagen `openthread/border-router:latest` compila OpenThread desde un commit específico de su propio repositorio. Zephyr 4.4.0 incluye su propia copia de OpenThread (commit `e4d97681c`), que es ligeramente diferente. La negociación de capabilities entre host y RCP es estricta.

**Seguridad**: Es seguro usarlo siempre que:
- El RCP reporte protocolo Spinel **v4.x** (verificar con `spinel-cli.py`)
- El firmware `ot-rcp-promicro-v2.uf2` reporta `PROTOCOL_VERSION=4.3`

**Formato no estándar**: Este parámetro usa `&` en lugar de `?` (no es un parámetro URI convencional) porque es interpretado directamente por `otbr-agent`, no por la capa de transporte Spinel. La [documentación oficial de OTBR](https://openthread.io/guides/border-router) no lo menciona; solo aparece en `otbr-agent --help`.

### Thread 1.4: `--vendor-name` y `--model-name`

```yaml
OTBR_AGENT_OPTS: >
  -d 7
  --vendor-name nRF52840-RCP
  --model-name ProMicro-nRF52840
```

**Problema que resuelve**: Thread 1.4 introdujo metadatos obligatorios de vendor en el anuncio DNS-SD del servicio meshcop (§8.4.1.4 de la especificación Thread). La imagen OTBR 0.3.x **exige** estos campos. Sin ellos:

```
Vendor name must be set.
```

**Dónde se documenta**: Solo en `otbr-agent --help` y en la [especificación Thread 1.4](https://www.threadgroup.org/ThreadSpec). La guía oficial de [openthread.io](https://openthread.io/guides/border-router) todavía referencia Thread 1.3 y **no menciona estos flags**.

### `privileged: true` (no `cap_add`)

**Problema que resuelve**: Muchos ejemplos de docker-compose intentan "endurecer" el contenedor usando `cap_add: [NET_ADMIN, SYS_ADMIN]`. Esto **no es suficiente**. OTBR necesita:
- `/proc/sys/net/` para habilitar IPv6 forwarding
- Netlink sockets (`RTM_NEWLINK`) para crear la interfaz `wpan0`
- iptables para reglas NAT64
- Acceso a sysfs para configuración de red

Solo `privileged: true` otorga acceso completo a todos estos subsistemas. Es la configuración **recomendada y probada** por el equipo de OpenThread.

### `network_mode: host`

Necesario porque la interfaz Thread (`wpan0`) se crea **en el kernel del host** y debe ser visible tanto dentro como fuera del contenedor. Con bridge networking, `wpan0` quedaría aislada dentro del namespace de red del contenedor y el enrutamiento IPv6 no funcionaría.

### `spinel+hdlc+uart` (no `spinel+uart`)

El firmware Zephyr maneja el framing HDLC en el chip. El host **debe** usar el protocolo `spinel+hdlc+uart://` (no `spinel+uart://`). La build actual de `otbr-agent` solo soporta `spinel+hdlc*`:

```
Protocol=[spinel+hdlc*]   Specify the Spinel interface as the Spinel HDLC interface
```

---

## Recuperación de emergencia

### Placa no entra en modo UF2 (chip bloqueado)

Si flasheaste un `.uf2` incompatible y la placa dejó de responder (ni USB, ni modo UF2), el chip activó **APPROTECT**. Necesitas recuperarlo vía SWD.

**Opción A — Con Raspberry Pi (GPIO → SWD)**:

```
RPi GPIO24 (pin 18) → SWDIO (D18 en nice!nano)
RPi GPIO25 (pin 22) → SWCLK (D21 en nice!nano)
GND                 → GND
```

```bash
# Instalar OpenOCD
sudo apt install openocd

# Crear /tmp/rpi_nrf.cfg:
cat > /tmp/rpi_nrf.cfg << 'EOF'
source [find interface/raspberrypi-native.cfg]
transport select swd
set CHIPNAME nrf52840
source [find target/nrf52.cfg]
EOF

# Recuperar (fuerza borrado completo del chip)
sudo openocd -f /tmp/rpi_nrf.cfg -c "init; nrf52_recover; exit"
```

**Opción B — Con ST-Link V2 o J-Link externo**:

```bash
openocd -f interface/stlink.cfg -f target/nrf52.cfg -c "init; nrf52_recover; exit"
```

### Después de la recuperación

El comando `nrf52_recover` borra **todo** el flash (incluido el bootloader). Después debes:

```bash
# 1. Descargar y flashear bootloader + SoftDevice vía OpenOCD.
#    El .hex completo se obtiene de las releases de Adafruit:
#    https://github.com/adafruit/Adafruit_nRF52_Bootloader/releases
#    Buscar: nice_nano_bootloader-0.10.0_s140_6.1.1.hex
wget https://github.com/adafruit/Adafruit_nRF52_Bootloader/releases/download/0.10.0/nice_nano_bootloader-0.10.0_s140_6.1.1.hex
openocd -f /tmp/rpi_nrf.cfg -c "program nice_nano_bootloader-0.10.0_s140_6.1.1.hex verify reset exit"

# 2. La placa ahora tiene modo UF2. Flashear el firmware RCP normalmente:
#    (Ejecutar desde la raíz del repositorio clonado)
cp firmware/ot-rcp-promicro-v2.uf2 /media/$(whoami)/NICENANO/
```

### Bootloader desactualizado

Si tu bootloader es anterior a v0.7.0 y no acepta el family ID `ADA52840` del firmware v2:

```bash
# Actualizar bootloader (conservando SoftDevice).
# Ejecutar desde la raíz del repositorio clonado:
cp firmware/update_bootloader_nosd.uf2 /media/$(whoami)/NICENANO/
# Luego repetir el Paso 2 para flashear el firmware RCP.
```

---

## Compilar el firmware desde fuente

Si necesitas modificar el firmware (cambiar VID:PID, ajustar potencia de radio, etc.):

```bash
# Requisitos: Zephyr SDK 0.16.5+, west, cmake 3.28+
export ZEPHYR_BASE="/ruta/a/zephyr"
export ZEPHYR_SDK_INSTALL_DIR="/ruta/a/zephyr-sdk-0.16.5-1"

cd $ZEPHYR_BASE/..
west build \
  -b promicro_nrf52840/nrf52840/uf2 \
  external/zephyr/samples/net/openthread/coprocessor \
  -d build/promicro-rcp \
  -- \
  -DEXTRA_CONF_FILE="overlay-rcp.conf;firmware/rcp-new-usb.conf" \
  -DEXTRA_DTC_OVERLAY_FILE="boards/nrf52840dongle_nrf52840.overlay"

# El UF2 resultante estará en build/promicro-rcp/zephyr/zephyr.uf2
```

La configuración exacta que hizo funcionar este firmware está documentada en:
- `firmware/rcp-new-usb.conf` — Kconfig overlay
- `firmware/promicro_nrf52840.config` — símbolos Kconfig críticos
- `docs/flash-nrf52840-rcp.md` — bitácora completa de los 12 builds

---

## Estructura del repositorio

```
.
├── .gitignore
├── README.md                              ← Este archivo
├── docker-compose.yml                     ← OTBR Docker listo para producción
├── firmware/
│   ├── ot-rcp-promicro-v2.uf2             ← Firmware RCP (FLASHEAR ESTE)
│   ├── ot-rcp-promicro-v2.hex             ← Mismo firmware en HEX (OpenOCD)
│   ├── update_bootloader_nosd.uf2         ← Bootloader Adafruit v0.10.0
│   ├── rcp-new-usb.conf                   ← Kconfig overlay usado en el build
│   └── promicro_nrf52840.config           ← Símbolos Kconfig críticos (.config)
└── docs/
    ├── flash-nrf52840-rcp.md              ← Bitácora de los 12 builds
    └── OTBR-nrf52840.md                   ← Troubleshooting OTBR detallado
```

---

---

## Nombres de interfaz en Ubuntu/Debian

En distribuciones modernas (Ubuntu 20.04+, Debian 11+, Raspberry Pi OS Bookworm)
las interfaces de red **no se llaman `wlan0` ni `eth0`**. Usan el esquema de
nombres predecibles de systemd:

| Sistema | Wi-Fi | Ethernet |
|---|---|---|
| Raspberry Pi OS (bullseye/bullseye) | `wlan0` | `eth0` |
| Raspberry Pi OS (bookworm) | `wlan0` | `end0` |
| Ubuntu 22.04+ (laptops) | `wlo1`, `wlp2s0` | `enp1s0`, `eno1` |
| Debian 12+ | `wlp2s0`, `wlo1` | `enp1s0`, `ens3` |

**Cómo saber el nombre exacto**:

```bash
ip route get 8.8.8.8 | awk '{print $5; exit}'
# → wlo1  (ejemplo en Vivobook Ubuntu)
```

Luego **reemplaza `wlan0` por ese nombre** en todos los lugares de esta guía:

- `~/otbr/docker-compose.yml` → línea `OT_INFRA_IF: "wlan0"`
- Paso 3c.2 → `net.ipv6.conf.wlan0.accept_ra`
- `/etc/sysctl.d/60-otbr-accept-ra.conf` → `net.ipv6.conf.wlan0...`

Ejemplo concreto para un Vivobook con `wlo1`:

```bash
# En docker-compose.yml:
sed -i 's/OT_INFRA_IF: "wlan0"/OT_INFRA_IF: "wlo1"/' ~/otbr/docker-compose.yml

# En Paso 3c.2:
sudo sysctl -w net.ipv6.conf.wlo1.accept_ra=2
sudo tee /etc/sysctl.d/60-otbr-accept-ra.conf <<EOF
net.ipv6.conf.wlo1.accept_ra = 2
net.ipv6.conf.wlo1.accept_ra_rt_info_max_plen = 64
EOF
```

---

## Troubleshooting rápido

| Síntoma | Causa probable | Solución |
|---|---|---|
| `lsusb` no muestra `2fe3:0004` | Firmware no flasheado o placa en modo UF2 | Revisar `lsblk`, doble-tap RST, flashear de nuevo |
| `ls: cannot access '/dev/ttyACM0'` | Placa no enumeró USB | Verificar cable (debe ser datos+carga), probar otro puerto USB |
| `docker: command not found` | Docker no instalado | `curl -sSL https://get.docker.com \| sudo sh` |
| `docker compose` falla con `not a docker command` | Docker Compose standalone antiguo | Usar `docker-compose` (con guion) o actualizar Docker |
| `otbr-agent exited with code 3` | Baudrate incorrecto | Asegurar `uart-baudrate=115200` en `OT_RCP_DEVICE` |
| `otbr-agent exited with code 1` | RCP rechazado por compatibility check | Verificar que `&skip-rcp-compatibility-check` está en la URL |
| `Vendor name must be set` | Thread 1.4 exige flags de vendor | Agregar `--vendor-name` y `--model-name` en `OTBR_AGENT_OPTS` |
| `ot-ctl` muestra "disconnected" | otbr-agent no está corriendo | `docker ps`, `docker logs otbr`, verificar crash loop |
| `Host netif is down` en logs | Interfaz de backbone no está UP | `ip addr show wlan0`, o cambiar `OT_INFRA_IF` a `eth0` |
| `Address already in use (errno 98)` | Puerto 8080 ocupado | La web UI está deshabilitada en este compose |
| `Cannot find device /dev/ttyACM0` | Placa no conectada al host correcto | Reconectar al servidor OTBR (no al PC de flasheo) |
| NAT64 ping no responde | `ipsets` no configurados o `ip_forward` deshabilitado | Re-ejecutar Pasos 3c y 3d |
| ST-LINK no conecta | APPROTECT activado | `nrf52_recover` vía OpenOCD (ver Recuperación de emergencia) |

---

## Referencias

- [OpenThread Border Router — Docker Guide](https://openthread.io/guides/border-router/docker)
- [OpenThread Co-Processor Designs](https://openthread.io/platforms/co-processor)
- [Zephyr OpenThread Co-Processor Sample](https://docs.zephyrproject.org/latest/samples/net/openthread/coprocessor/README.html)
- [nRF52840 Product Specification](https://infocenter.nordicsemi.com/pdf/nRF52840_PS_v1.1.pdf)
- [Adafruit nRF52 Bootloader](https://github.com/adafruit/Adafruit_nRF52_Bootloader)
- [nRFMicro Wiki — Alternatives](https://github.com/joric/nrfmicro/wiki/Alternatives) (identificación de clones)
- [Thread Specification 1.4](https://www.threadgroup.org/ThreadSpec)

---

**License**: MIT — Usa, modifica y distribuye libremente.

**Contribuciones**: Issues y PRs bienvenidos. Si tienes otra placa nRF52840 compatible, agrega tu configuración.
