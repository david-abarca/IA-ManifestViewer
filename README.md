# Visualizador de Manifest DASH

Esta aplicación HTML permite visualizar las capas (representations) de los diferentes tipos de media (audio y video) en un manifest como DASH (MPD).

## Uso

1. Abre el archivo `manifest_viewer.html` en un navegador web.
2. Selecciona el método de carga:
   - Marca "Cargar desde URL" e introduce la URL del manifest en el campo de texto (viene precargada con un ejemplo).
   - Marca "Cargar desde archivo local" y selecciona un archivo manifest (.mpd o .xml) usando el campo de archivo.
3. Haz clic en "Cargar" para cargar y mostrar la información.

## Funcionalidades

- Selección explícita del método de carga (URL o archivo local) mediante botones de radio.
- Muestra cada AdaptationSet con su tipo de contenido (video/audio).
- Lista las Representations con detalles como ID, bandwidth, resolución, frame rate y codecs.

## Solución de Problemas

- Si hay un error de CORS al cargar desde una URL, asegúrate de que el servidor del manifest permita solicitudes desde localhost.
- Los manifests locales se pueden cargar directamente seleccionando el archivo, sin necesidad de un servidor web.
