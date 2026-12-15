# Entorno de la Raspberry Pi

Cómo está armado el software en la Pi 4 para que corra SMIC.

## Datos básicos

- **Usuario:** `proyecto-smic`
- **Conexión por SSH:** `ssh proyecto-smic@SMIC.local`
- **Carpeta del proyecto:** `~/SMIC`
- **Sistema:** Raspberry Pi OS (Bookworm), que trae **Python 3.11**

## Entorno virtual (venv)

Usamos un entorno virtual para no mezclar las librerías del proyecto con las del sistema. Lo
importante es crearlo con la opción `--system-site-packages`:

```bash
cd ~/SMIC
python3 -m venv --system-site-packages venv
source venv/bin/activate
pip install -r requirements.txt
```

¿Por qué esa opción? Porque `picamera2` y `libcamera` (lo que maneja la cámara de la Pi) no se
instalan bien con `pip`: vienen instaladas en el sistema con `apt`. Con `--system-site-packages`
el venv puede usarlas igual. Si creás el venv sin esa opción, te tira error al importar
`picamera2`.

Si hace falta instalarlas:

```bash
sudo apt install -y python3-picamera2 python3-libcamera
```

## Librerías que usa el proyecto

Están en `requirements.txt`: OpenCV, MediaPipe, Flask, requests, bleak (Bluetooth), pyserial
(GPS y SIM800L) y cloudinary.

## Arranque automático

El servicio `smic.service` arranca `camara.monitor` solo cuando se prende la Pi y lo vuelve a
levantar si se cae. Se instala con `sudo bash scripts/pi/instalar_arranque.sh`.

Comandos útiles:

```bash
sudo systemctl start smic      # arrancarlo
sudo systemctl stop smic       # pararlo
journalctl -u smic -f          # ver lo que va imprimiendo
```

## Correr a mano para probar

```bash
cd ~/SMIC
source venv/bin/activate
python -m camara.monitor
```
