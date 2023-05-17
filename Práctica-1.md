![](https://github.com/rchozas/LTAW-Practicas/blob/main/P1/wiki/foto_portada.JPG)
# TIENDA BÁSICA
* ## [Documentación Técnica](#DOCUMENTACION)
    * [Servidor Web](###SERVIDOR)
    * [Navegador](###NAVEGADOR)
## **Documentación Técnica**
### Servidor Web
El Servidor Web utiliza nodejs. Este se encuentra bajo el nombre tienda.js.
- El Servidor escucha en el puerto 9000.
- Utiliza los módulos http y fs.
- El servidor gestiona archivos html, css e imágenes.

### Navegador
La tienda estará hecha con páginas estáticas, en HTML y css. 
- Tiene una página principal llamada **_tienda.html_** con su propio archivo de estilo en css denominado _**tienda.css**_.
- La tienda está formada por 3 productos diferentes: 
    - Producto 1 con su propio fichero html _producto1.html_ y css de estilo _productos.css_ 
    - Producto 2 con su propio fichero html _producto2.html_ y css de estilo _productos.css_
    - Producto 3 con su propio fichero html _producto3.html_ y css de estilo _productos.css_

  (Desde la página de cada producto hay un acceso (botón) a la página principal tienda.html)
  
### Mejoras
Mejoras de **front-end**.
![](https://github.com/rchozas/LTAW-Practicas/blob/main/P1/wiki/front-end_tienda.JPG)
![](https://github.com/rchozas/LTAW-Practicas/blob/main/P1/wiki/mejoras_.JPG)

# **Manual de Usuario**
Para poder visualizar la tienda debes seguir los siguientes pasos:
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
2. Descargate la carpeta [P1](https://github.com/rchozas/LTAW-Practicas.git) que encontrarás en mi repositorio.
3. Abrir el terminal y ejecutar **node tienda.js**.
4. Abrir cualquier navegador web (recomendable Mozilla Firefox o Google Chrome).
    - Escribir en el navegador:
    ~~~
    127.0.0.1:9000/tienda.html
    ~~~
    - Puedes comenzar a navegar por la web, donde dispones de tres productos a elegir:
        * Apple Watch SE LTE.
        * Apple Watch Ultra LTE.
        * Samsung Galaxy Watch 4 4G.
    - Siempre puedes volver a la página de inicio pulsando el botón de <--
# Autor
* [Raquel Chozas González](https://github.com/rchozas/LTAW-Practicas)

![](https://github.com/rchozas/LTAW-Practicas/blob/main/P1/wiki/EIF.JPG)
# Licencia
![](https://github.com/rchozas/LTAW-Practicas/blob/main/P1/wiki/attribution-share-alike-creative-commons-license.png)