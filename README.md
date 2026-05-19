# html
lenguaje de marcado de texto, es la parte que no permite estruturar nuestra pagina web, es como el esqueleto de nuestra aplicacion.
su principal objectivo es dale formato semantico a nuestra informacion a travez deñ uso del "elemento"
que esta a su vez esta conformado por "etiquetas" de apertura y cierre y "contenido"
>  [!TIP] en algunos caso encontraremos los elementos uerfanos estos solo estan conformado por una sola "etiqueta"

## ESTRUTURA DE UN ELEMENTO EN HTML
![alt text](image.png)
## ESTRUTURA FUNDAMENTAL DEL DOCUMENTO HTML
- "<!DOCTYPE html>" - declarqamos el tipo de documento , este elemento buerfano indica al navegador que el documento con el se esta trabajando que debera renderizar es "html" ,**siempre debe estar en la rpimera fila**
- "<html></html>"- elemento raiz envuelve todo el contenido de la pagina HTML , este elemento tiene dos hijos principales 
   -"<head></head>- elemento de configuracion contiene informacion importante sobre el documento como (titulo,enlace css,informacionpara mototes de busqueta, descripion entre otros.)
        -"<title></title>- elemento de titulo de pagina es el hijo de "hear" y define el titulo que aparecera en la pestaña del navegador 

    -"<body></body>"- sirve como el contenedor principal de todo el contenido visible de un documento HTM

##estrutura de contenido semanticos(secciones principales)

<header> — Encabezado de la página o sección. Contiene el logo, título del sitio y elementos de identidad visual.
<nav> — Bloque de navegación. Agrupa los enlaces principales del sitio. Solo se usa para navegación significativa, no para cualquier lista de links.
<main> — Contenido principal y único de la página. Solo debe existir uno por documento. Dentro de él conviven:

<article> → contenido autónomo y reutilizable (un post, una noticia, una tarjeta de producto).
<section> → agrupación temática dentro de un artículo, con su propio encabezado (<h2>, <h3>…).
<figure> + <figcaption> → medios visuales con su descripción asociada.

<aside> — Contenido complementario, relacionado pero no esencial al flujo principal. Típicamente una barra lateral con widgets, enlaces relacionados o publicidad.
<footer> — Pie de página. Contiene derechos de autor, contacto, políticas y mapa del sitio.
Esta estructura mejora el SEO, la accesibilidad (lectores de pantalla pueden saltar entre secciones) y la mantenibilidad del código.

###