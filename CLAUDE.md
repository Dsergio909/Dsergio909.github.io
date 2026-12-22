# CLAUDE.md

Portafolio de Sergio García: una página estática en español e inglés, publicada en GitHub Pages.

## Cómo se corre
`python -m http.server 8090` desde esta carpeta y abrir `http://localhost:8090`. No hay dependencias ni compilación.

## Cómo se prueba
- La página en español y en inglés, a 1280 y a 375 px de ancho: sin errores en consola y sin desborde.
- Los enlaces `?rol=datos`, `?rol=automatizacion`, `?rol=ia` y `?rol=contenido`: cada uno pone primero lo suyo.
- Los 5 casos de la demo del correo, con y sin «Gmail verificó».
- La lista «Más proyectos»: cada línea abre su tarjeta, y los enlaces con `#` abren la que toca.
- Que ningún enlace esté roto.

## Reglas
- Cada texto va dos veces: `<span class="es">` y `<span class="en">`. En los atributos, el inglés va en `data-en-*`.
- Cada cifra sale del repositorio del proyecto.
- Diseño: fondo blanco, un solo acento verde `#1d4a35`, titulares en Inter Tight y texto en IBM Plex Sans.

## Qué no tocar
- `js/classifier.js` y `js/messages.js` son copias de Supplier Radar (`src/core/`): se cambian allá y se vuelven a copiar.
- La política de seguridad del `<meta>`: sin scripts ni estilos dentro del HTML, y lo dinámico se pinta con `textContent`.
- Nunca van teléfonos, claves, direcciones ni datos reales de otras personas.
