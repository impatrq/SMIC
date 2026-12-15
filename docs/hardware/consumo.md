# Estimación de consumo por componente

Antes de elegir los step-down necesitábamos saber más o menos cuánta corriente pide todo el
sistema. Como todavía no lo medimos con todo andando junto, armamos esta **estimación** con los
valores típicos de cada componente (hojas de datos y recomendaciones del fabricante).

## Rama de 5,1 V (Raspberry Pi y lo que cuelga de ella)

| Componente | En reposo | Trabajando |
|---|---|---|
| Raspberry Pi 4 | ~0,6 A | 1,2 – 1,5 A (con las cámaras y el análisis andando) |
| Webcam del conductor (USB) | ~0,2 A | hasta 0,5 A |
| Webcam del camino (USB) | ~0,2 A | hasta 0,5 A |
| GPS GY-NEO6MV2 | ~0,05 A | ~0,05 A |
| **Total aproximado** | **~1 A** | **~2,2 – 2,5 A** |

Además, cuando la Pi arranca puede tener picos de casi **3 A** por un momento. Por eso la
fundación Raspberry recomienda una fuente de 3 A para la Pi 4, y por eso elegimos un regulador de
5 A para esta rama (ver `justificacion_xl4005.md`).

## Rama de 4,0 V (SIM800L)

El SIM800L consume poco la mayor parte del tiempo, pero cuando transmite hace **picos de hasta
2 A** que duran muy poquito. Por eso va en una rama aparte con su propio regulador, así esos picos
no le bajan la tensión a la Pi.

## Volante

La ESP32 del volante **no** se alimenta del auto: tiene su propia batería de 3,7 V y 1000 mAh y
pasa la mayor parte del tiempo en deep sleep.

## Qué falta

- Medir el consumo real con el tester en serie, con todo el sistema funcionando a la vez.
- Comparar la medición con esta tabla y corregir lo que haga falta.
