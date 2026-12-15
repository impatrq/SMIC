# Lista de materiales del prototipo

Estos son los componentes que tiene hoy el prototipo de SMIC armado en el taller.

## Unidad principal (en el auto)

| Cant. | Componente | Para qué se usa |
|---|---|---|
| 1 | Raspberry Pi 4 | Procesa las cámaras, detecta somnolencia y distracción y manda los datos |
| 1 | MicroSD | Sistema operativo, programa y clips grabados |
| 2 | Webcam USB | Una mira al conductor y otra al camino (dashcam) |
| 1 | GPS GY-NEO6MV2 (NEO-6M) con antena | Posición del vehículo |
| 1 | Módulo SIM800L con chip | Manda las alertas por datos móviles cuando no hay WiFi |
| 1 | Capacitor electrolítico grande (1000 – 4700 µF) | Aguanta los picos de corriente del SIM800L |
| 1 | Módulo step-down XL4005 | 12 V → 5,1 V para la Raspberry |
| 1 | Módulo step-down LM2596 | 12 V → 4,0 V para el SIM800L |
| 1 | Ficha de encendedor de auto (12 V) | Toma la alimentación del auto |
| — | Cables, borneras y conectores | Conexiones entre módulos |

## Volante

| Cant. | Componente | Para qué se usa |
|---|---|---|
| 1 | ESP32 | Lee el sensor y avisa a la Pi por Bluetooth |
| 1 | Sensor capacitivo de papel aluminio | Detecta si hay manos en el volante (GPIO4) |
| 1 | Batería de litio 3,7 V 1000 mAh | Alimenta la ESP32 del volante |
| 1 | Cubrevolante | Va el sensor por dentro |

## Carcasas

| Cant. | Componente | Para qué se usa |
|---|---|---|
| — | Piezas impresas en 3D | Carcasa de la unidad principal y soporte de las cámaras |

## Notas

- Los costos del equipo están en la parte de negocio del proyecto.
- Los cambios que habría que hacer para pasar a producto (cámara NoIR, carcasa en PETG o ASA,
  microSD industrial) están en `prototipo_a_producto.md`.
