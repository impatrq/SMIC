# Cómo se protege el panel y la API

## Login del administrador

Para entrar al panel web hay que iniciar sesión con un usuario
administrador. Ese usuario se configura con una variable de entorno en el
servidor, no está escrito en el código. Así, si alguien ve el código del
repositorio, no puede entrar al panel igual.

## API key de cada equipo

Cada dispositivo SMIC instalado en un vehículo manda sus datos (videos,
eventos, alertas, GPS) con una clave propia (API key) en cada pedido al
servidor. El servidor revisa esa clave antes de guardar nada.

Esto sirve para dos cosas:

1. Que un dispositivo de otro proyecto no pueda mandar datos falsos a
   nuestro servidor.
2. Que en el futuro, si hay varios SMIC instalados en distintos vehículos,
   se pueda saber qué datos mandó cada uno.
