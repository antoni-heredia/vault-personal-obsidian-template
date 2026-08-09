# vault-personal-obsidian-template

*[Español](README.es.md)*

A [Copier](https://copier.readthedocs.io) template that generates a ready-to-use Obsidian vault: folder structure, index notes, note templates, Kanban boards, two-week sprints and the configuration for the plugins that make all of it work.

Available in **English** and **Spanish** — pick the language when generating and folder names, note text and plugin config all follow.

---

## What it generates

A hybrid **PARA + Zettelkasten + time layer** vault:

| Folder | What goes in it |
|---|---|
| `00 Inbox` | Unsorted capture. Emptied during the weekly review |
| `01 Projects` | Efforts with an end date and a concrete outcome |
| `02 Areas` | Ongoing responsibilities, no end date |
| `03 Resources` | Reference material and reading notes |
| `04 Archive` | The inactive stuff. Never deleted, archived |
| `05 Notes` | Atomic permanent notes, Zettelkasten style |
| `06 Journal` | Daily notes at `YYYY/YYYY-MM-DD.md` |
| `07 Sprints` | Two-week sprints by ISO week, plus a `Backlog` |
| `99 Meta` | Templates, attachments, recordings, transcripts and scripts |

In Spanish the names change (`01 Proyectos`, `05 Notas`, `06 Diario`…). Everything else — links, queries, plugin configuration — adjusts itself.

Beyond the folder tree it ships:

- **`Home.md`**, the front page that explains the whole system in two minutes.
- **`CLAUDE.md`**, the vault's conventions for coding agents.
- **9 note templates** (daily, project, area, reading, permanent note, meeting, weekly review, sprint and board).
- **A first sprint, already created**, with its note and its Kanban board wired together by Tasks queries.
- **Two scripts** for creating the next sprint without copy-pasting.

## Usage

```bash
uv tool install copier      # or: pipx install copier
copier copy gh:antoni-heredia/vault-personal-obsidian-template my-vault
```

Copier asks a handful of questions (language, name, first sprint, optional plugins) and writes the vault into `my-vault`.

Then:

```bash
cd my-vault
pwsh "99 Meta/Scripts/instalar-plugins.ps1"     # Windows
bash "99 Meta/Scripts/instalar-plugins.sh"      # macOS and Linux
```

And open the folder as a vault in Obsidian.

### Updating an existing vault

```bash
copier update
```

Pulls template changes in while leaving your notes alone. The answers from the first run live in `.copier-answers.yml`.

## Template questions

| Question | Default | What it changes |
|---|---|---|
| `idioma` | `es` | Folder names, templates and the text of every note |
| `nombre_vault` | `Personal` | Heading of `Home.md` and `CLAUDE.md` |
| `autor` | *(empty)* | Authorship line in `CLAUDE.md` |
| `sprint_semana` | `2026-W01` | ISO week of the first sprint (`YYYY-Wnn`) |
| `sprint_inicio` / `sprint_fin` | | Dates of the first sprint |
| `en_la_nube` | `true` | Warnings about attachment size; discourages the Git plugin |
| `tema` | `obsidian` | Light theme, dark theme or match the system |
| `incluir_transcripciones` | `true` | Recordings and transcripts folders plus their guide |
| `incluir_plugin_git` | `not en_la_nube` | Enables Obsidian Git |
| `incluir_plugin_ia` | `true` | Enables the in-vault coding agent plugin |
| `incluir_editing_toolbar` | `true` | Enables the floating editing toolbar |

The question names are in Spanish because that's the template's own language; the vault they produce is in whichever language you pick.

## Plugins

The template versions plugin **configuration**, not plugin code: 10 MB of minified JavaScript has no business in a notes repository, and freezing it would pin you to whatever version was current on the day of the commit.

The `instalar-plugins` script resolves each id against the [official Obsidian registry](https://github.com/obsidianmd/obsidian-releases) and downloads `manifest.json`, `main.js` and `styles.css` from the latest **stable** GitHub release. Existing `data.json` files are left untouched.

| Plugin | Why it's here |
|---|---|
| [Kanban](https://github.com/obsidian-community/obsidian-kanban) | The Backlog board and each sprint's board |
| [Tasks](https://github.com/obsidian-tasks-group/obsidian-tasks) | The queries that read board tasks from the sprint note |
| [Dataview](https://github.com/blacksmithgu/obsidian-dataview) | The listings in the index notes |
| [Templater](https://github.com/silentvoid13/Templater) | Templates with logic; creates a new sprint's folders |
| [QuickAdd](https://github.com/chhoumann/quickadd) | The *Create sprint* command |
| [Calendar](https://github.com/liamcain/obsidian-calendar-plugin) | Navigating the journal |
| [Iconize](https://github.com/florianwoelki/obsidian-iconize) | The folder icons (📥 🎯 🌱…) |
| [Style Settings](https://github.com/obsidian-community/obsidian-style-settings) | Theme settings, for themes that support it |
| [Editing Toolbar](https://github.com/pkm-er/obsidian-editing-toolbar) | Floating editing toolbar *(optional)* |
| [Obsidian Git](https://github.com/vinzent03/obsidian-git) | Versioning the vault *(optional)* |
| [Claudian](https://github.com/yishentu/claudian) | Coding agents inside the vault *(optional)* |

Settings are versioned for Iconize, Templater, QuickAdd and Calendar. The rest start with their own defaults — including the Editing Toolbar, whose configuration is a UI blob that adds nothing to a template.

## Design decisions

Three things that aren't obvious and are worth not undoing by accident:

**A task lives in exactly one file.** The Kanban board is the source; the sprint note reads it with ` ```tasks ` blocks filtered by path. Ticking the checkbox in either place updates the other, because there is only one real place.

**Status is the column, not a field.** Committed, In progress, Blocked and Done are board columns. Also writing `status::` in the text creates two truths that drift apart the first day you drag a card without editing it.

**One date system.** Kanban has its own date button (`@{...}`) and Tasks uses `📅`. The template uses `📅` only: with both you end up with two different dates on the same card and no query that sees them both.

## Development

```bash
copier copy --data idioma=en --data sprint_semana=2026-W32 . /tmp/test-en
copier copy --data idioma=es --data sprint_semana=2026-W32 . /tmp/test-es
```

Files suffixed `.jinja` are rendered; everything else is copied verbatim. Folder and note names come from computed variables (`dir_*`, `n_*`, `tpl_*`) declared in `copier.yml`, so adding a language means extending those variables and the `{% if es %}` blocks inside each note.

Obsidian and Templater variables (`{{title}}`, `{{date}}`, `<% %>`) are shielded from Jinja with a `{% set %}` at the top of each template.

Two encoding details that are load-bearing:

- `instalar-plugins.ps1.jinja` carries a UTF-8 BOM. Without it, PowerShell 5.1 parses the file as ANSI and mangles every accented character. Copier preserves the BOM through rendering.
- `.gitattributes` forces LF everywhere. A shebang ending in CRLF makes bash fail with `bad interpreter` on macOS and Linux.

## License

MIT.
