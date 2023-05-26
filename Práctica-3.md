![](https://github.com/rchozas/LTAW-Practicas/blob/main/P3/wiki/portada_p3.jpg)

# ~ _WEBSOCKETS_ :green_heart: ~

## _**Documentación Técnica**_
La aplicación Web Chat está realizada con node.js al que se conectan los diferentes clientes desde el navegador.
### Servidor Web
El Servidor Web utiliza nodejs. Este se encuentra bajo el nombre _**server.js**_.
- El Servidor escucha en el puerto 9000.
- El servidor importa las siguientes dependencias:
    * _socket.io_
    * _http_
    * _express_
    * _colors_
- El servidor se encarga de que cada mensaje enviado por uno de los usuarios sea visualizado por el resto.
- El servidor responde a comando especiales:
    * **/help**: Muestra una lista con todos los comandos que soporta.
    * **/list**: Muestra el número de usuarios conectados.
    * **/hello**: El servidor devuelve el saludo.
    * **/date**: Nos muestra la fecha.

### Navegador
Tiene una página principal llamada **chat.html** con su propio archivo de estilo denominado **chat.css** .
  
### Cliente
El cliente utiliza nodejs se encuentra bajo el nombre **cliente.js**
### Mejoras
- Front-end

## _**Manual de Usuario**_
Para poder visualizar la aplicación Web de Chat debes seguir los siguientes pasos:
1. **Instalar** nodejs en tu Sistema Operativo.
    - Puedes descargarlo desde la propia web de [node](https://nodejs.org/).
    - Desde Ubuntu 22.04 lo puedes instalar con los siguientes comandos:
        - instalar _curl_:
            ~~~
            sudo apt install curl
            ~~~
        - instalar _nodejs_:
            ~~~
            curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
            sudo apt-get install -y nodejs
            ~~~
    Una vez instalado comprobar que funciona correctamente.      
2. Es necesario instalar los siguientes paquetes de node (para el correcto funcionamiento):
    - _**npm i socket.io**_
    - _**npm i websocket**_
    - _**npm i express**_
    - _**npm i colors**_ 
  
3. Descargate la carpeta [P3](https://github.com/rchozas/LTAW-Practicas.git) que encontrarás en mi repositorio.
4. Abrir el terminal y ejecutar **node server.js**.
5. Abrir cualquier navegador web (recomendable Mozilla Firefox o Google Chrome).
    - Escribir en el navegador:
    ~~~
    127.0.0.1:9000
    ~~~
    - Acceso al Chat/ Permitir acceso
        - _COMIENZA A CHATEAR_ :sunglasses:

# Autor
* [Raquel Chozas González](https://github.com/rchozas/LTAW-Practicas)

![](https://github.com/rchozas/LTAW-Practicas/blob/main/P3/wiki/EIF.JPG)

# Licencia
![](https://github.com/rchozas/LTAW-Practicas/blob/main/P3/wiki/attribution-share-alike-creative-commons-license.png)