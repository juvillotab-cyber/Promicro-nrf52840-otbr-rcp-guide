# Flasheo de nice!nano (nRF52840) con firmware OpenThread RCP

## Arquitectura / Contexto inicial

| Elemento | Detalle |
|---|---|
| **Hardware** | Pro Micro nRF52840 (nice!nano), chip nRF52840-QIAA, 1 MB flash, 256 KB RAM |
| **Bootloader** | Adafruit nRF52 UF2 Bootloader v0.10.0 (sin SoftDevice), offset `0x00000` |
| **Aplicación** | Cargada desde offset `0x26000` (872 KB disponibles) |
| **Firmware original** | ZMK (teclado), VID:PID `239a:00b3` |
| **Firmware objetivo** | OpenThread RCP (Radio Co-Processor) sobre USB CDC ACM, VID:PID `2fe3:0004` |
| **PC de trabajo** | Vivobook (Ubuntu, Intel i5-13420H, 15 GB RAM, 12 cores) |
| **Toolchain** | Zephyr SDK 0.16.5-1, arm-none-eabi-gcc, west 1.5.0, cmake 3.28.3 |
| **Workspace Zephyr** | `~/Documentos/Zephyr/` (Zephyr v4.4.0, west workspace) |
| **Destino** | Raspberry Pi 4 con Docker OTBR (`openthread/border-router:latest`) |
| **Modo flasheo** | Doble-tap RST → unidad `NICENANO` → copiar `.uf2` |
| **Recuperación** | RPi GPIO + OpenOCD vía SWD (GPIO24=SWDIO, GPIO25=SWCLK) |

---

## Tabla cronológica de errores

| # | Orden | Síntoma | Causa raíz | Solución |
|---|---|---|---|---|
| 1 | Previo | nice!nano no entra en modo UF2 (doble-tap RST no funciona). Chip no responde. | Firmware ZMK sobrescrito por un `.uf2` incorrecto que activó **APPROTECT** (bloqueo del puerto de depuración). Chip bloqueado completamente. | Recuperación vía OpenOCD en RPi: `sudo openocd -f rpi_nrf.cfg -c "init; nrf52_recover; exit"`. Conexión SWD con GPIO24→SWDIO, GPIO25→SWCLK. |
| 2 | Previo | Bootloader ausente después de recuperación (chip borrado, no hay UF2). | `nrf52_recover` borra todo el flash, incluido el bootloader. | Flashear bootloader vía OpenOCD: `nice_nano_bootloader-0.10.0_s140_6.1.1.hex`, luego remover SoftDevice con `update-nice_nano_bootloader-0.10.0_nosd.uf2` copiado a `NICENANO`. |
| 3 | Build #1 | Compiló pero NO enumera USB al flashear. | Board `adafruit_feather_nrf52840` + stack USB legacy (`USB_DEVICE_STACK`). El stack legacy está deprecado y el board feather no tiene la configuración USB correcta para el Pro Micro. | Descartado. Cambiar de board target. |
| 4 | Build #2 | Compiló pero NO enumera USB. | Board `adafruit_feather_nrf52840` + stack USB nuevo (`USB_DEVICE_STACK_NEXT`). El board feather carece de `cdc_acm_serial.dtsi` y su configuración de pines USB no coincide con el hardware real (Pro Micro). | Descartado. Probar board más cercano al hardware. |
| 5 | Build #3 | USB enumera (`2fe3:0004`, `/dev/ttyACM0`) pero **NO responde a comandos Spinel**. | Board `nrf52840dongle/nrf52840` + stack nuevo. El USB funciona, pero el driver CDC ACM UART (`zephyr,cdc-acm-uart`) no estaba configurado en la build para el nuevo stack. OpenThread no recibe/transmite datos Spinel. | Se asumió erróneamente que el driver no existía. En realidad sí existe (`usbd_cdc_acm.c`) pero faltaba habilitarlo con `CONFIG_USBD_CDC_ACM_CLASS=y`. |
| 6 | Build #4 | No compiló. Error de Kconfig. | Board `nrf52840dongle/nrf52840` + stack legacy. El stack legacy tiene conflictos de configuración con este board en Zephyr v4.4.0. | Descartado. |
| 7 | Build #5 | Compiló pero NO tiene USB. | Board `nrf52840dk/nrf52840` (Development Kit). Este board usa UART físico vía J-Link, no USB CDC ACM nativo. | Descartado. No sirve para conexión USB directa. |
| 8 | Build #6 | No compiló. Workspace corrupto. | Zephyr `main` (rama de desarrollo). El workspace quedó en estado inconsistente tras cambiar de rama. | Descartado. Volver a Zephyr v4.4.0 estable. |
| 9 | Build #7 | Compiló pero NO enumera USB. | `ot-nrf528xx` (SDK legacy de Nordic) con `USB_trans`. El stack USB de Nordic (`app_usbd`) no inicializó correctamente en el hardware Pro Micro (posiblemente falta configuración de pines VUSB/REG0). | Descartado. SDK legacy no mantenido para nuevos proyectos. |
| 10 | Build #8 | Compiló para UART físico, pendiente de test. | `ot-nrf528xx` con `UART_trans`. Requiere conectar pines UART (D0=TX, D1=RX) a un adaptador USB-UART externo (CP2102/FT232). No usa el USB nativo del nRF52840. | Descartado como solución principal. Implica hardware adicional. |
| 11 | Flash #9 (v1) | Compiló con board **`promicro_nrf52840/nrf52840/uf2`** + stack legacy. **NO enumera USB** al flashear. `lsusb` no muestra ningún dispositivo Nordic. | El stack USB legacy (`USB_DEVICE_STACK`) no funciona en el hardware Pro Micro nRF52840 con las configuraciones disponibles en Zephyr v4.4.0. Aunque el driver CDC ACM UART existe en el stack legacy, el controlador USB subyacente no logra enumerar. | **Error de Kconfig previo corregido:** se removió `CONFIG_SERIAL_SUPPORT_INTERRUPT=y` del archivo `boards/promicro_nrf52840_nrf52840_uf2.conf` (no es directamente configurable en Zephyr v4.4.0). Pero el build resultante no enumeró USB de todas formas. |
| 12 | Flash #10 (v2) | ✅ **ÉXITO**: USB enumera `2fe3:0004`, `/dev/ttyACM0` creado, Spinel responde `RESET_POWER_ON`, `PROTOCOL_VERSION=4.3`, `NCP_VERSION`, `HWADDR`. | Usó board `promicro_nrf52840/nrf52840/uf2` + **stack USB nuevo** (`USB_DEVICE_STACK_NEXT`) + **driver CDC ACM UART habilitado explícitamente** (`CONFIG_USBD_CDC_ACM_CLASS=y`) + inicialización al boot (`CDC_ACM_SERIAL_INITIALIZE_AT_BOOT=y`). El stack nuevo sí enumera en este hardware, y `usbd_cdc_acm.c` (en `subsys/usb/device_next/class/`) implementa correctamente la UART API que OpenThread necesita para Spinel. | Firmware final: `ot-rcp-promicro-v2.uf2`. |

---

## Detalle de cada error

### Error 1 — APPROTECT: chip bloqueado, no entra en modo UF2

- **Síntoma**: El nice!nano no respondía al doble-tap RST. No aparecía la unidad `NICENANO`. `lsusb` no mostraba `239a:00b3`.
- **Causa**: Se flasheó un `.uf2` incorrecto (no compatible con el bootloader Adafruit) que activó el mecanismo de protección APPROTECT del nRF52840. Esto bloquea el acceso al puerto de depuración (SWD) y deja el chip en un estado inaccesible por métodos normales.
- **Diagnóstico**: No había respuesta USB ni SWD. El chip estaba "muerto" desde la perspectiva del host. Se confirmó intentando flashear con OpenOCD vía ST-LINK en la PC y el debugger no podía conectar.
- **Solución**: Conexión SWD directamente desde una Raspberry Pi 4 usando los pines GPIO:
  - GPIO24 (pin 18) → SWDIO (D18 en el nice!nano)
  - GPIO25 (pin 22) → SWCLK (D21 en el nice!nano)
  - GND → GND
  - Alimentación: USB directo al nice!nano
  - Comando: `sudo openocd -f rpi_nrf.cfg -c "init; nrf52_recover; exit"`
  - La recuperación fuerza un borrado completo del chip (incluyendo APPROTECT, flash, y UICR).

### Error 2 — Bootloader ausente

- **Síntoma**: Después de `nrf52_recover`, el chip estaba completamente borrado. No había bootloader.
- **Causa**: `nrf52_recover` borra todo el contenido de la flash (1 MB) y resetea los registros UICR.
- **Solución**: Flashear el bootloader Adafruit v0.10.0 en dos pasos:
  1. Vía OpenOCD: `nice_nano_bootloader-0.10.0_s140_6.1.1.hex` (incluye SoftDevice S140)
  2. Vía UF2: copiar `update-nice_nano_bootloader-0.10.0_nosd.uf2` a la unidad `NICENANO` para remover el SoftDevice (no necesario para RCP)

### Error 3-4 — Board `adafruit_feather_nrf52840` no enumera USB

- **Síntoma**: Firmware compilado correctamente pero al flashear el nice!nano no aparece en `lsusb`.
- **Causa**: El board `adafruit_feather_nrf52840` tiene un layout de pines y configuración de USB diferente al Pro Micro nRF52840. Aunque ambos usan el mismo SoC (nRF52840), las diferencias en el circuito (LEDs, regulador, pines expuestos) hacen que el DTS del feather no coincida con el hardware real del nice!nano.
- **Diagnóstico**: Se verificó que el firmware generado tenía `CONFIG_FLASH_LOAD_OFFSET=0x26000` (correcto) y `CONFIG_USB_DEVICE_STACK=y` (stack legacy). `lsusb` no mostraba ningún dispositivo nuevo.
- **Solución**: Cambiar al board `promicro_nrf52840/nrf52840/uf2` que es específico para el Pro Micro nRF52840 con bootloader Adafruit UF2.

### Error 5 — nrf52840dongle con stack nuevo: USB enumera pero Spinel no responde

- **Síntoma**: `lsusb` muestra `2fe3:0004 NordicSemiconductor CDC ACM serial backend`. Aparece `/dev/ttyACM0`. Pero al enviar tramas Spinel (RESET, PROP_VALUE_GET), no hay respuesta.
- **Causa**: Se asumió erróneamente que "Zephyr v4.4.0 NO tiene driver UART para `zephyr,cdc-acm-uart` en el nuevo stack USB". En realidad, el driver **sí existe**: `subsys/usb/device_next/class/usbd_cdc_acm.c` con `DT_DRV_COMPAT zephyr_cdc_acm_uart`. Lo que faltaba era:
  1. Habilitar `CONFIG_USBD_CDC_ACM_CLASS=y` (el Kconfig del nuevo stack)
  2. Configurar la inicialización al boot con `CONFIG_CDC_ACM_SERIAL_INITIALIZE_AT_BOOT=y`
  3. Conectar `zephyr,ot-uart = &board_cdc_acm_uart` en el devicetree overlay
- **Estado**: Build funcional en cuanto a USB, pero incompleto en cuanto a Spinel. Sirvió para confirmar que el stack nuevo sí enumera en este hardware.

### Error 11 — Build v1: stack legacy no enumera en Pro Micro

- **Síntoma**: Firmware compilado para `promicro_nrf52840/nrf52840/uf2` con stack USB legacy. Flasheo exitoso (unidad `NICENANO` desaparece tras copiar UF2). Pero `lsusb` no muestra `2fe3:0100` ni ningún dispositivo nuevo. El nice!nano queda "invisible" en USB.
- **Causa**: El stack USB legacy (`CONFIG_USB_DEVICE_STACK=y`) usa el driver `usb_dc_nrfx.c` que, por razones de configuración de clock o inicialización del periférico USBD en el Pro Micro, no logra que el host reconozca el dispositivo. El stack legacy está deprecado en Zephyr y su soporte para boards no-Nordic-DK es limitado.
- **Diagnóstico**: Se verificó el `.config` generado: `CONFIG_USB_DEVICE_STACK=y`, `CONFIG_USB_CDC_ACM=y`, `CONFIG_FLASH_LOAD_OFFSET=0x26000`. La configuración era correcta en teoría. Se verificó que la partición DTS `nrf52840_partition_uf2_sdv6.dtsi` SÍ existe en el árbol (estaba en `dts/arm/nordic/`). El problema era puramente del stack USB legacy.
- **Error de compilación previo**: Antes de compilar, el build falló con `error: SERIAL_SUPPORT_INTERRUPT is not directly user-configurable`. Se corrigió removiendo la línea `CONFIG_SERIAL_SUPPORT_INTERRUPT=y` del archivo `boards/promicro_nrf52840_nrf52840_uf2.conf`.

### Error 12 — Build v2 (SOLUCIÓN FINAL)

- **Cambio clave respecto a Build #3 (dongle) y Build #5 (DK)**: Se usó el board correcto (`promicro_nrf52840/nrf52840/uf2`), el stack USB correcto (`USB_DEVICE_STACK_NEXT`), y se habilitó **explícitamente** el driver CDC ACM UART del nuevo stack (`CONFIG_USBD_CDC_ACM_CLASS=y`) con inicialización al boot.
- **Cambio clave respecto a Build v1 (stack legacy)**: Se cambió del stack legacy al stack nuevo. El stack nuevo (`usbd_cdc_acm.c`) maneja correctamente la enumeración USB en el hardware Pro Micro.
- **Archivos de configuración creados**:
  - `/tmp/rcp-new-usb.conf` — Kconfig fragment con `USB_DEVICE_STACK_NEXT=y`, `USBD_CDC_ACM_CLASS=y`, `CDC_ACM_SERIAL_INITIALIZE_AT_BOOT=y`
  - Se usó el overlay `boards/nrf52840dongle_nrf52840.overlay` del sample (referencia `board_cdc_acm_uart` ya definido en el DTS del board)

---

## Compilación final (comandos exactos)

### Precondiciones

```bash
# Workspace Zephyr v4.4.0 ya inicializado en ~/Documentos/Zephyr/
export ZEPHYR_BASE="/home/juan-david/Documentos/Zephyr/external/zephyr"
export ZEPHYR_SDK_INSTALL_DIR="/home/juan-david/Documentos/Zephyr/zephyr-sdk-0.16.5-1"
```

### Kconfig fragment (`/tmp/rcp-new-usb.conf`)

```
CONFIG_USB_DEVICE_STACK_NEXT=y
CONFIG_USB_DEVICE_STACK=n
CONFIG_SERIAL=y
CONFIG_USBD_CDC_ACM_CLASS=y
CONFIG_CDC_ACM_SERIAL_INITIALIZE_AT_BOOT=y
CONFIG_CDC_ACM_SERIAL_ENABLE_AT_BOOT=y
CONFIG_BOARD_SERIAL_BACKEND_CDC_ACM=n
CONFIG_CONSOLE=n
CONFIG_UART_CONSOLE=n
CONFIG_LOG_BACKEND_UART=n
CONFIG_CDC_ACM_SERIAL_VID=0x2FE3
CONFIG_CDC_ACM_SERIAL_PID=0x0004
```

### Comando de compilación

```bash
cd /home/juan-david/Documentos/Zephyr
rm -rf build/promicro-rcp2
west build \
  -b promicro_nrf52840/nrf52840/uf2 \
  external/zephyr/samples/net/openthread/coprocessor \
  -d build/promicro-rcp2 \
  -p \
  -- \
  -DEXTRA_CONF_FILE="overlay-rcp.conf;/tmp/rcp-new-usb.conf" \
  -DEXTRA_DTC_OVERLAY_FILE="boards/nrf52840dongle_nrf52840.overlay"
```

### Resultado

```
Memory region         Used Size  Region Size  %age Used
           FLASH:      131116 B       792 KB     16.17%
             RAM:       71160 B       256 KB     27.15%
Converted to uf2, output size: 262656, start address: 0x26000
```

Archivos generados:
- `/home/juan-david/Documentos/Zephyr/build/promicro-rcp2/zephyr/zephyr.uf2` (262656 bytes)
- `/home/juan-david/Documentos/Zephyr/build/promicro-rcp2/zephyr/zephyr.hex`
- Copia final: `/home/juan-david/ot-rcp-promicro-v2.uf2` (262656 bytes = 263 KB)

### Configuración verificada en `.config`

| Símbolo | Valor |
|---|---|
| `CONFIG_FLASH_LOAD_OFFSET` | `0x26000` |
| `CONFIG_USE_DT_CODE_PARTITION` | `y` |
| `CONFIG_USB_DEVICE_STACK_NEXT` | `y` |
| `CONFIG_USB_DEVICE_STACK` | `n` |
| `CONFIG_USBD_CDC_ACM_CLASS` | `y` |
| `CONFIG_CDC_ACM_SERIAL_INITIALIZE_AT_BOOT` | `y` |
| `CONFIG_CDC_ACM_SERIAL_ENABLE_AT_BOOT` | `y` |
| `CONFIG_CDC_ACM_SERIAL_VID` | `0x2FE3` |
| `CONFIG_CDC_ACM_SERIAL_PID` | `0x0004` |
| `CONFIG_OPENTHREAD_COPROCESSOR_RCP` | `y` |
| `CONFIG_OPENTHREAD_COPROCESSOR_NCP` | `n` |
| `CONFIG_CONSOLE` | `n` |
| `CONFIG_BOARD_SERIAL_BACKEND_CDC_ACM` | `n` |
| `zephyr,ot-uart` (DTS) | `&board_cdc_acm_uart` |

---

## Flasheo

```bash
# 1. Conectar nice!nano por USB a la PC (Vivobook)
# 2. Doble-tap RST (tocar RST y GND con pinzas, 2 veces rápido)
# 3. Verificar que aparece la unidad NICENANO:
lsblk | grep NICENANO           # debe mostrar /media/juan-david/NICENANO
lsusb | grep 239a:00b3          # Adafruit bootloader

# 4. Copiar firmware:
cp /home/juan-david/ot-rcp-promicro-v2.uf2 /media/juan-david/NICENANO/

# 5. Esperar reboot automático (~3 segundos)
# 6. Verificar enumeración:
lsusb | grep 2fe3:0004          # NordicSemiconductor CDC ACM serial backend
ls /dev/ttyACM0                 # Puerto serial creado
ls /dev/serial/by-id/usb-Zephyr* # Path persistente
```

---

## Verificación Spinel

```python
import serial, time, struct

ser = serial.Serial('/dev/ttyACM0', 115200, timeout=2)

def crc16_x25(data):
    crc = 0xFFFF
    for b in data:
        crc ^= b
        for _ in range(8):
            crc = (crc >> 1) ^ 0x8408 if crc & 1 else crc >> 1
    crc ^= 0xFFFF
    return crc & 0xFFFF

def hdlc_frame(data):
    crc = crc16_x25(data)
    return bytes([0x7E]) + data + struct.pack('<H', crc) + bytes([0x7E])

# RESET
ser.write(hdlc_frame(bytes([0x80, 0x01])))
ser.flush()
time.sleep(0.3)
r = ser.read(256)
# Respuesta esperada: 7e80060070ee747e (LAST_STATUS=RESET_POWER_ON)
# CRC OK: la trama decodifica como header=0x80, cmd=0x06, key=0x00, val=0x70

# PROTOCOL_VERSION
tid = 1
ser.write(hdlc_frame(bytes([0x80 | tid, 0x02, 0x01])))
ser.flush()
r = ser.read(256)
# Respuesta: header=0x81, cmd=0x06, key=0x01, val=0x0403 (v4.3)

# NCP_VERSION
tid = 2
ser.write(hdlc_frame(bytes([0x80 | tid, 0x02, 0x02])))
ser.flush()
r = ser.read(256)
# Respuesta: "OPENTHREAD/e4d97681c; Zephyr; May 12 2026 19:52:22"

# HWADDR
tid = 3
ser.write(hdlc_frame(bytes([0x80 | tid, 0x02, 0x08])))
ser.flush()
r = ser.read(256)
# Respuesta: f4:ce:36:ad:ca:51:da:ae

ser.close()
```

Comandos probados exitosamente:

| Comando Spinel | Respuesta |
|---|---|
| `RESET` (cmd=0x01) | `LAST_STATUS=RESET_POWER_ON` (0x70) |
| `PROP_VALUE_GET PROTOCOL_VERSION` (key=1) | `4.3` |
| `PROP_VALUE_GET NCP_VERSION` (key=2) | `OPENTHREAD/e4d97681c; Zephyr; May 12 2026 19:52:22` |
| `PROP_VALUE_GET HWADDR` (key=8) | `f4:ce:36:ad:ca:51:da:ae` |

---

## Archivos generados

| Archivo | Ruta | Tamaño | Descripción |
|---|---|---|---|
| Firmware final UF2 | `/home/juan-david/ot-rcp-promicro-v2.uf2` | 263 KB | Firmware RCP funcional (stack USB nuevo) |
| Firmware final HEX | `/home/juan-david/ot-rcp-promicro-v2.hex` | 369 KB | Mismo firmware en formato Intel HEX |
| Firmware v1 UF2 (fallido) | `/home/juan-david/ot-rcp-promicro-uf2.uf2` | 236 KB | Stack legacy (no enumera USB) |
| Kconfig fragment | `/tmp/rcp-new-usb.conf` | — | Configuración USB para stack nuevo |
| Build dir v1 | `~/Documentos/Zephyr/build/promicro-rcp/` | — | Build con stack legacy |
| Build dir v2 | `~/Documentos/Zephyr/build/promicro-rcp2/` | — | Build con stack nuevo (funcional) |
| Board conf corregido | `~/Documentos/Zephyr/external/zephyr/samples/net/openthread/coprocessor/boards/promicro_nrf52840_nrf52840_uf2.conf` | — | Se removió `CONFIG_SERIAL_SUPPORT_INTERRUPT=y` |

---

## Resumen del problema principal

El desafío central fue encontrar la combinación correcta de **board target + stack USB + driver CDC ACM** para que el nRF52840 del nice!nano actuara como RCP sobre USB:

1. **Board target**: `promicro_nrf52840/nrf52840/uf2` es el único board en Zephyr v4.4.0 que coincide exactamente con el hardware (Pro Micro nRF52840 + bootloader Adafruit UF2). Intentos con `adafruit_feather_nrf52840`, `nrf52840dongle` y `nrf52840dk` fallaron por diferencias en la configuración de pines/USB.

2. **Stack USB**: El stack legacy (`USB_DEVICE_STACK`) tiene el driver CDC ACM UART tradicional pero **no enumera** en el hardware Pro Micro. El stack nuevo (`USB_DEVICE_STACK_NEXT`) **sí enumera** pero su driver CDC ACM (`usbd_cdc_acm.c`) requiere ser habilitado explícitamente con `CONFIG_USBD_CDC_ACM_CLASS=y` (el Kconfig es diferente al del stack legacy).

3. **Offset de flash**: El bootloader Adafruit ocupa `0x00000-0x25FFF` (152 KB). La aplicación debe cargarse en `0x26000`. El DTS `nrf52840_partition_uf2_sdv6.dtsi` define correctamente esta partición, y `CONFIG_USE_DT_CODE_PARTITION=y` asegura que el linker respete el offset. Sin esto, la aplicación sobrescribiría el bootloader.

4. **Consola vs. Spinel**: Es crítico deshabilitar la consola (`CONFIG_CONSOLE=n`, `CONFIG_BOARD_SERIAL_BACKEND_CDC_ACM=n`) para que OpenThread tome control exclusivo del CDC ACM UART vía `zephyr,ot-uart`.

**La combinación ganadora**: `promicro_nrf52840/nrf52840/uf2` + `USB_DEVICE_STACK_NEXT` + `USBD_CDC_ACM_CLASS` + `CDC_ACM_SERIAL_INITIALIZE_AT_BOOT` + `overlay-rcp.conf` (RCP mode) + overlay DTS que apunta `zephyr,ot-uart` a `&board_cdc_acm_uart`.
