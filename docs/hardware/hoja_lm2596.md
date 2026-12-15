# Hoja de componente: LM2596 (regulador step-down)

## Qué es

Es un regulador **reductor de tensión** (step-down o "buck"). Recibe una tensión más alta y entrega
una más baja, perdiendo mucho menos en calor que un regulador lineal como el LM317 o el 7805.
Nosotros usamos el **módulo armado**, que ya trae la bobina, los capacitores y un preset para
ajustar la salida.

## Datos principales (según la hoja de datos)

| Dato | Valor |
|---|---|
| Tensión de entrada | 4,5 V a 40 V |
| Tensión de salida | ajustable, desde 1,23 V hasta casi la de entrada |
| Corriente máxima | 3 A (en la práctica conviene no pasar de 2 A sin disipador) |
| Frecuencia de conmutación | 150 kHz |
| Protecciones | limitación de corriente y apagado por temperatura |

## Dónde lo usamos en SMIC

Baja los **12 V del auto a 4,0 V** para alimentar el módulo **SIM800L** (es el U2 de la placa
SMICDRIVE, ver `PCB/SMICDRIVE/Docs`). El SIM800L trabaja entre
3,4 V y 4,4 V, así que no se le pueden dar 5 V directamente.

## Cosas a tener en cuenta

- Los capacitores que necesita el SIM800L para los picos de corriente están en
  `scripts/pi/README_pi.md`.
- Siempre ajustar el preset **antes** de conectar el SIM800L y medir con el tester.
- Si se usa con más de 2 A seguidos, ponerle disipador.
