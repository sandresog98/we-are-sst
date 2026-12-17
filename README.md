# We Are SST · Seguimiento del proyecto

**Sitio publicado:** https://sandresog98.github.io/we-are-sst/ · **Repositorio:** https://github.com/sandresog98/we-are-sst

Página web de una sola hoja (`index.html`) para compartir con el cliente el avance del proyecto:
fases generales con pasos, pendientes del cliente, decisiones tomadas, datos reales del inventario
y bitácora.

- **Sin dependencias externas:** HTML + CSS + JS embebidos; funciona offline con doble clic.
- **Solo lectura para el cliente:** el avance y los pendientes se ajustan únicamente por código en
  el objeto `PROYECTO`. La página no permite marcar pasos ni cambiar estados con clics.
- **Fases compactadas por defecto:** todas las fases inician cerradas; hacer clic en el encabezado
  solo expande o contrae el detalle de sus pasos, sin modificar el avance.
- **Animaciones:** anillo de progreso, contadores, fondo de partículas, revelado al scroll y tema
  claro/oscuro (la única preferencia que se guarda en el navegador).
- **Copiar resumen** del avance en texto plano.

## Ver en local

Abre `index.html` en cualquier navegador (doble clic) o sírvelo con:

```bash
python3 -m http.server 8090
# http://127.0.0.1:8090/
```

## Cómo actualizar el avance (solo equipo We Are)

Todo el contenido está en el objeto `PROYECTO` dentro del `<script>` de `index.html`:

- `fases[].hechosIniciales`: cuántos pasos de esa fase están hechos (0 a `pasos.length`).
- `fases[].abiertaInicial`: `true` si la fase está abierta aunque la anterior no esté 100 %.
  La siguiente fase se desbloquea automáticamente cuando la anterior llega a su total de pasos.
- `fases[].pasos[]`: título (`t`) y detalle (`d`) de cada paso.
- `cliente[].estado`: `'pendiente'` o `'recibido'` para cada solicitud al cliente.
- `decisiones`, `comparativa`, `bitacora`, `KPIS`: secciones informativas.
- `PROYECTO.actualizado`: fecha visible en la cabecera.

El estado inicial actual es: Fase 0 completada (6/6), Fase 1 en curso (6/9), Fase 2 en curso (4/8),
Fases 3–5 bloqueadas; 16/44 pasos (36 %); 0/7 pendientes del cliente recibidos.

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
