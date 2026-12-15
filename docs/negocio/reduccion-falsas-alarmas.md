# Cómo pensamos reducir las falsas alarmas

En las pruebas del prototipo notamos que el sistema a veces marca una
alerta que en realidad no era un riesgo real. Esto pasa principalmente
porque las caras de las personas son muy distintas entre sí (forma de los
ojos, anteojos, etc.), y un mismo umbral no le sirve igual a todos.

## Calibración por conductor

La idea es que, al arrancar un viaje, el sistema tome entre 30 y 60 segundos
para "aprender" cómo son los ojos abiertos de ese conductor en particular,
en vez de usar siempre el mismo valor fijo para todos.

## Combinar varias señales antes de alarmar fuerte

En vez de disparar la alerta más grave apenas se detecta un solo indicio
(por ejemplo, ojos cerrados un instante), la idea es cruzar esa señal con
otras: si además la cabeza se mueve de forma rara o las manos no están en
el volante, recién ahí se sube el nivel de alerta. Esto se conoce como
fusión de señales.

## Alertas escalonadas

En vez de ir directo a la alerta más fuerte, el sistema avisa primero con
algo suave, y solo si la situación persiste o empeora pasa a una alerta más
urgente. Así se reduce la chance de asustar al conductor por una falsa
alarma puntual.
