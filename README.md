# Recomendador de Libros

Un catálogo de 355 libros que armé para descubrir qué leer sin depender de ninguna cuenta ni de ningún algoritmo ajeno: clásicos, novela, ciencia ficción, fantasía, policial, historia, ciencia, filosofía, autoayuda y literatura argentina, latinoamericana y española. Cada ficha trae autor, año, género, extensión aproximada, valoración orientativa y una sinopsis corta.

**Probalo acá:** https://famatias.github.io/Recomendador-de-Libros/

## Qué hace

- Buscar por título o autor, y filtrar por género, época, extensión y valoración mínima, con varios órdenes (valoración, título, autor, año, extensión).
- Marcar libros como leídos, favoritos o «quiero leer», y ver tu lista por separado.
- «Sorprendeme» para que te tire uno al azar, y «Recomendame según mis favoritos», que cruza géneros y autores de los que marcaste para sugerirte parecidos. También podés pedir «porque me gustó este» desde cualquier ficha.
- Estadísticas del catálogo y de tu lista, con los géneros más presentes.
- Exportar tu lista en JSON e importarla en otro navegador, para no perder tus marcas.

Sin cuentas ni claves: tus marcas se guardan solo en tu navegador (`localStorage`) y, una vez cargada, la página funciona sin conexión.

## Tecnologías

La versión actual vive entera en `index.html`: HTML, CSS y JavaScript puro, con el catálogo embebido en el propio archivo. En el repo quedan también `books.js`, `script.js` y `styles.css` de la primera versión, que ya no se usan; los dejo como historia del proyecto.

## Estado

En uso. Las valoraciones son orientativas y las extensiones aproximadas, como dice la propia página: es una guía para elegir lectura, no una base bibliográfica.
