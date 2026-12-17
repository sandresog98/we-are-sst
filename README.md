# We Are SST · Seguimiento del proyecto

Página web de una sola hoja (`index.html`) para compartir con el cliente el avance del proyecto:
fases generales con pasos desbloqueables, pendientes del cliente, decisiones tomadas, datos reales
del inventario y bitácora.

- **Sin dependencias externas:** HTML + CSS + JS embebidos; funciona offline con doble clic.
- **Interactiva:** los pasos se marcan como hechos (con confeti y desbloqueo del siguiente) y el
  avance se guarda en `localStorage` del navegador.
- **Modo demo:** botón “Modo demo: completar todo” para mostrar el potencial y “Restablecer avance
  real” para volver al estado actual.
- **Tema claro/oscuro** y botón para copiar el resumen del avance.

## Ver en local

Abre `index.html` en cualquier navegador (doble clic) o sírvelo con:

```bash
python3 -m http.server 8090
# http://127.0.0.1:8090/
```

## Actualizar el avance

Todo el contenido está en el objeto `PROYECTO` dentro del `<script>` de `index.html`:

- `fases[].hechosIniciales`: cuántos pasos de esa fase están hechos hoy.
- `fases[].abiertaInicial`: `true` si la fase ya se puede trabajar aunque la anterior no esté 100 %.
- `cliente`, `decisiones`, `comparativa`, `bitacora`: secciones informativas.
- `PROYECTO.actualizado`: fecha visible en la cabecera.

Los pasos se desbloquean en orden dentro de cada fase; la siguiente fase se desbloquea al completar
la anterior (salvo las marcadas con `abiertaInicial`). El progreso que marque el cliente en su
navegador es local a ese navegador y no modifica el archivo.

## Publicar con GitHub Pages

El repo se llama `we-are-sst`. Para publicarlo:

```bash
# desde esta carpeta, con gh autenticado:
gh repo create sandresog98/we-are-sst --public --source=. --remote=origin --push
# luego en GitHub: Settings → Pages → Deploy from a branch → main → / (root)
```

La URL quedará como `https://sandresog98.github.io/we-are-sst/` y se puede compartir con el
cliente. Si el repo debe ser privado, GitHub Pages requiere plan pago o publicar el HTML en otro
hosting estático.

## Estructura

```text
we-are-sst/
├── index.html     # página completa (datos + estilos + lógica)
├── README.md
└── .nojekyll      # evita procesamiento Jekyll en GitHub Pages
```
