# Practica 2

## Funcionamiento
Continuación de la practica anterior. Hay que descargar los ficheros del repositorio y una vez mas hay que ejecutar en la consola en la carpeta donde estan los archivos el comando `node tienda.js`. Esto arrancara el servidor. 

En el navegador de nuestra elección escribimos `http://localhost:9090/` y nos llevara a la tienda en cuestion. 

![](https://github.com/JuJoarias/LTAW-Practicas/blob/main/P2/wiki/p2.png)

Como se aprecia, la tienda ahora tiene una barra de busqueda y un sistema de login, aunque no tiene el carrito de compra. 

Si escribimos algo en la barra de busqueda, esta autocompletara con los nombres de los elementos de la tienda si es que lo que escribimos coincide. Del mismo modo, si escribimos algo que no coincide no mostrara nada. 
Al utilizar el login, primero aparecera un popup que nos pedira el nombre de usuario y una contraseña. Si el usuario y contraseña son correctos nos mostrara una pagina que nos dice que fue correcto y ni no lo es tambien aparecera una pagina que nos dira de intentarlo de nuevo. Si el usuario es correcto al volver a la pagina podremos ver el nombre de usuario en la esquina superior izquierda de la pantalla. 

![](https://github.com/JuJoarias/LTAW-Practicas/blob/main/P2/wiki/p2_login.png)
![](https://github.com/JuJoarias/LTAW-Practicas/blob/main/P2/wiki/log_in_bien.png)
![](https://github.com/JuJoarias/LTAW-Practicas/blob/main/P2/wiki/log_in_mal.png)
![](https://github.com/JuJoarias/LTAW-Practicas/blob/main/P2/wiki/p2.gif)

Tanto la informacion de los productos, sus nombres, precios, descripciones y stock al igual que los usuarios y sus contraseñas vienen dadas por el archivo **tienda.json**. 

![](https://github.com/JuJoarias/LTAW-Practicas/blob/main/P2/wiki/p2_jason.png)

## Mejoras
1. Mejoras de front-end (css)
2. Sonidos cuando le das a comprar un elemento.
3. Control de usuario con contraseña
4. Control de errores (pagina 404)