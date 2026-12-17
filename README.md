# Faro en una tormenta nocturna: Fable Next vs Fable 5.2

Un mismo prompt, dos modelos, una escena 3D interactiva de Three.js en un único HTML, sin assets externos (texturas, geometría y sonido generados por código).

| | Modelo | Carpeta | En el vídeo |
|---|---|---|---|
| Versión 1 | **Fable Next** (modelo en pruebas) | [`fable-next/index.html`](fable-next/index.html) | izquierda |
| Versión 2 | **Fable 5.2** | [`fable-5.2/index.html`](fable-5.2/index.html) | derecha |

- Prompt exacto: [`PROMPT.md`](PROMPT.md)
- Vídeo comparativo (65 s, 2560×1440, 60 FPS, con sonido): en la [Release](../../releases/latest). Copia ligera de 1080p en [`media/comparativa-1080p.mp4`](media/comparativa-1080p.mp4).

## Cómo probarlas

Online (GitHub Pages):
- Fable Next: https://roberaf.github.io/lighthouse-storm-fable-next-vs-fable-5-2/fable-next/
- Fable 5.2: https://roberaf.github.io/lighthouse-storm-fable-next-vs-fable-5-2/fable-5.2/

O en local: abre cada `index.html` en el navegador (necesita internet solo para cargar Three.js desde un CDN). El audio empieza tras el primer clic. Los archivos se subieron sin modificar.

## Cómo está hecho el vídeo

- Grabado fotograma a fotograma a 60 FPS con un reloj virtual, así que **compara aspecto y sonido, no rendimiento**: en el vídeo las dos se ven igual de fluidas.
- Mismas condiciones en ambas: tomas de cámara equivalentes (adaptadas al tamaño de cada isla), misma intensidad de tormenta, misma velocidad del faro y rayos en los mismos instantes.
- Algunos planos (p. ej. el barco) están más cerca de lo que permiten los controles normales de cada demo.
- Los rayos están dirigidos con semillas fijas. La primera selección saturaba la Versión 2 a blanco más de lo habitual en ella, y se cambió por otra más representativa.
- El sonido alterna entre versiones (un icono indica cuál suena), igualado a −17 LUFS. Se midió, pero no se escuchó a oído.
- Contiene destellos de rayos.

## Coste de generar cada versión

| | Fable Next | Fable 5.2 |
|---|---|---|
| Tiempo | 22 min 47 s | 35–36 min |
| Tokens de salida | 119.647 | 201.592 |
| Precio de los tokens de salida (API, 40 USD/M) | 4,79 USD | 8,06 USD |
