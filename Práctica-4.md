![](https://github.com/rchozas/LTAW-Practicas/blob/main/P4/wiki/portada_p4.jpg)

# ~ _Electron - CHAT_ :green_heart: ~

## _**Documentación Técnica**_
El servidor tiene una interfaz gráfica donde muestra:
- _**Información:**_
    - Versión Node.
    - Versión Chrome.
    - Versión Electron.
    - Arquitectura.
    - Plataforma.
    - Directorio
- _**Usuarios conectados**_
- _**Dirección IP**_
- _**Pruebas**_
- _**Mensajes**_

### Proceso Principal
- El servidor se ejecuta como el _proceso principal_ de Electron con **main.js** (igual que en la P3).
- El _proceso principal_ lleva la cuenta de los clientes que están conectados.
    - Información que se entrega al proceso de renderizado para que la muestre por la _interfaz gráfica_.
- El proceso **main.js** envía los mensajes recibidos por los usuarios al _proceso de renderizado_ para que los muestre por la _interfaz gráfica_.
- Al pulsar el botón de _Enviar mensaje de prueba_ el proceso de renderizado se lo comunica al proceso principal.
    - Recibe los mensajes de los usuarios.

### Interfaz Gráfica
La interfaz gráfica está formada por una ventana con elementos en html, css y javascript.
- chat.html
- index.html
- chat.css
- style.css
- index.js
### Mejoras
- Front-end
- Más información del sistema: arquitectura, plataforma, directorio.

## _**Manual de Usuario**_

1. Descargate la carpeta [P4](https://github.com/rchozas/LTAW-Practicas.git) que encontrarás en mi repositorio.          
2. Es necesario instalar los siguientes paquetes de node :
    - _**npm i socket.io**_
    - _**npm i websocket**_
    - _**npm i express**_
    - _**npm i colors**_ 
    - _**npm i electron**_ 
    - _**npm i ip**_ 
    - _**npm i process**_ 
3. Ejecutar en el terminal **npm start**.
4. Sale la siguiente pantalla.

 ![](https://github.com/rchozas/LTAW-Practicas/blob/main/P4/wiki/chat.JPG)

5. Abrir el navegador, recomendable Mozilla Firefox.
    - Introducir 127.0.0.1:9000
        - Permitir acceso al CHAT --> comienza el chat







# Autor
* [Raquel Chozas González](https://github.com/rchozas/LTAW-Practicas)

![](https://github.com/rchozas/LTAW-Practicas/blob/main/P4/wiki/EIF.JPG)
# Licencia
![](https://github.com/rchozas/LTAW-Practicas/blob/main/P4/wiki/attribution-share-alike-creative-commons-license.png)