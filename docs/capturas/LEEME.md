# Capturas del README

Salen de la app corriendo, con contenido de demostración libre en lugar de una colección propia, para no mostrar material con derechos de autor. Va en la carpeta de `MEDIA_PATH` (por omisión `media/`, que no va a git):

- `media/Peliculas`: *Big Buck Bunny*, *Sintel* y *Tears of Steel*, las películas abiertas de la Blender Foundation (CC BY 3.0). Sus metadatos llegan de OMDb, como los de cualquier película.
- `media/Musica`: el álbum *Ghosts I–IV* de Nine Inch Nails (CC BY-NC-SA 3.0).

`ficha.webp`, `reproductor.webp`, `escaneo.webp` y `usuario.webp` son las capturas del [artículo de mi sitio](https://rafaelleontorres.github.io/mi-sitio2/blog/como-funciona-mediateca/).

## El recorrido (`demo.gif`)

Lo graba el repositorio de [mi sitio](https://github.com/RafaelLeonTorres/mi-sitio2), porque de la misma grabación salen el video del artículo y este GIF (720 px de ancho y 8 cuadros por segundo: los cuadros de las películas pesan mucho en un GIF). Maneja Edge o Chrome sin interfaz por el protocolo DevTools, y el video y el GIF los arma ffmpeg.

Para no tocar tu instalación, graba en una copia aparte, con su propia base y sus propios puertos. Usa las imágenes de Docker que ya construiste y solo la carpeta de `MEDIA_PATH`: no carga `docker-compose.override.yml`, así que tus discos no se montan. Desde esta carpeta:

```bash
WEB_PORT=18080 API_PORT=15080 DB_PORT=15434 docker compose -p mediateca-demo -f docker-compose.yml -f <carpeta del sitio>/scripts/videos/mediateca-demo.yml up -d --wait
```

Y desde la carpeta del sitio, con una cuenta de prueba que el primer script crea si la copia es nueva (los scripts no guardan las variables en ningún lado):

```bash
export MEDIATECA_URL=http://localhost:18080 MEDIATECA_USUARIO=demo MEDIATECA_CLAVE='<una contraseña de prueba>'
node scripts/videos/preparar-mediateca.mjs                # una biblioteca por carpeta de media/, escaneo y metadatos
node scripts/videos/grabar-demos.mjs mediateca /tmp/gif   # deja /tmp/gif/mediateca.gif, que aquí se llama demo.gif
```

Al terminar, `docker compose -p mediateca-demo down -v` (desde esta carpeta) borra la copia y su base.
