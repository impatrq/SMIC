# Por qué usamos el XL4005 para la rama de 5,1 V

La Raspberry Pi 4 es lo que más consume de todo SMIC. Pide **5,1 V y hasta 3 A** cuando está
procesando las dos cámaras al mismo tiempo, así que el regulador que la alimenta tiene que
aguantar bien esa corriente sin calentarse ni bajar la tensión.

## Qué nos pasó con el LM2596

Al principio probamos con un módulo LM2596 porque es el más común y barato. El problema es que,
aunque dice 3 A, en la práctica sin disipador empieza a calentar mucho a partir de los 2 A. Con la
Pi trabajando, la tensión caía un poco y la Pi mostraba el aviso de **undervoltage**
(`vcgencmd get_throttled`).

## Por qué el XL4005 es mejor para esto

| | LM2596 | XL4005 |
|---|---|---|
| Corriente máxima | 3 A | 5 A |
| Frecuencia de trabajo | 150 kHz | 300 kHz |
| Eficiencia | menor | más alta (calienta menos) |

- Tiene **más margen de corriente**: la Pi usa unos 3 A como máximo y el XL4005 llega a 5 A, así que
  trabaja más tranquilo.
- Al ser más eficiente, **pierde menos energía en calor**, que dentro de un auto es importante
  porque ya hace calor de por sí.
- Se consigue en módulo armado igual que el LM2596 y no cuesta mucho más.

## Cómo quedó

- **XL4005** → 5,1 V para la Raspberry Pi 4.
- **LM2596** → 4,0 V para el SIM800L (ahí la corriente promedio es baja y alcanza).

Antes de conectar la Pi siempre ajustamos la salida con el preset del módulo y lo medimos con el
tester, porque viene de fábrica en cualquier valor.
