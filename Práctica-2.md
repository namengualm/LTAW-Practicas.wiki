# Índice
* [Manuel de Usuario](https://github.com/namengualm/LTAW-Practicas/wiki/Pr%C3%A1ctica-2#manual-de-usuario-p2)
* [Documentación Técnica](https://github.com/namengualm/LTAW-Practicas/wiki/Pr%C3%A1ctica-2#documentaci%C3%B3n-t%C3%A9cnica-p2)
* [Enlace Repositorio P2](https://github.com/namengualm/LTAW-Practicas/tree/main/P2)



## MANUAL DE USUARIO P2
En la práctica 2 de la asignatura de Laboratorio de Tecnologías Audiovisuales en la Web, se hará la continuación de la tienda virtual de viajes. Con elservidor de la página web, sus estilos...

La tienda consiste en la posible compra de un pack de viaje a la isla deseada dentro del archipiélago Balear.
Dividido entre las Islas Pitiusas (Ibiza y Formentera), Mallorca o Menorca.
La tienda virtual incluirá un total de 5 packs de viajes disponibles. 

Para poder acceder a la tienda, debes tener instalado NodeJs y todos los archivos de la carpeta P1.
En el terminar poner en escucha el Servidor: node tienda.js, a continuación en el navegador poner: http://localhost:9000/

Puedes observar un apartado de Inicio, Servicios y Contactar; y por otro lado, seleccionando la isla deseada, se accederá a la página donde se encuentran los paquetes disponibles por cada isla y su posible compra. 
Por el momento, aparecerá un error al tocar el botón de compra en alguno de los packs.

En la página principal se ha añadido una caja de busqueda y dos botones más. 
 * Nuevo Usuario
 * Inicio Sesión

Cada uno de los botones te dirije a una nueva pagina web, donde en una puedes registrarte y en otra iniciar sesión. 

## DOCUMENTACIÓN TÉCNICA P2
Para el acceso a la tienda virtual de Viajes Baleares, hay que poner en escucha el Servidor Web a través de NodeJs. Dicho servidor está implantado en el archivo "tienda.js" 

En él, declaramos los modulos HTTP, URL y FS, el puerto 9000. 
Por otro lado la página de error, que aparece al pulsar el botón del carrito de compra.

Los demás archivos son los Html de las páginas webs: 
 * tienda.html
 * error.html
 * servicio.html
 * contactar.html
 * pitiusas.html
 * mallorca.html
 * menorca.html
 * inicio-sesion.html
 * usuario.html

Otros archivos son los de estilo de cada una de las páginas:
 * tienda.css (Inicio)
 * style.css (Servicios y Contactar)
 * selec.css (Pitiusas, Mallorca, Menorca)

#### [ENLACE AL REPOSITORIO DE LA PRÁCTICA 2](https://github.com/namengualm/LTAW-Practicas/tree/main/P2)

## Licencias
![](https://github.com/namengualm/LTAW-Practicas/raw/main/P0/WIKI%20-%20P0/attribution-share-alike-creative-commons-license.png)