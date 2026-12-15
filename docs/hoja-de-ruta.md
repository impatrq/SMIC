# Qué falta para que SMIC sea un producto terminado

Hoy SMIC es un prototipo que funciona, pero todavía necesita que alguien
se conecte por SSH para hacerlo andar. La idea es que, en la versión
final, el usuario solo tenga que enchufarlo y listo, sin tocar nada de
configuración.

## Próximos pasos

- **Imagen de la tarjeta SD lista para clonar:** armar una sola imagen
  con todo instalado y configurado, para poder copiarla directo a la SD
  de cada dispositivo nuevo, sin repetir toda la instalación a mano.
- **Que funcione solo, sin SSH ni terminal:** que el dispositivo arranque
  solo al encender el auto y haga todo automáticamente.
- **Subida de clips por Ethernet:** que el dispositivo pueda mandar los
  videos también por un cable de red, no solo por WiFi, para cuando el
  auto esté estacionado cerca de una red con cable.
- **Panel web más liviano:** pasar el panel de plantillas generadas por
  el servidor a una versión de HTML y JavaScript fija, que solo consulte
  la misma API, para que cargue más rápido.
