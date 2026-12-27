# Impeccable (fork de Ariel)

Fork de [pbakaus/impeccable](https://github.com/pbakaus/impeccable) (Apache-2.0) para ajustarlo a mi gusto y seguir
recibiendo lo que publique el oficial. Desde el 27/12/2026.

Es una skill de diseño de front-end para Claude Code: quita el aspecto «hecho por IA» de webs y apps y trae 24
comandos (`/impeccable critique`, `audit`, `polish`, `bolder`, `quieter`, `typeset`, `layout`, `harden`…), más un
detector de 63 reglas fijas que no usa IA.

## Cómo está instalado en la PC

- Repo en `C:/Users/Ariel/Desktop/Proyectos/herramientas/impeccable` (remoto `origin` = mi fork, `upstream` = el oficial).
- Solo la skill, sin el plugin: el plugin pone hooks globales en cada sesión (al empezar, tras cada Edit/Write y al
  terminar) y 5 subagentes, que gastan tiempo y contexto en todos los chats.
- Cada perfil (`.claude`, `.claude-cuenta2`, `.claude-cuenta3`) tiene `skills/impeccable` como enlace de carpeta a
  `plugin/skills/impeccable` de este repo. Lo que cambie ahí se usa al instante en los 3 perfiles.
- El motor (un .exe en Rust) se baja la primera vez a `~/.impeccable/bin/<versión>`; el lanzador comprueba su
  SHA-256 con `scripts/engine-checksums.txt`.
- Telemetría apagada (`"telemetry": false` en `~/.impeccable/config.json`). Sin cuenta de Impeccable no se sube nada.

Rehacer los enlaces (PC nueva o carpeta movida):

```bash
for p in .claude .claude-cuenta2 .claude-cuenta3; do
  powershell -NoProfile -Command "New-Item -ItemType Junction -Path 'C:/Users/Ariel/$p/skills/impeccable' -Target 'C:/Users/Ariel/Desktop/Proyectos/herramientas/impeccable/plugin/skills/impeccable'"
done
"C:/Users/Ariel/Desktop/Proyectos/herramientas/impeccable/plugin/skills/impeccable/scripts/impeccable.cmd" --version
"C:/Users/Ariel/Desktop/Proyectos/herramientas/impeccable/plugin/skills/impeccable/scripts/impeccable.cmd" telemetry off
```

El detector automático tras cada edición se enciende solo en el proyecto web que lo necesite, con
`/impeccable hooks on` dentro de ese proyecto.

## Dónde hacer mis cambios

- Lo que usa Claude es `plugin/skills/impeccable/` (`SKILL.md` y `reference/*.md`). Cambia ahí.
- `skill/` es la fuente del oficial; `plugin/` y las carpetas `.claude/`, `.cursor/`… se regeneran en cada versión.
  Por eso, cuando el oficial saca versión, el PR diario puede chocar con lo que yo haya cambiado en `plugin/`: se
  resuelve en el PR quedándose con lo mío donde haga falta.
- No quitar los comentarios del código del oficial: cada PR diario volvería a chocar. Mis archivos (este LEEME y
  `.github/workflows/pr-oficial.yml`) no llevan comentarios.

## PR diario con lo nuevo del oficial

`.github/workflows/pr-oficial.yml` corre cada día a las 07:00 de Ecuador (y a mano desde Actions → «PR con los
cambios del oficial» → Run workflow):

1. Apaga los workflows que vienen del oficial (CI, releases…), que en el fork no sirven y gastarían minutos.
2. Si el oficial tiene commits nuevos y no hay un PR abierto, abre uno de `pbakaus:main` → `main`. Mientras siga
   abierto, GitHub lo actualiza solo con lo que salga después.

Fusionarlo siempre con «Create a merge commit» (con squash o rebase el fork nunca queda al día y el PR vuelve a
salir con todo); si hay conflictos, se resuelven en la PC (`git pull upstream main`, arreglar, `git push`). Después
de fusionar en GitHub, en la PC: `git pull`. El repo es público (los forks de repos públicos lo son), así que
Actions no gasta minutos. GitHub suspende los workflows programados tras 60 días sin actividad en el repo: si pasa,
se reactiva en la pestaña Actions.

Si algún día quiero mandar un cambio al oficial: piden abrir antes un issue y esperar su visto bueno, y no aceptan
PRs que abra un agente de IA por su cuenta.
