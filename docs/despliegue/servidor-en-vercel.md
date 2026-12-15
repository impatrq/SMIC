# Por qué el servidor pasó a estar en Vercel

Al principio el servidor corría en una computadora con Windows, conectada
por WiFi a la Raspberry Pi. El problema es que el panel web solo se podía
ver desde esa red, y si la computadora estaba apagada, no había servidor.

Por eso el servidor se subió a Vercel, que lo deja andando todo el tiempo
y accesible desde cualquier lugar con internet.

## Qué cambia al estar en Vercel

- **Base de datos:** se usa Postgres en vez de guardar todo en un archivo
  local, porque en Vercel los archivos no quedan guardados entre pedidos.
- **Videos:** los clips se guardan en Vercel Blob (un almacenamiento de
  archivos en la nube), no en una carpeta del servidor.
- **Configuración sensible:** las claves y datos de conexión no van
  escritas en el código, se cargan como variables de entorno desde el
  panel de Vercel.

## Qué hay que hacer para levantarlo

1. Tener el proyecto conectado a Vercel.
2. Cargar las variables de entorno (conexión a la base de datos, token de
   Blob, usuario administrador, etc.) desde el panel de Vercel.
3. Cada vez que se sube un cambio a la rama principal, Vercel lo despliega
   solo.
