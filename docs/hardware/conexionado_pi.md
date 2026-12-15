# Conexionado actual de la Raspberry Pi 4

Este es el armado que tenemos hoy funcionando en el prototipo.

## Resumen

| Qué | Cómo se conecta | Dónde aparece en la Pi |
|---|---|---|
| Webcam del conductor | USB | `/dev/v4l/by-path/...` (según el puerto) |
| Webcam del camino (dashcam) | USB | `/dev/v4l/by-path/...` (según el puerto) |
| GPS GY-NEO6MV2 | UART3: GPIO4 (TX) y GPIO5 (RX) | `/dev/ttyAMA3` |
| SIM800L | UART principal: GPIO14 (TX) y GPIO15 (RX) | `/dev/serial0` (`ttyAMA0`) |
| Volante (ESP32) | Bluetooth BLE, sin cables | nombre `SMIC-Volante` |
| Alimentación | 12 V del auto → step-down a 5,1 V | USB-C de la Pi |

## Detalles

### Cámaras
Son dos webcams USB. Como Linux les cambia el número (`/dev/video0`, `/dev/video1`) cada vez que
la Pi arranca, las identificamos por el **puerto USB donde están enchufadas**. Por eso cada cámara
tiene que ir siempre en el mismo puerto (ver `docs/camaras/identificacion_webcams.md`).

### GPS
- VCC del GPS → 3,3 V o 5 V de la Pi, GND → GND.
- TX del GPS → GPIO5 (RX3) y RX del GPS → GPIO4 (TX3).
- Hay que habilitar la UART3 poniendo `dtoverlay=uart3` en `/boot/firmware/config.txt`.

### SIM800L
- Va en la UART principal de la Pi (los pines 8 y 10 del conector).
- **No se alimenta desde la Pi**: tiene su propio step-down a 4,0 V (ver `docs/hardware/hoja_lm2596.md`).
- La GND del SIM800L tiene que estar unida a la GND de la Pi.

### Bluetooth
Usa el Bluetooth interno de la Pi. Lo que hay que cambiar en `config.txt` para que ande junto con
el SIM800L está en `scripts/pi/README_pi.md`.

### Alimentación
Los 12 V salen del encendedor del auto y bajan a 5,1 V con un módulo step-down. Mientras
probamos en el taller, la Pi la alimentamos directo desde la compu o con su fuente.
