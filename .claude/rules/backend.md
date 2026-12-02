---
paths:
  - "mainapp/**/*.py"
  - "tr_webpage/**"
---

# Backend rules (views, models, forms, settings, tests)

Scope, never-render-a-disagreement and class_dashboard rules: `scope.md`. Full text and rationale: `wiki/meta/claude-md-full-2026-08-21.md`; findings in `wiki/findings/`.

## Data model traps

- `Grade` is unique on `(student, subject, trimester, school_year, grade_type, grade_type_number)`; `grade_type_number` `0` means *unnumbered*, not "the first one". (No-denominator rule: `scope.md`.)
- `Ausencias` is unique on `(student, subject, trimester, date_time)`; `Tipo` is NOT in that key.
- `Grade` has **no FK to `Course`, `Teachers` or `Subjects_Courses`**; joining grades to a class goes through `Students_Courses` and is unenforced.
- `Students_Courses` is unique on `(student, course_section)` and carries **no year** — the year lives on `Course.school_year`. Any lookup of "this student's enrolment" that does not filter by year picks an arbitrary row (`wiki/findings/reassign-writes-to-the-wrong-year.md`).
- `Subjects_Courses.assigned_course_sections` (M2M to `Students_Courses`, the per-subject roster) is **unsafe for authorization**: one admin form writes it and `.clear()`s it on an empty submit, so it is often empty. Its one reader is `resolve_class_scope()`, which only *narrows* a roster, only when non-empty, after re-filtering by `course_section=course`. Consume the *resolved* roster (`scope.students`), never the M2M.
- Match the legacy naming (CapitalCase fields, mixed singular/plural models, explicit AutoField PKs) rather than normalizing.
- Aggregates exist in exactly one place: `class_metrics()`. Any other average, total or rate is a **new backend feature**. Copy its pattern: two aggregate queries plus a Python merge, **never one annotated queryset over `Students`** (`grade` and `ausencias` are multi-valued; annotating both multiplies rows). Class means are **weighted by grade count**.
- `sort_key_section` must stay total (nothing validates `Section` on the way in); `CourseSectionForm` validates against `MAIN_COURSES`.
- The bulk-absence loop separates `IntegrityError` from `ValidationError` and names skipped students; the residual `except Exception` logs through `audit()` on purpose. Do not report a partial failure as success.
- `except Model.DoesNotExist` does not catch `ValueError` from a non-numeric pk; a queryset is lazy, so force evaluation inside the guard.

## Dependent dropdowns (htmx, never JSON)

- **No JSON endpoint is left; never add a `JsonResponse`** (not imported by `views.py`). A new dependent select = a view rendering a partial + a `path('ajax/...')` entry. Exactly two cascades: `load_course_sections` (type → nivel → sección) and `ajax_load_trimesters` (year → trimestre).
- `load_course_sections` returns the **whole dependent block** `adminage/_course_dependents.html` (htmx allows one `hx-target`; an oob `<select>` would nest inside a wrapped `<option>`). `views.course_cascade_context()` feeds first paint and swap. (`hx-include` rule: `scope.md`.)
- `load_trimesters` (URL name `ajax_load_trimesters`): `@teacher_required`, renders `mainapp/_trimester_options.html`, accepts `school_year` or `school_year_id`; option text must stay in step with `GradeForm.label_from_instance`; `GradeForm.__init__` honours `initial['school_year']` so it works with JS off.
- `MAIN_COURSES` (`forms.py`) defines valid levels (`Eso: 1-4`, `Bachillerato: 1-2`, `IB: 1-2`).

## Administrator flows

- `reassign_students`: POST contract unchanged on purpose (`ReassignStudentsTests`); one grouped `<select name="assignments">` per row, option value is the `student_id:course_id` pair, empty option `value=""` is skipped; destinations span **every school year**; `_destination_groups()` orders in the database; the redirect carries scope (`_reassign_url`). A submitted `school_year_id` that disagrees with the course **drops the course and keeps the year**; with no `school_year_id` the year comes from the row. Type and level are recovered from the row. `no_other_destination` names the one-course state.
- `create_and_assign_student` deliberately has **no cascade** (one POST form; a GET round trip would drop typed data or put personal data in the query string).
- `assign_subjects` / `reassign_students` with only `?course_id=` recover type and level server-side from the course row.

## Locale and rate limiting

- `LANGUAGE_CODE = 'es-es'`: `datetime-local` / `date` widgets need an explicit `format='%Y-%m-%dT%H:%M'` or the browser **silently blanks the control**; anything writing a number into a file goes through `str()`, not the locale.
- `@ratelimit` views: `grades_csv`, `search_students`, `import_grades`, `class_grades_download`. Rejections are **429** via `RatelimitTo429Middleware`; django-axes 6.x also defaults to 429 (`AXES_HTTP_RESPONSE_CODE` not overridden), so lockout and rate-limit are indistinguishable in logs.
