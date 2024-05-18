# Practica 3

## Funcionamiento
Descargar los ficheros del repositorio y en la terminal ejecutar el comando `node server.js`. Esto arranca el servidor

Una vez arrancado, en el navegador de nuestra eleccion introducimos la direccion `http://localhost:9090/` para que nos mande a la pagina principal del chat.En dicha pagina podremos elegir el nick con el que queremos que nos vean los demas. 

![](https://github.com/JuJoarias/LTAW-Practicas/blob/main/P3/wiki/p3.png)

Una vez introducimos el nick entramos al chat como tal, donde el servidor avisa a todos los que estan de que un nuevo usuario se ha conectado. 

![](https://github.com/JuJoarias/LTAW-Practicas/blob/main/P3/wiki/p3_chat.png)

Ya una vez en el chat, cada vez que alguien habla lo reciben todos a excepcion de los comandos, los cuales generan una respuesta de parte del servidor que solo quien los pidio puede ver. 
![](https://github.com/JuJoarias/LTAW-Practicas/blob/main/P3/wiki/p3.gif)

## Mejoras
1. Mejora de front-end(css)
2. Sonido cada vez que se recibe un mensaje
3. Mensajes del servidor cada vez que alguien se conecta o desconecta
4. El chat siempre muestra quien mando cada mensaje