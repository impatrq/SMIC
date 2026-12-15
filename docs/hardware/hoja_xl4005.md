# Hoja de componente: XL4005 (regulador step-down de 5 A)

## Qué es

Es un regulador **reductor de tensión** (step-down), parecido al LM2596 pero preparado para más
corriente y con mejor eficiencia. Lo usamos en **módulo armado**, que trae la bobina, los
capacitores y un preset para ajustar la tensión de salida.

## Datos principales (según la hoja de datos)

| Dato | Valor |
|---|---|
| Tensión de entrada | hasta 32 V |
| Tensión de salida | ajustable, desde 0,8 V |
| Corriente máxima | 5 A |
| Frecuencia de conmutación | 300 kHz |
| Eficiencia | hasta 96 % |
| Protecciones | limitación de corriente, temperatura y cortocircuito |

## Dónde lo usamos en SMIC

Baja los **12 V del auto a 5,1 V** para la **Raspberry Pi 4**, que es la parte del sistema que más
corriente consume (las dos cámaras y el análisis con MediaPipe).

## Cosas a tener en cuenta

- La Pi 4 necesita 5,1 V y no 5 V justos: con menos tensión aparece el aviso de undervoltage y
  baja el rendimiento.
- Ajustar el preset **antes** de conectar la Pi y verificar con el tester.
- Aunque calienta menos que el LM2596, conviene que tenga algo de ventilación dentro de la
  carcasa.
