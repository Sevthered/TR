---
paths:
  - "templates/**"
  - "mainapp/templates/**"
  - "static/**"
  - "mainapp/forms.py"
---

# Frontend rules (templates, static, Tailwind, form rendering)

Read `wiki/concepts/design-reference-dna.md` before touching any template (the dialect is deliberate and narrow). History and rationale: `wiki/decisions/ui-overhaul.md`, `wiki/meta/claude-md-full-2026-08-21.md`.

## Build

- `npm run css` (or `npm run css:watch`) rebuilds `static/css/tailwind.css` — **REQUIRED after editing any template**.
- `static/css/src/app.css` names both template roots with explicit `@source` lines. **A new template root needs its own `@source` line** or its classes are tree-shaken out. Tokens (`--color-ground`, `--spacing-row`, …) live in its `@theme` block.

## The v2 cascade

- Roots: `templates/` (`base_v2.html`, `base_shell_v2.html`, `forbidden.html`) and `mainapp/templates/` (`mainapp/` pages, `adminage/` flows). Tailwind v4 is the **only** stylesheet on disk.
- **`base.html`, `navbar.html`, `sidebar.html`, `navbar.css`, `sidebar.css`, `site-pages.css`, `global-styles.css`, `simple-layout.css`, `behaviors.js` are gone. Do not reintroduce any.** Every template extends `base_v2` or `base_shell_v2` (`login.html` extends `base_v2` directly), **except `base_v2.html` itself and the `_`-prefixed partials, which must not extend anything.** `LegacyCascadeTeardownTests` pins this; it asserts on `{% extends %}`, not the string `<!DOCTYPE`.
- **`hx-boost` only on the class_dashboard scope bar; never on a block that holds a download link** (it would AJAX the CSV).
- Scope, propagation and never-render-a-disagreement rules: `scope.md`.
- Pages fill `{% block main %}` / `{% block breadcrumb %}` / `{% block page_title %}`.
- Copy the shipped pages rather than inventing a second dialect: 1px rules only (no shadows, no lighter card surfaces), no icon tiles, `lbl` for labels, `fig` for numerals and identifiers only, `ctl` on form controls, the `ruled` filler where a list ends short. Student initials come from `student_initials()`. Use a **named group** (`group/act` + `group-hover/act:`) only where a row holds two independent links.
- **`base_shell_v2`'s nav is role-aware and load-bearing**: it branches on `user.profile.role` (professor / student+tutor+legal_tutor / administrator) because every professor destination is `@teacher_required`. Keep each role's entries as **literals**, not a loop over a context variable. The branches live in `templates/_nav_links.html`, included twice (drawer `md:hidden`, column `hidden md:*`), so **nothing in that partial may carry an `id`**. Keep the two copies in step by comparing href *sets* (`NavDrawerTests.test_both_widths_offer_the_same_destinations`). `forbidden.html` keeps the denied account's own nav.
- **`_student_record.html` is a shell-free partial** (no `{% extends %}`, no blocks, no `<h1>`), included by `student_dashboard_content.html` and `student_file.html`. Its filter links stay **path-relative** (`href="?school_year_id=…"`), never `{% url %}`-built. **Never `{% include %}` a template that `{% extends %}` another** — it renders the whole extended document inline.
- **Migrating a page is not a re-skin — check its JavaScript first.** `base_v2` loads htmx only, so every `data-action` / `data-autosubmit` attribute is **inert** (silently). Rebuild such controls (links or htmx), do not copy them. `{# … #}` is **single-line only**; use `{% comment %}` for multi-line.
- **Write forms are rendered field by field, never `form.as_p`**: a `lbl` label, the widget, errors as `text-bad`. Spanish labels and the `ctl` class are attached in `forms.py` (`GradeForm.LABELS`, `AusenciaEditForm.LABELS`), not the template.
- Django emits `aria-describedby="id_<field>_helptext"` on any widget whose field has help text: render `{{ field.help_text }}` inside `id="{{ field.auto_id }}_helptext"`.
- A control that cannot do anything must say so (e.g. `no_other_destination`); render the page against live data — no test finds it.
- Inline `<style>` is not a CSP problem (`style-src` allows `'unsafe-inline'`, `settings.py` says why); it is a consistency problem.
