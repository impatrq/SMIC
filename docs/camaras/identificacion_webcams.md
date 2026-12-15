# Cómo identificamos las dos webcams

SMIC usa **dos webcams USB**: una mira al conductor y la otra mira al camino (dashcam).

## El problema

Al principio elegíamos las cámaras por número (`/dev/video0`, `/dev/video1`). Pero Linux les pone
ese número según **el orden en que las detecta al arrancar**, y ese orden cambia entre reinicios.
Algunas veces la cámara del conductor terminaba grabando la calle y la dashcam grabando la cara.

Además, cada webcam crea **dos** dispositivos: uno que da la imagen y otro de "metadata" que se
abre sin error pero nunca da un frame. Con dos cámaras quedan cuatro dispositivos, y era fácil
abrir el equivocado.

## La solución

En vez del número, usamos el **puerto USB físico** donde está enchufada cada cámara. Linux crea
unos accesos fijos en `/dev/v4l/by-path/` que dependen solo del puerto, por ejemplo:

```
/dev/v4l/by-path/platform-fd500000.pcie-pci-0000:01:00.0-usb-0:1.3:1.0-video-index0
```

- La parte `usb-0:1.3` es el puerto.
- Los que terminan en `video-index0` son los que dan imagen; los `video-index1` son los de
  metadata y los descartamos.

Así, mientras cada cámara se enchufe siempre en el mismo puerto, siempre va a ser la misma.

## Cómo configurarlo

1. Enchufar cada cámara en el puerto que le corresponde.
2. En la Pi correr:
   ```bash
   source ~/SMIC/venv/bin/activate
   python3 ~/SMIC/camara/usb_cam.py
   ```
3. Eso lista las cámaras, saca una foto de prueba de cada una en `~/SMIC/prueba_camaras/` y te
   dice qué ruta pegar en `CAMARA_CONDUCTOR` (`camara/monitor.py`) y en `DASHCAM_CAMARA`
   (`camara/dashcam.py`).
4. Mirando las fotos se sabe cuál es la del conductor y cuál la del camino.

Si `DASHCAM_CAMARA` se deja en `None`, la dashcam usa la primera webcam que esté libre. Como el
monitor abre su cámara primero, la dashcam nunca le roba la del conductor.

El código de todo esto está en `camara/usb_cam.py`.
