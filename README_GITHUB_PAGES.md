# Fipher · GitHub Pages

Sitio estático en español para publicar los desafíos de Fipher en el repositorio `kaiser.py`.

## Estructura

| Archivo o carpeta | Función |
| --- | --- |
| `index.html` | Portada y catálogo. |
| `reto-001.html` | Instrucciones, descarga, pistas y formulario del reto 001. |
| `styles.css` | Diseño adaptable y componentes del sitio. |
| `marca.css` | Apariencia de Fipher. Se carga después de los estilos base en las dos páginas. |
| `assets/marca/` | Logotipo, símbolo y favicons Fipher. Incluye la guía ilustrada del cifrado de César. |
| `script.js` | Menú móvil y pistas. |
| `reto.js` | Envía la respuesta al validador de Cloudflare Workers y muestra el resultado. |
| `assets/reto-001/senal_base64.txt` | Archivo descargable del reto. |

## Identidad visual

Para cambiar la paleta o los recursos gráficos, utiliza `assets/marca/` y `marca.css`. Los logotipos y favicons se referencian con rutas relativas en el HTML porque GitHub Pages publica este sitio debajo de `/kaiser.py/`. Conserva los identificadores del menú, las pistas y el formulario que utilizan los scripts.

## Publicación y comprobación

GitHub Pages publica `main` desde `/ (root)` en https://fatalissoul.github.io/kaiser.py/. El despliegue de GitHub Pages y el build del Worker `kaiserpy-validator` son comprobaciones distintas.

Para revisar el sitio localmente, sirve la carpeta por HTTP y abre `index.html`. Entra al reto 001, abre y cierra las pistas, comprueba la descarga y verifica el estado del formulario. La validación real depende del servicio de Cloudflare configurado en `reto.js`.
