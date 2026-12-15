# Análisis térmico del LM2596 a 2,2 A sin disipador

La primera idea era alimentar toda la rama de 5 V (la Pi y las cámaras) con un LM2596. Como esa
rama puede pedir unos 2,2 A seguidos (ver `consumo.md`), hicimos la cuenta para ver si el
regulador lo aguantaba sin disipador.

## La cuenta

Datos: entra 12 V, sale 5 V, a 2,2 A.

1. **Potencia que entrega:** 5 V × 2,2 A = **11 W**
2. **Potencia que toma de la batería:** el LM2596 en estas condiciones tiene una eficiencia de
   alrededor del 78 %, entonces 11 W / 0,78 ≈ **14,1 W**
3. **Potencia que se pierde en calor:** 14,1 W − 11 W ≈ **3 W**

Un encapsulado TO-220 sin disipador, al aire, tiene una resistencia térmica de unos **50 °C/W**.
Eso quiere decir que por cada watt que pierde, se calienta 50 °C por encima de la temperatura
del ambiente:

> 3 W × 50 °C/W ≈ **150 °C por encima del ambiente**

## Qué significa

- Ni siquiera a temperatura ambiente normal aguanta: el chip llega a su temperatura máxima y se
  apaga solo por protección térmica.
- Dentro de un auto al sol el ambiente ya puede estar en 40 – 50 °C, así que es todavía peor.
- Y esta cuenta no tiene en cuenta los picos de arranque de la Pi.

## Conclusión

El LM2596 **no sirve sin disipador** para la rama de la Pi a 2,2 A. Por eso:

- Para la Pi usamos un **XL4005** (5 A), ver `justificacion_xl4005.md`.
- El LM2596 quedó solo para el **SIM800L**, donde la corriente promedio es mucho más baja.
