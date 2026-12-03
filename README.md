# Trabajo — Ataque Downfall (CVE-2022-40982)

Carpeta de entrega para la **exposición en clase** sobre la vulnerabilidad de hardware
**Downfall / Gather Data Sampling**. Todo lo necesario está aquí dentro.

## Contenido

| Archivo | Qué es |
| --- | --- |
| [`index.html`](index.html) | **Portada del sitio** (lo que sirve Vercel en `/`): enlaza la presentación, el simulador y la documentación. |
| [`documentacion.md`](documentacion.md) | **Documentación técnica completa.** Completa `Hardware.pdf` (que terminaba en §2.4): GVI, mitigaciones y rendimiento, verificación con Crucible, detección, línea temporal, comparativa y conclusiones. Con citas `[n]`. |
| [`FUENTES.md`](FUENTES.md) | **Bibliografía aparte** con todas las citas (downfall.page, Intel SA-00828, USENIX 2023, CVE, etc.). |
| [`presentacion.html`](presentacion.html) | **Presentación** de 23 diapositivas (tema oscuro estilo NICS): qué es, a qué afecta, cómo funciona, **el código del exploit**, resultados con el simulador Crucible, mitigaciones y cierre. |
| [`simulador.html`](simulador.html) | **Simulador interactivo** (estilo *xpaze.es*): el atacante reconstruye una clave AES byte a byte; núcleo compartido víctima↔VRF↔atacante, ventana transitoria, fuga de `gather`, mapa de 256 líneas de caché Flush+Reload y votación convergente. Con interruptor de mitigación y elección de secreto (AES / PIN / palabra). |
| [`fonts/`](fonts/) | **Tipografías autoalojadas** (Mona Sans + IBM Plex Mono, las mismas de *xpaze.es*) en `woff2`. Sin dependencia de red ni de Google Fonts. |
| [`vercel.json`](vercel.json) | Configuración de despliegue estático en Vercel (sin *build*). |

> El PDF de partida (`../Hardware.pdf`) y el laboratorio real (`../LABORATORIO.md`,
> `../lab/DOWNFALL-VICTIM.md`, `../demos/mds/downfall.c`) están en la raíz del repo.

---

## Cómo presentar (en clase)

1. Abre **`presentacion.html`** en el navegador (doble clic) y pulsa `F` (pantalla completa).
2. Navegación:
   - `→` / `espacio` / clic derecho de pantalla → **avanzar**
   - `←` / clic izquierdo de pantalla → **atrás**
   - `F` pantalla completa · `N` **notas del orador** (guion por diapositiva) · `O` ir a una diapositiva · `Inicio`/`Fin`
3. La presentación no incluye diapositiva de demo: para enseñar el ataque en vivo, abre **`simulador.html`** (ver abajo).

## Demo en vivo

- **Sencilla (sin instalar nada):** abre **`simulador.html`**, elige el secreto, pulsa **Lanzar ataque**.
  Enseña el interruptor **Mitigación (microcódigo)**: con él activado, el ataque solo obtiene ruido.
- **Con el laboratorio real (opcional, Linux):** desde la raíz del repo
  ```bash
  ./lab.sh build && ./lab.sh run downfall     # recupera 0xca
  ./lab/demo-downfall-victim.sh 0xca 60        # con víctima real (PIN), ver lab/DOWNFALL-VICTIM.md
  ```

---

## Publicar en GitHub + Vercel

Esta carpeta `trabajo/` es un **sitio estático autónomo** y **plano** (todo en una
sola carpeta: HTML + CSS + JS, sin dependencias ni *build*). Las tipografías
(Mona Sans + IBM Plex Mono) están **autoalojadas** en `fonts/`: no dependen de red.

**1 · Subir a tu repo de GitHub vacío** (copia el contenido de `trabajo/` a la raíz del repo):

```bash
# dentro de tu repo recién clonado (vacío)
cp -r /home/nick/Crucible/trabajo/. .     # index.html, presentacion.html, simulador.html, fonts/, *.md, vercel.json
git add .
git commit -m "Downfall: presentación, simulador y documentación"
git push
```

> Todos los ficheros van **en la misma carpeta** (portada, páginas y `fonts/`), con
> enlaces **relativos**. Así no hay rutas rotas: funciona igual en local (doble clic
> en `index.html`), en un servidor estático y en Vercel, sea cual sea el *Root Directory*.

**2 · Importar en Vercel** → *Add New → Project → Import* tu repo:

- **Framework Preset:** `Other`
- **Root Directory:** la raíz del repo (si copiaste el contenido de `trabajo/` ahí).
  Si en cambio subiste la carpeta `trabajo/` entera, pon **Root Directory = `trabajo`**.
- **Build Command / Output:** déjalos **vacíos** (es estático; `vercel.json` ya lo configura).
- *Deploy*. URLs resultantes:
  - `/` → portada · `/presentacion.html` → presentación · `/simulador.html` → simulador.

> Alternativa sin GitHub: `npm i -g vercel && vercel` desde la carpeta.

## Aviso de honestidad

El simulador y el laboratorio son **didácticos**: Crucible **modela la fuga por software**
y **no** la extrae del silicio; además el equipo de referencia ni siquiera pertenece a las
generaciones afectadas. Sirven para explicar **el mecanismo** de una vulnerabilidad
**pública y mitigada desde 2023**. Fines educativos.
