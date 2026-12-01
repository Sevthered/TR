# CLAUDE.md

Django 5.2 app (`mainapp` + `tr_webpage`). Only what cannot be found in the code lives here; path-scoped rules are in `.claude/rules/` (`backend.md`, `frontend.md`, `csv-import.md`) and load when you touch those files. Full pre-cap text of this file: `wiki/meta/claude-md-full-2026-08-21.md`.

## Commands

```bash
source venv/bin/activate          # all commands below assume active venv

podman-compose up -d              # start PostgreSQL (compose.yaml, port 5432)
python manage.py migrate
python manage.py createcachetable # REQUIRED — see Rate limiting below
python manage.py runserver        # http://127.0.0.1:8000/

python manage.py makemigrations mainapp
python manage.py createsuperuser        # a *Django admin* superuser, not an app administrator
python manage.py shell

# The first (or a replacement) application administrator. Deliberately a
# command and not a page — see Role assignment below.
python manage.py create_administrator <usuario>             # prompts for the password

# Seed data
python manage.py create_students_eso4a --year "2026-2027"   # 30 Faker students into Eso 4A
python manage.py import_grades path/to/file.csv             # bulk grade import (CLI variant)

# Tests — mainapp/tests.py
# POSTGRES_TEST_DB overrides the test database name, so a second worktree
# can run the suite against the same Postgres without colliding.
python manage.py test mainapp
python manage.py test mainapp.tests.SomeTest.test_method     # single test

npm run css                       # rebuild static/css/tailwind.css — REQUIRED after editing any template
npm run css:watch
./count.sh                        # scc line count, excludes venv/pycache
```

`./run.sh` starts DB + server in a tmux session (`PROJECT_DIR` derives from `BASH_SOURCE`, so it works from any checkout).

Secrets come from the environment: `SECRET_KEY` is required (raises if unset), `DEBUG` defaults to `False`, `ALLOWED_HOSTS` is env-driven. See `.env.example`.

## Authorization

- **Authorization IS decorator-based.** Use the decorators, not inline role checks: `@role_required('professor')` (403 + `forbidden.html` on mismatch) and `@teacher_required` (the above PLUS `profile.teacher is not None`).
- Object scoping goes through `teacher_courses(profile.teacher)` and `teacher_students(profile.teacher)`. **New professor views must use both** — a decorator alone does not stop a teacher reading another teacher's students.
- `Subjects_Courses.assigned_course_sections` is unsafe for authorization (see `backend.md`).
- `Profile.role` ∈ `professor | student | tutor | administrator`. A `User` with no `Profile` is signed back out with a message naming the fix.

## Role assignment — the split is a security boundary

- `create_account` (`/adminage/create-account/`, `@role_required('administrator')`) creates professor / student / tutor. `manage.py create_administrator` creates administrators, gated on shell access.
- `ProfileAdmin.get_readonly_fields` makes `Profile.role` writable only by a superuser (`wiki/findings/profile-admin-privilege-escalation.md`). An in-app form able to mint administrators would hand every administrator session that escalation, and a stolen cookie would become a permanent foothold. **Do not add the `administrator` option to the form.** `AccountCreationForm.ASSIGNABLE_ROLES` excludes it and `clean_role` refuses it again — the choices list is not a control against a hand-built POST. `AccountCreationTests.test_the_form_cannot_mint_an_administrator` asserts on the absence of the row, not on the error message.
- An administrator `Profile` is **not** `is_staff`; `create_administrator` does not create a superuser. Do not make it one.
- The account write is one `transaction.atomic()` in both doors — never half-write a `User` without a `Profile`.
- Refused at creation: a `student` Profile with a null `student` FK, and a tutor with no `children`. A professor with no `Teachers` row **is** allowed (`teacher_required` renders `forbidden.html` with `unlinked_teacher`).

## Rate limiting needs a cache table the test suite creates for you

`CACHES` is `DatabaseCache` on table `django_cache`, created by **`manage.py createcachetable`, not by a migration**. Every `@ratelimit` view raises `ProgrammingError: relation "django_cache" does not exist` (HTTP 500) without it. **The suite is structurally blind to this** — Django's test runner calls `createcachetable` itself — so a green run says nothing about the real database. `.github/workflows/ci.yml` runs the command; run it in every new environment.

## Content-Security-Policy

`script-src 'self'` with **no `unsafe-inline`**, per-response nonces, no CDN allowance (`settings.py`). For any frontend work:

- All JS vendored under `static/js/vendor/`. No CDN `<script>`.
- No webfont URLs and no Google Fonts `@import` — blocked, fall back **silently**.
- HTMX `hx-on:` attributes eval strings and violate the policy. Stay on `hx-get` / `hx-post` / `hx-boost`.
- Links must work with JavaScript off.
- A screenshot cannot reveal any of these. Check the browser console.

## Project wiki

`wiki/` holds the project wiki (immutable sources under `.raw/`). Read `wiki/hot.md` first, then `wiki/index.md`, then individual pages; stop as soon as you have enough. **Do not** read the wiki for general Django or Python questions, or for anything visible in the files you have open. `wiki/findings/` holds the reasoning behind the auth decorators, CSP, rate limits and audit log — read it to avoid undoing a deliberate decision.

- `[[Page-Name]]` citations inside `wiki/findings/` point at the **Tech-Books** vault (`~/Obsidian/Tech-Books`), not this one. They render unresolved on purpose. **Do not create local stubs for them.**
- This heading is `## Project wiki`, deliberately **not** `## Knowledge wiki` — the `tech-books-review` skill scans for the latter plus a `Vault:` path and would redirect book reviews at this vault.
- Conventions: `wiki/meta/conventions.md`. Operation history: `wiki/log.md` (append-only, newest first).
