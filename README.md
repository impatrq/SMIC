# SMIC - Sistema de Monitoreo Inteligente del Conductor

Proyecto de Prácticas Profesionalizantes de Aviónica, E.E.S.T. N°7 Quilmes.

## ¿Qué hace?

SMIC es un dispositivo que va instalado en el auto y se fija si el conductor
se está durmiendo o se distrae manejando. Si detecta algo raro, avisa al
toque con un sonido y guarda un video corto de ese momento para poder verlo
después desde una página web.

## ¿Cómo funciona, a grandes rasgos?

1. Una cámara mira la cara del conductor y otra graba el camino (dashcam).
2. Una Raspberry Pi 4 analiza en vivo esas imágenes con visión artificial
   para detectar ojos cerrados, cabeceos y distracción.
3. Un cubrevolante con un ESP32 avisa si las manos están en el volante.
4. Si pasa algo, suena un buzzer y se guarda un clip de video.
5. El clip y la alerta se suben a un servidor y se pueden ver en un panel
   web, con la hora, el tipo de evento y la ubicación.

## Equipo

- Pulido, Ignacio — software, datos y plataforma web
- Minutillo, Joaquín — coordinación del proyecto
- Przybylski, Facundo — armado del hardware
- Reyes, Joaquín — visión artificial y cámaras
- Ciliberto, Mattias — diseño e integración del sistema

## Partes principales del repositorio

- `camara/` — detección de somnolencia y distracción, dashcam
- `sensores/` — volante BLE y GPS
- `comunicacion/` — alertas por SIM800L / PPP y por WiFi
- `servidor-smic/` — servidor web (panel y API)
- `esp32/` — firmware del cubrevolante
- `PCB/` — diseños de las placas en KiCad
- `scripts/pi/` — scripts para configurar la Raspberry Pi
- `docs/` — toda la documentación del proyecto

## Dónde ver el proyecto

- Panel web: smic-henna.vercel.app
- Instagram: @smic.proyecto
- Contacto: smicimpa@gmail.com
