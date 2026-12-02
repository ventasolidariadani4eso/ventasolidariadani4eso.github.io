# Guía breve de continuidad

Lee **Reglas** en cada tarea y consulta solo las secciones pertinentes. `README.md` describe la operación; el código y
los datos actuales son la fuente de verdad. No dupliques aquí esquemas completos ni el estado de ventas, que cambia.

## Proyecto

Web estática HTML/CSS/JS en GitHub Pages, sin servidor, build, framework ni dependencias runtime (Google Fonts y ntfy
son opcionales). Repo: `ventasolidariadani4eso/ventasolidariadani4eso.github.io`, rama `main`, Pages desde la raíz.
Web pública: <https://ventasolidariadani4eso.github.io/>; gestión: `admin.html`.
Venta solidaria de colonias (15 €; coste 8 €) y micados (12 €; coste 6,50 €).

| Archivo | Función |
|---|---|
| `index.html` | Catálogo público; lee `data/stock.json`; pedidos por WhatsApp. |
| `admin.html` | Gestión en navegador; modos completo/vendedor; lee y escribe con GitHub Contents API. |
| `catalogo.html` | Hoja A4 imprimible; herramientas compartidas en `assets/comun.js`. |
| `assets/estilo.css`, `assets/qrcode.js`, `img/` | Estilos, QR vendorizado e imágenes. |
| `data/stock.json` | Catálogo, precios, stock y muestras; público. |
| `data/ventas.enc.json`, `data/acceso.enc.json` | Gestión y acceso cifrados. No editar ni reemplazar con copias locales. |
| `privado/` | Copias y materiales locales; está en `.gitignore`, nunca subir. |

## Datos y seguridad

- `stock.json` no debe contener costes, ventas ni clientes. La gestión es AES-GCM-256 con clave PBKDF2-SHA256
  (250 000 iteraciones); el formato actual es v2. Antes de cambiar su estructura, revisa `normalizar()`, aumenta `v`
  y añade migración.
- Invariante: `stock(ref) = recibido − vendido + ajustes`. Precio y coste se guardan en cada venta.
- No subas tokens, claves, QR de configuración ni datos de clientes sin cifrar. La app conserva credenciales por
  dispositivo; usa un fine-grained PAT de la organización con `Contents: Read and write`. Los QR contienen secretos:
  enséñalos solo en persona.

## Comportamiento que hay que preservar

- La gestión está en `admin.html`; vendedor no ve cifras económicas. Los detalles de configuración están en README.
- `#resumenProductos` agrupa por producto en bloques Colonias/Micados; Colonias se subdivide en Masculinas, Femeninas
  y Nicho. Los productos se ordenan numéricamente por referencia ascendente. «Por entregar» muestra cliente y fecha;
  sus botones marcan el encargo de esa fecha como entregado, con validación de stock y confirmación. «Entregadas»
  muestra la fecha por cliente. El gradiente verde indica ventas
  relativas por categoría y el naranja señala pendientes. Los pedidos
  anulados siguen en el archivo plegable `#seguimientoCancelados`.
- `guardar()` escribe en GitHub; una interacción de escritura puede cambiar los datos reales. Durante pruebas usa datos
  ficticios y simula GitHub API y ntfy. Nunca pruebes acciones de escritura con credenciales reales del navegador.

## Reglas de cambio, prueba y publicación

1. Mantén el sitio estático, en español y sin servicios nuevos de runtime. Actualiza la documentación directamente
   relacionada.
2. Revisa `git status` y los cambios antes de editar. No descartes cambios ajenos ni uses `git checkout`, `git restore`
   o `git stash`. No incluyas `data/*.json` en cambios de código ni los reemplaces con copias antiguas; la web los
   actualiza continuamente. Corrige datos mediante la app salvo petición explícita.
3. Prueba lo mínimo pertinente. Para vista local: `python -m http.server 8000`; para `admin.html`, usa almacén y
   respuestas API ficticios. Comprueba anchos aproximados de 1400, 1000, 700 y 390 px.
4. Antes de publicar, confirma que solo preparas archivos de la tarea; integra `origin/main` con rebase sin perder
   cambios remotos, y publica solo si se solicita. Usa mensajes de commit genéricos que no revelen actividad de venta.
   Pages se despliega desde `main`; comprueba el workflow y la web tras publicar.
