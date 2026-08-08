

# Node Media Proxy

La idea es transmitir eficientemente formatos de video comunes a través de WebSockets.

El servidor recibirá la URL del feed RTSP mediante una solicitud HTTP POST y verificará si ya se está transmitiendo.

Si es así, responderá a la solicitud con el puerto correspondiente y persistirá un hash md5 que representa esta URL en REDIS.

Si no es así, iniciará un servidor WS en un puerto aleatorio, convertirá el flujo RTSP a MPEG1 utilizando ffmpeg y comenzará a enviar los frames a través de él.

### Stack:

* Node.JS
* Redis
* FFMPEG

### Hoja de ruta

* Gateway para proxy de puertos desde el puerto 80
* Transmisión de los formatos más comunes (RTSP, RTMP)
* Autoescalado
* API de monitoreo
* Área de administración con opciones configurables
