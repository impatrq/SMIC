# Cómo cambió la alimentación del módulo del volante

El módulo del volante (ESP32 + sensor capacitivo) va dentro del cubrevolante y no tiene cables al
auto, así que necesita su propia batería. Esta es la evolución de esa parte.

## Primera versión: dos pilas 18650

- La idea inicial era usar **dos pilas 18650 de 3000 mAh** con una base de carga.
- Con deep sleep, BLE y una lectura cada 300 ms, la autonomía estimada era de **21 días**
  (cálculo del 24/04).
- También se diseñó en KiCad una PCB de cargador para las 18650 (ver la carpeta de campo).

## Versión actual: una LiPo de 3,7 V y 1000 mAh

- Se cambiaron las dos 18650 por **una sola batería de litio de 3,7 V y 1000 mAh**.
- Así el módulo queda mucho más chico y entra dentro del cubrevolante.
- Se sacó el cargador externo de las 18650.

## Por qué alcanza con 1000 mAh

- La ESP32 pasa la mayor parte del tiempo en **deep sleep**, donde consume muy poco.
- Solo se queda despierta cuando se anuncia por Bluetooth (ventanas de 4 s) o cuando la Raspberry
  está conectada y le pide datos.
- Si el auto no está en uso, el módulo se puede apagar con su interruptor.

## Cuidados de la batería

- No abrirla, no perforarla, no dejarla al calor ni golpearla.
- Si el módulo no tiene batería, se puede alimentar con un cable micro USB.

Ver también `docs/firmware/volante_ble.md` para el funcionamiento del deep sleep y la ventana de
anuncio.
