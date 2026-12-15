# Mantenimiento y solución de problemas del equipo

## Mantenimiento

| Parte | Qué hacer |
|---|---|
| Cámaras | Limpiar el lente con un paño suave y seco; no cambiarles la orientación |
| Cubrevolante | Que el cable de cobre no tenga dobleces ni cortes (es lo que mide el contacto de las manos) |
| Batería del volante | LiPo de 3,7 V y 1000 mAh: no abrirla, no perforarla, no dejarla al calor ni golpearla |
| Conexiones | Revisar cada tanto que los conectores estén firmes (el auto vibra) |
| SIM de datos | Mantener el plan activo con saldo para que lleguen las alertas |
| Humedad | Los módulos no son resistentes al agua: evitar líquidos |

Los clips se borran de la Raspberry una vez que se suben al servidor, así que la memoria no se
llena mientras el equipo pueda sincronizar.

## Problemas comunes

| Problema | Posible causa y qué hacer |
|---|---|
| No suena ninguna alerta | Revisar la alimentación y que el servicio `smic` esté corriendo. Revisar que el buzzer o el parlante estén conectados. |
| La Raspberry se reinicia o avisa bajo voltaje | Alimentación insuficiente: revisar el cable, la conexión al conector de 12 V y el step-down de 5,1 V. |
| No llegan alertas al panel | Revisar que la SIM tenga datos y señal y que la antena esté conectada. Las alertas se reenvían cuando vuelve la conexión. |
| Los clips no aparecen en el panel | Los clips se suben solo por WiFi. Conectar el sistema al WiFi y esperar unos minutos. |
| El volante siempre figura sin contacto | Revisar que el módulo esté prendido y con batería, y que el cable de cobre esté conectado y toque las manos. |
| No se detecta la cara | Mejorar la luz, limpiar el lente o mover la cámara. Evitar anteojos oscuros. |
| La dashcam no graba | Volver a conectar el USB y reiniciar el sistema. Ver `docs/camaras/identificacion_webcams.md`. |
| La alerta tarda mucho en llegar | La red 2G puede demorar varios segundos (hasta decenas) en entregar el aviso. |
