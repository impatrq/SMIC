# Firmware del volante (ESP32 por Bluetooth)

El volante tiene una ESP32 con un sensor capacitivo hecho con papel aluminio. Sirve para saber si
el conductor tiene las manos en el volante y le avisa a la Raspberry por Bluetooth (BLE).

El código está en `esp32/esp32-prueba/esp32_smic/src/main.cpp` y se programa con PlatformIO.

La prueba del sensor táctil en el GPIO4 y la idea del deep sleep ya están explicadas en
`docs/ESP32 2_6.pdf`. Acá queda documentado cómo quedó la **versión final con Bluetooth**.

## Datos del Bluetooth

| Dato | Valor |
|---|---|
| Nombre del dispositivo | `SMIC-Volante` |
| UUID del servicio | `12345678-1234-1234-1234-123456789abc` |
| UUID de la característica | `abcdefab-cdef-abcd-efab-cdefabcdefab` |
| Mensaje que manda | `{"valor": 15, "contacto": 1}` |

`valor` es lo que leyó el sensor y `contacto` es 1 si hay mano y 0 si no.

## La ventana de anuncio (cambio respecto del diseño original)

En el diseño original la ESP32 se despertaba cada 500 ms y volvía a dormir. Con Bluetooth eso no
funcionó, porque la Raspberry no llegaba a encontrarla en tan poco tiempo. Por eso quedó así:

1. Cuando se despierta, se queda **4 segundos anunciándose** por Bluetooth para que la Raspberry
   la encuentre.
2. Si nadie se conecta en esos 4 segundos, se va a **deep sleep durante 1 segundo** y vuelve a
   empezar.
3. Si la Raspberry se conecta, **no duerme** (si durmiera se cortaría la conexión) y manda el estado
   del sensor **cada 200 ms**.
4. Si la Raspberry se desconecta, vuelve a anunciarse otros 4 segundos.

## Del lado de la Raspberry

`sensores/volante_ble.py` busca el dispositivo `SMIC-Volante`, se conecta y recibe los mensajes.
Para no mandar 5 mensajes por segundo al servidor, solo avisa cuando **cambia** el contacto (y por
WiFi, además, cada 5 segundos). Cuando no hay manos en el volante manda una alerta
"Sin contacto con el volante".
