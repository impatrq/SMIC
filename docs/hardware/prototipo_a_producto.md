# Cambios para pasar de prototipo a producto

El prototipo que tenemos sirve para mostrar que SMIC funciona, pero para que se pueda instalar en
un auto o en una flota y que dure, hay varias cosas que habría que cambiar.

## Cámara

- **Ahora:** webcams USB comunes.
- **Producto:** una cámara **NoIR** (sin filtro infrarrojo) con LEDs infrarrojos. De noche una
  webcam común casi no ve la cara del conductor, y la NoIR con luz infrarroja sí, sin encandilar
  al que maneja.

## Carcasa

- **Ahora:** piezas impresas en PLA.
- **Producto:** imprimir en **PETG o ASA**. Dentro de un auto al sol se pasan fácil los 60 °C y el
  PLA a esa temperatura se ablanda y se deforma. El PETG y el ASA aguantan bastante más calor, y el
  ASA además aguanta el sol sin ponerse quebradizo.

## Memoria

- **Ahora:** una microSD común.
- **Producto:** una **microSD industrial** (o de alta resistencia). SMIC está grabando y borrando
  clips todo el tiempo, y una tarjeta común se gasta rápido con tanta escritura. Las industriales
  están hechas para eso y también aguantan mejor la temperatura.

## Alimentación

- **Ahora:** en el taller la Pi la alimentamos desde la compu.
- **Producto:** step-down propio para cada parte (5,1 V para la Pi y 4,0 V para el SIM800L)
  tomado de los 12 V del auto, con fusible y protección contra los picos que tiene la instalación
  eléctrica del auto cuando se arranca el motor.

## Instalación

- Que todo arranque solo al dar contacto, sin tener que tocar nada (esto ya lo hace el servicio
  `smic.service`).
- Que los cables y las cámaras queden fijos y no se puedan desenchufar con las vibraciones.
