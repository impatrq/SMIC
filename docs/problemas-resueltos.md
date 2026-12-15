# Problemas que fuimos encontrando y cómo los resolvimos

## El panel mostraba eventos repetidos

Al principio se mandaba un aviso al servidor por cada cuadro (frame) en
el que se detectaban los ojos cerrados, en vez de uno solo por evento.
Esto hacía que un mismo episodio de somnolencia apareciera varias veces
en el panel. Se resolvió mandando un solo aviso por episodio, no por
cada frame analizado.

## ffmpeg no podía procesar el mismo video que estaba escribiendo

Para convertir los clips grabados a un formato que se pueda reproducir
en el navegador, usamos ffmpeg. El problema era que ffmpeg no puede leer
y escribir el mismo archivo `.mp4` al mismo tiempo. Se resolvió guardando
primero en un archivo temporal y después moviéndolo al nombre final.

## Cambiar el modelo de la base de datos no alcanza

Cuando se agregó un campo nuevo a una tabla de la base de datos (por
ejemplo, el campo que indica si un clip es del conductor o de la
dashcam), descubrimos que la función que crea las tablas
(`db.create_all()`) no actualiza las tablas que ya existen. Hubo que
hacer el cambio a mano en la base de datos.

## El servidor no se conectaba a la base de datos en Vercel

Al mover el servidor a Vercel, la conexión a la base de datos Postgres
fallaba. El problema era el driver de conexión: se resolvió indicando
explícitamente en la dirección de conexión que se use el driver
`psycopg2`.
