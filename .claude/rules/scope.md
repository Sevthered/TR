---
paths:
  - "mainapp/**/*.py"
  - "tr_webpage/**"
  - "templates/**"
  - "mainapp/templates/**"
  - "static/**"
---

# Scope rules (shared by views and templates)

These apply to any view, redirect, link or template that carries a school-year / trimester / class scope. Rationale: `wiki/meta/claude-md-full-2026-08-21.md`.

## School-year scoping

Nearly every list/dashboard view filters by `?school_year_id=` (sometimes `?school_year=`) and often `?trimester_id=`. **Propagate these params** in any new view or redirect, including links built in templates. With no year given, fall back to `School_year.objects.all().order_by('-year').first()`.

## Never render a disagreement — resolve it or refuse it

A page must never render two facts about one scope from separate sources with nothing forcing them to agree. Every value is correct; the defect is the relation, so value-level tests cannot catch it.

- **(a) One resolver:** resolve a page's scope once into one object and render everything from it (`class_dashboard` → `resolve_class_scope()` → `ClassScope`). **(b)** A conflict is resolved or refused, never carried forward.
- **Which one depends on whether an honest request can produce the disagreement.** `reassign_students` **drops the course and keeps the year** (with JS off the section select resubmits a stale `course_id` from an honest submit). `import_grades` and `assign_subjects` **refuse** (a CSV row's impossible year is a mistake; `assign_subjects` renders `school_year_id` hidden, so only a hand-built POST can disagree). **Do not flatten these into one behaviour.**
- **Testing corollary: assert the relation, not the values** — e.g. `test_no_assignment_ever_spans_two_school_years` walks every row asserting `course.school_year_id == trimester.school_year_id`.
- Assert on the thing with the effect, not the string describing it (`wiki/findings/assert-on-the-thing-with-the-effect.md`): a `{% comment %}` satisfies a substring test.

## class_dashboard

- Resolves scope through `resolve_class_scope()` → `ClassScope`; takes `?trimester_id=` and `?subject_courses_id=` and **ignores `?school_year_id=`** (`Course.school_year` fixes the year). Unrecognised ids fall back to the default scope. Use `scope.query_string` for redirects and links. **Do not append `?school_year_id=` to a `class_dashboard` link.**
- Returns only `_class_scope.html` for a **GET carrying `HX-Request`**; anything scope-dependent outside the fragment must be swapped out-of-band (the nav's `id="class-enrolled"`, whose target lives in `base_shell_v2`, emitted only on an HTMX request).

## Counts

- **A grade count has no denominator**: a student can hold unbounded grades per subject per trimester, so any UI showing a grade count has none. Class means are weighted by grade count.

## Dependent selects

- `hx-include` is scoped **by id, not `closest form`** — including the form sends a stale `level` and flips the endpoint into the wrong mode.
