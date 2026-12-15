# Especificaciones técnicas del equipo

Resumen de las características del equipo SMIC tal como está armado hoy. Es la misma tabla que
aparece en el manual de usuario (sección 10), pero acá queda en el repo para tenerla a mano.

| Característica | Valor |
|---|---|
| Alimentación | 12 V CC del vehículo |
| Regulación | 5,1 V para la Raspberry Pi; 4 V en un riel separado para el módulo celular |
| Unidad de procesamiento | Raspberry Pi 4 |
| Software | Python 3.11, OpenCV, MediaPipe FaceMesh, Flask |
| Video de eventos | Cámara del conductor 640×480; dashcam 320×240 a 10 fps; clips de 10 s antes y 10 s después del evento |
| Velocidad de análisis | Aproximadamente 17–18 cuadros por segundo |
| Comunicación interna | Bluetooth Low Energy entre el volante y la Raspberry Pi |
| Comunicación externa | GSM/GPRS (SIM800L) para alertas; WiFi para subir clips |
| Ubicación | GPS GY-NEO6MV2 (NEO-6M) por la UART3 de la Raspberry |
| Alertas en cabina | Buzzer, amplificador PAM8403 y parlante |
| Módulo del volante | ESP32 con sensor capacitivo, batería LiPo 3,7 V 1000 mAh, modo deep sleep |
| Costo estimado | Menos de 400 USD por equipo |

## Qué detecta

| Situación | Cómo se detecta | Tiempo para confirmar |
|---|---|---|
| Somnolencia | Ojos cerrados (EAR menor a 0,25) | 2 segundos |
| Distracción | Cabeza girada o hacia abajo, según la posición de la nariz | 2 segundos |
| Sin manos en el volante | El sensor capacitivo no detecta contacto | Continuo (unas 5 lecturas por segundo) |

Después de cada alerta hay una pausa de 5 segundos antes de que pueda saltar otra.

## Más información

- Conexiones de cada módulo: `conexionado_pi.md`
- Consumo estimado: `consumo.md`
- Manual completo: `docs/manual/SMIC_Manual_de_usuario.pdf`
