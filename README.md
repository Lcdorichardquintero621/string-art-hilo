<p align="center"><img src="docs/logo.png" alt="String Art 1.1" width="640"></p>

# String Art · versión 1.1

App web instalable (PWA) que convierte una foto en un recorrido de hilo entre clavos (*string art*) y genera la plantilla de clavos para imprimir. Todo se procesa en tu dispositivo: las fotos no se suben a ningún servidor.

## Funciones

- Formas: círculo, cuadrado y rectángulo 3:4.
- Ajuste de la foto: arrastrar para centrar y zoom.
- Parámetros: clavos, líneas de hilo, intensidad, contraste y detalle, grosor del hilo y pasadas de optimización.
- Resultado: vista previa, lista de pasos (número de clavo en orden) y medidas reales:
  distancia entre clavos, tamaño del tablero y metros de hilo aproximados.
- **Plantilla PDF** a tamaño real en hojas A4, con los clavos numerados, según la forma, medida y cantidad de clavos que elijas.
- Funciona sin conexión una vez instalada.

## Cómo funciona

1. La foto se recorta a la forma elegida y se convierte en un mapa de oscuridad con más contraste.
2. Un algoritmo voraz elige, desde cada clavo, la línea que pasa por las zonas más oscuras que quedan.
3. Una fase de optimización prueba reemplazar clavos del recorrido para reducir el error frente a la foto.
4. El recorrido se dibuja con el grosor de hilo indicado y se calculan las medidas.

## Usar en local

Es HTML estático. Con un servidor local (necesario para el service worker):

```bash
cd app
python3 -m http.server 8000
```

Abre http://localhost:8000

## Publicar en GitHub Pages

1. Crea un repositorio en GitHub (por ejemplo `string-art-hilo`) y sube este contenido:

   ```bash
   git init
   git add .
   git commit -m "Primera versión"
   git branch -M main
   git remote add origin https://github.com/TU_USUARIO/string-art-hilo.git
   git push -u origin main
   ```

2. En GitHub: **Settings → Pages → Build and deployment → Source: GitHub Actions**.
3. El workflow `.github/workflows/pages.yml` publica la carpeta `app/` en cada push a `main`.
4. La app queda en `https://TU_USUARIO.github.io/string-art-hilo/`.

## Instalar en el móvil

- **Android (Chrome):** menú ⋮ → *Instalar app*.
- **iPhone (Safari):** compartir → *Agregar a pantalla de inicio*.

## Estructura

```
app/
  index.html            la aplicación
  manifest.webmanifest  datos de instalación
  sw.js                 service worker (funciona offline)
  jspdf.umd.min.js      librería PDF (MIT)
  emblem.png, icon-192.png, icon-512.png
.github/workflows/pages.yml
docs/logo.png           logo del proyecto
```

Si cambias archivos de `app/`, sube el número de versión de la caché (`hilo-v2`) en `app/sw.js` para que los dispositivos se actualicen.

## Ideas pendientes

- Modo guía paso a paso para armar el cuadro.
- Hilo de colores.
- Exportación para máquinas con Arduino (CSV o G-code).

## Licencia

MIT. Ver `LICENSE` y `THIRD_PARTY.md`.
