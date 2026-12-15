# Qué hace cada endpoint del servidor

El servidor (carpeta `servidor-smic/SMIC-Server`) recibe la info que manda la
Raspberry Pi y se la muestra al usuario en el panel web.

## `POST /api/video`

Recibe un clip de video (del conductor o de la dashcam) y lo guarda.
El dispositivo manda uno cada vez que termina de grabar un evento.

## `POST /api/camara`

Recibe un evento de la cámara: si fue somnolencia o distracción, con qué
nivel de gravedad, y a qué video corresponde.

## `POST /api/alerta`

Recibe las alertas que manda el módulo SIM800L: el tipo de alerta y la
ubicación (latitud y longitud) para mostrarla como un marcador en el mapa
del panel.

## `POST /api/gps`

Recibe la posición del GPS cada 10 segundos aproximadamente, para tener la
ubicación del vehículo sin depender solo de la ubicación por celda (GSM),
que es menos precisa.

## Por qué está dividido así

Cada tipo de dato (video, evento de cámara, alerta con ubicación, posición
GPS) tiene su propio endpoint para que cada parte del dispositivo
(cámara, SIM800L, GPS) mande justo lo que le corresponde, sin mezclar todo
en un solo mensaje.
