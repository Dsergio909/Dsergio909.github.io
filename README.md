# Portafolio · Sergio García

**[dsergio909.github.io](https://dsergio909.github.io/)** · Análisis de datos, automatización de procesos, operaciones con IA y contenido con IA. Bogotá, Colombia.

Sitio estático en español e inglés. Primero van cinco proyectos con su tarjeta completa: [Comercio exterior de Colombia](https://github.com/Dsergio909/comercio-exterior-colombia), Solicitudes de envío, [Supplier Radar](https://github.com/Dsergio909/supplier-radar), [Olist](https://github.com/Dsergio909/olist-logistica-sql) y [Embudo de admisión con CRM](https://github.com/Dsergio909/embudo-admision-crm). Cada una trae el problema, qué hice, los resultados con fuente y lo que aún falta.

Los demás van en una lista, uno por línea: qué resuelve, con qué herramientas y su enlace. Al abrir la línea sale la tarjeta completa. Ahí están Supplier Scout, Mesa de Cotejo, FoxyMaker3D, [vuelos en Colombia](https://github.com/Dsergio909/vuelos-colombia), [cuadre de GA4 en BigQuery](https://github.com/Dsergio909/ga4-cuadre-embudo-bigquery), [conciliación de recaudos con Power Automate](https://github.com/Dsergio909/pad-conciliacion-recaudos), dos proyectos independientes más para usuarios reales (contados con datos inventados), el flujo de videos de producto con IA y el [Ojo del mundo](https://github.com/Dsergio909/ojo-del-mundo).

## Lo que lo hace distinto

- **Una vista por rol.** Quien revisa elige el rol que está cubriendo (análisis de datos, automatización de procesos, operaciones con IA o contenido con IA) y la página pone primero lo que le sirve. Cada vista tiene su enlace, así que se puede mandar uno distinto en cada postulación:
  - `https://dsergio909.github.io/?rol=datos`
  - `https://dsergio909.github.io/?rol=automatizacion`
  - `https://dsergio909.github.io/?rol=ia`
  - `https://dsergio909.github.io/?rol=contenido`
  - Agrega `&lang=en` para abrirla en inglés, por ejemplo `?rol=ia&lang=en`.
- **Demo en vivo con código real.** La sección «Pruébalo» corre el clasificador de [Supplier Radar](https://github.com/Dsergio909/supplier-radar) (el mismo archivo que corre en Google Apps Script). Incluye el caso de fraude por cambio de cuenta bancaria: aunque Gmail verifique al remitente, el sistema lo manda a revisión.
- **Cada cifra tiene fuente** y cada caso dice qué falta. Nada inventado.

## Técnica

- HTML, CSS y JavaScript sin dependencias ni paso de compilación.
- Diseño sobrio: fondo blanco neutro, un solo acento verde oscuro (#1d4a35), titulares en Inter Tight y texto en IBM Plex Sans; modo oscuro automático.
- Reels reales de FoxyMaker3D en bucle y sin sonido (se reproducen solo cuando están en pantalla), con enlace al video completo en TikTok.
- Fuentes servidas desde el propio sitio (SIL Open Font License, ver `fonts/`): cero peticiones a terceros, sin cookies ni rastreadores.
- Política de seguridad de contenido estricta (`<meta>`), todo lo dinámico se pinta con `textContent`.
- Accesible: navegación con teclado, foco visible, textos alternativos y respeta «reducir movimiento».
- Al imprimir la página sale una versión limpia en blanco, útil como resumen en papel.

## Estructura

```
index.html          toda la página; cada texto está dos veces: <span class="es"> y <span class="en">
css/style.css       estilos (paleta, fuentes y modo oscuro)
js/main.js          idioma, vista por rol, copiar enlace y la demo
js/classifier.js    clasificador de Supplier Radar (copiado tal cual, licencia MIT)
js/messages.js      explicaciones del clasificador en español e inglés (Supplier Radar, MIT)
img/                capturas de las demos, favicon e imagen para compartir (og.png)
cv/                 hoja de vida en PDF, en español e inglés, sin teléfono ni dirección
media/reels/        3 reels en bucle (mp4), sus portadas (jpg) y reels.json con enlaces y cifras de TikTok
```

## Cómo editarlo

- **Cambiar un texto:** búscalo en `index.html` y cambia las dos versiones (`es` y `en`).
- **Agregar un proyecto:** copia una línea `<div class="fila" data-de="...">` con su tarjeta `<article id="...">` adentro. Las que van completas y primero, por rol, están en `PRIMERO`, en `js/main.js`.
- **Agregar o cambiar un reel:** pon el bucle (`-loop.mp4`, sin sonido) y su portada (`.jpg`) en `media/reels/` y copia una tarjeta `<article class="reel-card">` de la sección Contenido en `index.html`. La música queda solo en TikTok, porque su licencia no cubre la página.
- **Verlo en el PC antes de publicar:** desde la carpeta del sitio, `python -m http.server 8090` y abre `http://localhost:8090`.

## Créditos

- Fuentes: IBM Plex Sans, IBM Plex Mono e Inter Tight (SIL Open Font License 1.1, ver `fonts/OFL-IBM-Plex.txt` y `fonts/OFL-Inter-Tight.txt`).
- Clasificador: [Supplier Radar](https://github.com/Dsergio909/supplier-radar), licencia MIT (copia al día del 22-dic-2026).
- Hecho con Claude Code.
