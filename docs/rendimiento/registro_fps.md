# Registro de FPS de la cámara del conductor

Para que SMIC detecte bien la somnolencia (por ejemplo, contar cuánto tiempo los ojos quedan
cerrados) necesita analizar muchos cuadros por segundo. Este es el registro de cómo fuimos
subiendo los FPS en la Raspberry Pi 4 y qué cambio dio cada mejora.

El FPS real lo imprime `camara/monitor.py` cada 5 segundos (`FPS real: ...`).

| Etapa | FPS | Qué cambiamos |
|---|---|---|
| Inicio | 6 – 8 | Somnolencia y distracción corrían cada una su propio FaceMesh de MediaPipe sobre el mismo cuadro |
| 1 | ~15 | Un solo FaceMesh compartido entre los dos detectores y sin el modelo del iris (`refine_landmarks=False`) |
| 2 | ~17 | Guardar los clips en un hilo aparte |
| 3 | ~18 | Capturar la cámara en un hilo aparte (`CapturaHilo`) |

## Qué hizo cada cambio

### 1. FaceMesh compartido
FaceMesh es la parte más pesada: encuentra los puntos de la cara. Antes lo corríamos dos veces por
cuadro (una para los ojos y otra para hacia dónde mira la cabeza). Ahora se corre **una sola vez**
y los dos detectores usan el mismo resultado. Además apagamos el cálculo de los puntos del iris,
que no usamos.

### 2. Clips en otro hilo
Cuando pasaba un evento, el programa se frenaba a guardar el clip (unos 200 cuadros) en la
memoria. En el log se veía clarito que el FPS caía de 16 a ~12 mientras guardaba. Ahora el clip
se pone en una cola y otro hilo lo guarda, sin frenar el análisis.

### 3. Captura en otro hilo
Antes primero se sacaba la foto y después se analizaba, una cosa atrás de la otra. Ahora un hilo
saca la foto siguiente **mientras** el otro todavía analiza la anterior (MediaPipe tarda unos
35–45 ms por cuadro). Así el tiempo por cuadro pasa a ser el de la parte más lenta, no la suma de
las dos.

## Configuración actual

- Resolución: 640 × 480
- FPS pedidos a la cámara: 20
- FPS reales estables: ~18
