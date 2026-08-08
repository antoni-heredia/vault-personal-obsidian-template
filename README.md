# vault-personal-obsidian-template

Plantilla [Copier](https://copier.readthedocs.io) para generar un vault de Obsidian ya montado: estructura de carpetas, notas índice, plantillas de nota, tableros Kanban, sprints de dos semanas y la configuración de los plugins que hacen que todo eso funcione.

Disponible en **español** e **inglés**.

> *English summary at the bottom.*

---

## Qué genera

Un vault híbrido **PARA + Zettelkasten + capa de tiempo**:

| Carpeta | Qué va dentro |
|---|---|
| `00 Inbox` | Captura sin clasificar. Se vacía en la revisión semanal |
| `01 Proyectos` | Esfuerzos con fecha de fin y resultado concreto |
| `02 Areas` | Responsabilidades continuas, sin fecha de fin |
| `03 Recursos` | Material de referencia y notas de lectura |
| `04 Archivo` | Lo inactivo. Nunca se borra, se archiva |
| `05 Notas` | Notas permanentes atómicas estilo Zettelkasten |
| `06 Diario` | Notas diarias en `YYYY/YYYY-MM-DD.md` |
| `07 Sprints` | Sprints de dos semanas por semana ISO, más `Backlog` |
| `99 Meta` | Plantillas, adjuntos, grabaciones, transcripciones y scripts |

En inglés los nombres cambian (`01 Projects`, `05 Notes`, `06 Journal`…). Todo lo demás —enlaces, consultas, configuración de plugins— se ajusta solo.

Además del árbol de carpetas trae:

- **`Home.md`**, la portada que explica el sistema entero en dos minutos.
- **`CLAUDE.md`**, las convenciones del vault para agentes de código.
- **9 plantillas de nota** (diaria, proyecto, área, lectura, nota permanente, reunión, revisión semanal, sprint y tablero).
- **Un primer sprint ya creado**, con su nota y su tablero Kanban enlazados por consultas de Tasks.
- **Dos scripts** para crear el siguiente sprint sin copiar y pegar.

## Uso

```bash
uv tool install copier      # o: pipx install copier
copier copy gh:antoni-heredia/vault-personal-obsidian-template mi-vault
```

Copier hace unas preguntas (idioma, nombre, primer sprint, plugins opcionales) y escribe el vault en `mi-vault`.

Después:

```bash
cd mi-vault
pwsh "99 Meta/Scripts/instalar-plugins.ps1"     # Windows
bash "99 Meta/Scripts/instalar-plugins.sh"      # macOS y Linux
```

Y abre la carpeta como vault en Obsidian.

### Actualizar un vault ya generado

```bash
copier update
```

Trae los cambios de la plantilla respetando tus notas. Las respuestas de la primera vez viven en `.copier-answers.yml`.

## Preguntas de la plantilla

| Pregunta | Por defecto | Qué cambia |
|---|---|---|
| `idioma` | `es` | Nombres de carpeta, plantillas y texto de todas las notas |
| `nombre_vault` | `Personal` | Cabecera de `Home.md` y de `CLAUDE.md` |
| `autor` | *(vacío)* | Línea de autoría en `CLAUDE.md` |
| `sprint_semana` | `2026-W01` | Semana ISO del primer sprint (`YYYY-Wnn`) |
| `sprint_inicio` / `sprint_fin` | | Fechas del primer sprint |
| `en_la_nube` | `true` | Avisos sobre tamaño de adjuntos; desaconseja el plugin Git |
| `tema` | `obsidian` | Tema claro, oscuro o el del sistema |
| `incluir_transcripciones` | `true` | Carpetas de grabaciones y transcripciones más su guía |
| `incluir_plugin_git` | `not en_la_nube` | Activa Obsidian Git |
| `incluir_plugin_ia` | `true` | Activa Claudian (agentes de código dentro de Obsidian) |
| `incluir_editing_toolbar` | `true` | Activa la barra de edición flotante |

## Plugins

La plantilla versiona la **configuración** de los plugins, no su código: unos 10 MB de JavaScript minificado no tienen sitio en un repositorio de notas, y congelarlos significaría quedarse en la versión del día que se hizo el commit.

El script `instalar-plugins` resuelve cada id contra el [registro oficial de Obsidian](https://github.com/obsidianmd/obsidian-releases) y descarga `manifest.json`, `main.js` y `styles.css` de la última release de GitHub. Los `data.json` existentes no se tocan.

| Plugin | Para qué está aquí |
|---|---|
| [Kanban](https://github.com/obsidian-community/obsidian-kanban) | Los tableros del Backlog y de cada sprint |
| [Tasks](https://github.com/obsidian-tasks-group/obsidian-tasks) | Las consultas que leen las tareas del tablero desde la nota de sprint |
| [Dataview](https://github.com/blacksmithgu/obsidian-dataview) | Los listados de las notas índice |
| [Templater](https://github.com/silentvoid13/Templater) | Plantillas con lógica; crea las carpetas de un sprint nuevo |
| [QuickAdd](https://github.com/chhoumann/quickadd) | El comando *Crear sprint* |
| [Calendar](https://github.com/liamcain/obsidian-calendar-plugin) | Navegar el diario |
| [Iconize](https://github.com/florianwoelki/obsidian-iconize) | Los iconos de carpeta (📥 🎯 🌱…) |
| [Style Settings](https://github.com/obsidian-community/obsidian-style-settings) | Ajustes de temas que lo soportan |
| [Editing Toolbar](https://github.com/pkm-er/obsidian-editing-toolbar) | Barra de edición flotante *(opcional)* |
| [Obsidian Git](https://github.com/vinzent03/obsidian-git) | Versionar el vault *(opcional)* |
| [Claudian](https://github.com/yishentu/claudian) | Agentes de código dentro del vault *(opcional)* |

Se versionan los ajustes de Iconize, Templater, QuickAdd y Calendar. El resto arranca con los suyos por defecto — incluida la barra de Editing Toolbar, cuya configuración es un blob de UI que no aporta nada a una plantilla.

## Decisiones de diseño

Tres cosas que no son obvias y que conviene no deshacer sin querer:

**La tarea vive en un solo archivo.** El tablero Kanban es la fuente; la nota de sprint la lee con bloques ` ```tasks ` filtrados por ruta. Marcar el checkbox en cualquiera de los dos sitios actualiza el otro, porque solo hay un sitio de verdad.

**El estado es la columna, no un campo.** Comprometido, En curso, Bloqueado y Hecho son columnas del tablero. Escribir además `estado::` en el texto crea dos verdades que se separan el primer día que arrastres una tarjeta sin editarla.

**Un solo sistema de fechas.** Kanban trae su botón de fecha (`@{...}`) y Tasks usa `📅`. La plantilla usa solo `📅`: con los dos acabas con dos fechas distintas en la misma tarjeta y ninguna consulta que vea las dos.

## Desarrollo

```bash
copier copy --data idioma=es --data sprint_semana=2026-W32 . /tmp/prueba-es
copier copy --data idioma=en --data sprint_semana=2026-W32 . /tmp/prueba-en
```

Los ficheros con sufijo `.jinja` se renderizan; el resto se copia tal cual. Los nombres de carpeta y de nota se derivan de variables calculadas (`dir_*`, `n_*`, `tpl_*`) declaradas en `copier.yml`, así que para añadir un idioma basta con extender esas variables y los bloques `{% if es %}` de cada nota.

Las variables de Obsidian y Templater (`{{title}}`, `{{date}}`, `<% %>`) se protegen de Jinja con `{% set %}` al principio de cada plantilla.

## Licencia

MIT.

---

## English

A [Copier](https://copier.readthedocs.io) template that generates a ready-to-use Obsidian vault: folder structure, index notes, note templates, Kanban boards, two-week sprints and the configuration for the plugins that make it all work. Available in **Spanish** and **English** — pick the language when generating and folder names, note text and plugin config follow.

```bash
uv tool install copier
copier copy gh:antoni-heredia/vault-personal-obsidian-template my-vault
cd my-vault
bash "99 Meta/Scripts/instalar-plugins.sh"      # or the .ps1 on Windows
```

The template versions plugin **settings**, not plugin code: the installer script resolves each plugin id against the official Obsidian registry and pulls the latest GitHub release. Run `copier update` later to pull template changes into an existing vault without touching your notes.
