![](https://github.com/rchozas/LTAW-Practicas/blob/main/P3/wiki/portada_p3.jpg)

# ~ _WEBSOCKETS_ :green_heart: ~

## _**Documentación Técnica**_
La aplicación Web Chat está realizada con node.js al que se conectan los diferentes clientes desde el navegador.
### Servidor Web
El Servidor Web utiliza nodejs. Este se encuentra bajo el nombre _**server.js**_.
- El Servidor escucha en el puerto 9001.
- El servidor importa las siguientes dependencias:
    * _socket.io_
    * _http_
    * _express_
    * _colors_
- El servidor se encarga de que cada mensaje enviado por uno de los usuarios sea visualizado por el resto.
- El servidor responde a comando especiales:
    * **/help**: Muestra una lista con todos los comandos que soporta.
    * **/ list**: Muestra el número de usuarios conectados.
    * **/ hello**: El servidor devuelve el saludo.
    * **/date**: Nos muestra la fecha.

### Navegador
Tiene una página principal llamada **chat.html** con su propio archivo de estilo denominado **chat.css** .
  
### Cliente
El cliente utiliza nodejs se encuentra bajo el nombre **cliente.js**
### Mejoras
- Front-end

## _**Manual de Usuario**_

# Autor
* [Raquel Chozas González](https://github.com/rchozas/LTAW-Practicas)

![](https://github.com/rchozas/LTAW-Practicas/blob/main/P3/wiki/EIF.JPG)

# Licencia
![](https://github.com/rchozas/LTAW-Practicas/blob/main/P3/wiki/attribution-share-alike-creative-commons-license.png)