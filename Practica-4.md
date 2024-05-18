# Practica 4
# Funcionamiento
Se descarga todos los ficheros del repositorio y en la terminal estando en la carpeta ejecutamos el comando `npm start`. Esto inicia el servidor y abre la pagina del servidor en una ventana directamente. En dicho servidor se podra ver la informacion de la version de node, la version de chrome, la version de electron, cuantos usuarios estan conectados y la direccion IP del eqipo para que cualquiera pueda conectarse. Del mismo modo hay un recuadro donde se muestran todos los mensajes del chat y un boton que manda un mensaje a todos los usuarios conectados.

![](https://github.com/JuJoarias/LTAW-Practicas/blob/main/P4/wiki/p4_server.png)

Con el servidor arrancado, podemos entrar al navegador e introducir `http://localhost:9090/` para que nos mande al chat. La parte del chat funciona exactamente igual que en la [practica 3](https://github.com/JuJoarias/LTAW-Practicas/wiki/Practica-3). Pero en el servidor se vera reflejado todo lo que escriban los usuarios, incluidos los comandos. 
![](https://github.com/JuJoarias/LTAW-Practicas/blob/main/P4/wiki/p4.gif)

## Mejoras
1. Mejora de front-end(css)
2. Sonido cada vez que se recibe un mensaje
3. Mensajes del servidor cada vez que alguien se conecta o desconecta
4. El chat siempre muestra quien mando cada mensaje
