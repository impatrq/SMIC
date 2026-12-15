# Niveles de evento y cómo avisa el dispositivo

SMIC clasifica lo que detecta en cuatro niveles, de menos a más grave:

1. **SOMNOLENCIA** — El conductor cerró los ojos más tiempo del normal.
2. **SOMNOLENCIA_CRITICA** — Los ojos quedaron cerrados de forma sostenida,
   lo que puede ser el inicio de un microsueño.
3. **DISTRACCION** — El conductor no está mirando al frente, está mirando
   para otro lado.
4. **DISTRACCION_ALTO_RIESGO** — El conductor está distraído y además no
   tiene las manos en el volante (esto se sabe por el cubrevolante con
   BLE).

## Cómo avisa

Cuando se detecta cualquiera de estos eventos, el buzzer suena con un
patrón distinto según qué tan grave es el evento, para que el conductor
se dé cuenta rápido de qué tan urgente es reaccionar.

Además, en los niveles más graves (SOMNOLENCIA_CRITICA y
DISTRACCION_ALTO_RIESGO) se manda una alerta con la ubicación por el
módulo SIM800L, por si el conductor no llega a reaccionar.

## Por qué se hizo así

Un solo nivel de alerta no alcanza: no es lo mismo un parpadeo largo que
tener los ojos cerrados varios segundos. Separarlo en niveles permite que
el sistema sea más estricto cuando el riesgo es mayor, sin generar
demasiadas falsas alarmas en los casos más leves.
