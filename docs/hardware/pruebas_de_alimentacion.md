# Registro de pruebas de la alimentación

Resumen de cómo fuimos armando y probando la parte de alimentación del equipo, sacado de la
carpeta de campo (`docs/carpeta_de_campo/`).

## 25/08 — Primera prueba del LM2596 con la Raspberry

- Se reguló un LM2596 y se probó alimentando la Raspberry Pi 4.
- **Resultado:** bajó bien los 12 V de la fuente a los 5 V que pide la Raspberry y funcionó.
- **Decisión:** por la corriente que pide la Pi y el calor que disipa el LM2596, se decidió que el
  LM2596 quede para el **módulo SIM** y buscar otro regulador para la Pi (ver
  `analisis_termico_lm2596.md`).
- Se investigó cómo conectar el SIM800L a la Raspberry: entradas, tensiones y de dónde sacar la
  alimentación.

## 28/08 — Compra de componentes y carcasa

- Se compraron los reguladores **XL4005 y LM2596 en Todo Micro**.
- Los conectores y las baterías Li-ion de 3,7 V los consiguió el local Blacksoft como sponsor.
- La carcasa del SmicDrive se diseñó para alojar la Raspberry Pi 4, los reguladores, el SIM800L,
  la antena, el GPS y un buzzer de 90 dB.

## 01/09 y 02/09 — Problemas con los step-down

- Al probar los módulos LM2596 y XL4005 aparecieron problemas con la tensión de salida y hubo que
  dedicarle varias horas a solucionarlo.
- Un problema típico de estos módulos es que la salida queda casi igual a la entrada aunque se
  mueva el preset. Lo primero que hay que revisar es el preset (es multivuelta y puede necesitar
  más de 20 vueltas) y el diodo Schottky del módulo.

## 02/09 y 03/09 — SIM800L con la Raspberry

- Se probó el SIM800L con su chip mandando datos, y después la Raspberry y el SIM800L
  funcionando al mismo tiempo.

## Octubre — Undervoltage y reinicios del SIM800L

- Con un solo step-down para todo, la Pi mostró **undervoltage** y el SIM800L se **reiniciaba**.
- **Solución:** darle al SIM800L su **propio step-down de 4,0 – 4,2 V** con capacitores de
  1000 – 4700 µF cerca del módulo, separado de la rama de 5,1 V de la Pi.

## Pendiente

- Medir el consumo real de todo el sistema funcionando a la vez y compararlo con `consumo.md`.
