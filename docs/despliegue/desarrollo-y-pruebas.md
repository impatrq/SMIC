# Cómo se prueban los cambios antes de que queden en la Raspberry

Como la Raspberry Pi no tiene pantalla ni es cómoda para programar
directamente, el flujo de trabajo es:

1. Programar y probar los cambios en la computadora (Windows).
2. Copiar los archivos modificados a la Raspberry Pi con `scp`.
3. Conectarse a la Raspberry por SSH y activar el entorno virtual
   (`source ~/SMIC/venv/bin/activate`).
4. Correr el programa ahí y revisar que funcione bien en la terminal por
   SSH.

## Scripts de arreglo (fix scripts)

Cuando hay que hacer un cambio puntual en un archivo que ya está andando
en la Raspberry, en vez de editarlo a mano ahí mismo, se arma un script
en Python que hace el cambio automáticamente, se sube con `scp` y se
corre por SSH.

Esto tiene dos ventajas:

- Si algo sale mal, queda guardada una copia del archivo original con
  terminación `.bak`, y se puede volver atrás.
- El cambio queda documentado en un script, en vez de perderse en una
  edición manual que nadie anotó.
