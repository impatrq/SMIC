# Instalación en el vehículo y prueba de primer uso

Guía para montar SMIC en un auto y comprobar que todo funciona la primera vez. Hacer la
instalación **con el vehículo apagado y la llave sacada**.

## 1. Dónde va cada cosa

| Elemento | Dónde se coloca |
|---|---|
| Unidad central (Raspberry Pi) | En un lugar fijo, ventilado y protegido, por ejemplo debajo del tablero |
| Cámara del conductor | Apuntando a la cara, cerca del espejo retrovisor o sobre el tablero, sin tapar la visión |
| Dashcam | En el parabrisas, mirando hacia adelante |
| GPS | En el parabrisas, con la antena mirando hacia arriba |
| Cubrevolante | Bien ajustado sobre el volante; el cable de cobre que va por dentro es el sensor |

Cuidar que nada tape la visión del camino ni moleste a los airbags, los pedales o la palanca de
cambios.

## 2. Conexión eléctrica

- SMIC se conecta al **conector de 12 V** del auto (el del encendedor).
- Si ese conector no anda, se puede alimentar desde un **puerto USB-C** del auto.
- No conectar ni desconectar cables con el sistema prendido.
- Si el módulo del volante no tiene batería propia, se alimenta con un cable micro USB.

## 3. Prueba de primer uso

Con el auto detenido:

1. Dar contacto. SMIC se prende solo.
2. Esperar a que la Raspberry termine de arrancar (el servicio `smic` arranca automáticamente).
3. Agarrar el volante y mirar al frente: el sistema tiene que reconocer la cara.
4. **Probar somnolencia:** cerrar los ojos unos 2 segundos. Tienen que sonar **5 beeps rápidos**.
5. **Probar distracción:** girar la cabeza hacia un costado unos 2 segundos. Tienen que sonar
   **2 beeps**.
6. Entrar al panel web y ver que las alertas aparezcan con su ubicación. Los clips aparecen
   después, cuando el sistema tiene WiFi.

Si algo no responde así, ver `docs/hardware/mantenimiento_y_problemas.md`.

## 4. Uso diario

- Al dar contacto, SMIC se prende y queda monitoreando solo; no hace falta tocar nada.
- Si suenan los beeps, frenar en un lugar seguro y descansar, o volver a prestar atención.
- Al sacar el contacto, el sistema se apaga. El módulo del volante se apaga con su interruptor.
