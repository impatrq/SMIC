# GPS GY-NEO6MV2

Usamos el módulo **GY-NEO6MV2** (chip u-blox NEO-6M) para saber dónde está el vehículo y mandar la
posición al panel web. El código está en `sensores/gps.py`.

## Conexión

| GPS | Raspberry Pi 4 |
|---|---|
| VCC | 3,3 V o 5 V |
| GND | GND |
| TX | GPIO5 (RXD3) |
| RX | GPIO4 (TXD3) |

Usamos la **UART3** y no la principal porque la principal ya la ocupa el SIM800L. Para activarla
hay que agregar esta línea en `/boot/firmware/config.txt` y reiniciar:

```
dtoverlay=uart3
```

Después de eso aparece el puerto `/dev/ttyAMA3`. El GPS trabaja a **9600 baudios**.

## Qué hace el programa

1. Lee las líneas que manda el GPS (formato NMEA) y comprueba que lleguen bien con el checksum.
2. De las tramas **$GPGGA** saca la latitud, longitud, altura, satélites y HDOP.
3. De las tramas **$GPRMC** saca si el dato es válido y la velocidad (la pasa de nudos a km/h).
4. Cada **10 segundos** manda la última posición al servidor con un POST a `/api/gps`.
5. Si no hay internet, guarda hasta **500 posiciones** y las manda cuando vuelve la conexión.

## La precisión

El NEO-6M no dice la precisión en metros, solo el **HDOP** (un número que indica qué tan buena es
la posición). Para mostrar algo en metros lo multiplicamos por 2,5 m, que es el error típico de
este GPS.

## Cosas que aprendimos

- La primera vez que se prende puede tardar varios minutos en "engancharse" (tener fix). Adentro
  de un edificio a veces no engancha nunca: hay que probarlo cerca de una ventana o afuera.
- La antenita tiene que ir mirando hacia arriba.
- Para probarlo solo: `python -m sensores.gps`
