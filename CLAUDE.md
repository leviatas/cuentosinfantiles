# CLAUDE.md — Guía del proyecto

Lector de cuentos infantiles (React + Vite, servido por Express dockerizado,
publicado con un túnel de Cloudflare). Textos de UI en español rioplatense.

- `src/pages/Home.jsx`: inicio, elige entre los cuentos de Amelia y de Didi.
- `src/pages/Reader.jsx`: portada/índice (`/:bookId`) y capítulo (`/:bookId/:num`).
- `src/books.js`: metadatos de cada libro; el JSON se importa bajo demanda.
- `src/data/*.json`: `{ parts: [{ label, name, chapters: [{ num, title, emoji?, words, blocks }] }] }`.
  Tipos de bloque: `p`, `dialog`, `aside`, `sign` (cartel), `note` (nota pinchada), `break`.
  El `html` sólo contiene `<strong>`, `<em>` y `<br>` (lo limpia `scripts/extract.py`).
- Capítulos nuevos: texto plano en `cuentos/<libro>/parte-N/NNN-titulo.txt`, se suman
  con `python3 scripts/add_chapters.py <libro>` (formato en el docstring del script).
  Amelia: cada capítulo cierra con una moraleja
  (`~ Moraleja: ...`). Hasta el cap. 180, cada martes a las cuatro Cacu hacía un plan
  numerado (el último fue el 406) y terminaba en el tacho reservado; desde el 181 los
  cuentos tratan de otras cosas y NO incluyen el plan de los martes. Mora es la
  aprendiz de Cacu; Lila es su amiga (desde el 205 vive en la casa del
  techo rojo, a quince cuadras); Tina tiene 5 años. Último: cap. 225 (termina un miércoles
  tranquilo, con la Nube Traviesa llegando antes de hora).
  Todo cuento nuevo (los dos libros): 1000 palabras como MÁXIMO, según el conteo del script.
  Didi: capítulos con emoji, tono más emotivo, sin moraleja explícita; Pipa es "ella"
  (bajita, escribe con faltas; nunca describirla como gorda ni redonda; lo mismo en Amelia), Cacu es "Fideo" del Pueblo Gris. Del 121 al 136, cuentos autoconclusivos
  y divertidos. Desde el 137 (parte 12, "Villanos en serio") Cacu y Pipa son villanos 100% en
  serio y los cuentos se centran en sus maldades y sus peleas con las Superlabubus: a veces
  ganan, nunca se vuelven buenos ni se reconcilian al final. La excusa: a Cacu le faltó la
  aceituna de la pizza (se la comió Pipa, se descubre en el 145; por el artículo 4 del
  Reglamento Universal del Villano quedan "villanos por dos"). Viven en la guarida de las
  mil goteras (el colador gigante de Bostezón) con Michi, el cactus. El 145 termina con un
  plan secreto tapado con una sábana, "con un bolcán". Último: cap. 145.
- `server.js`: sirve `dist/` con fallback a `index.html` para las rutas del SPA.
- Preferencias (tema, letra, mayúsculas) en localStorage con try/catch.
- Último cuento de cada nena (`src/progress.js`): localStorage + `GET/PUT /api/progress`
  en `server.js`, guardado en `data/progress.json` (volumen `./data`); gana el más nuevo.
  Se muestra como "Seguir leyendo · cap. N" abajo de cada tarjeta del inicio.
- Versión al pie del inicio (`__APP_VERSION__` en `vite.config.js`): versión de
  `package.json` + commit (`GIT_SHA`, lo pasa el deploy) + fecha y hora del build.

Deploy: `docker compose up -d --build` (puerto 5175) y verificar
`curl -s http://localhost:5175/health`. En el servidor lo hace solo
`.github/workflows/deploy.yml` en cada push a `main` (runner self-hosted).
