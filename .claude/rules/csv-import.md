---
paths:
  - "mainapp/views.py"
  - "mainapp/management/**"
  - "mainapp/tests.py"
  - "mainapp/templates/mainapp/import_grades.html"
  - "mainapp/templates/mainapp/class_grades_download.html"
---

# CSV import / export rules

Detail: `wiki/flows/csv-import-export.md`, `wiki/meta/claude-md-full-2026-08-21.md`.

- Three header sets exist and do **not** all match: `download_class_list` (import template: `Nombre_Estudiante, Asignatura, Trimestre, Año_Escolar, Nota, Tipo_Nota, Numero_Tipo_Nota, Comentarios`), `import_grades` (accepts that, or English fallbacks `student_name`, `subject_name`, …), `grades_csv` (`Estudiante, Asignatura, Trimestre, Año Escolar, Nota, Tipo de Nota, Numero tipo de Nota, Comentario`) and `class_grades_download` (as `grades_csv` except `Numero_Tipo_Nota`). Only `download_class_list` is re-importable; the two exports must be re-headered first. The importer validates `reader.fieldnames` and refuses the whole file naming missing columns.
- `download_class_list` writes `course.school_year.year` into `Año_Escolar`, not `timezone.now()`.
- **Decimal trap:** pass `Decimal(...)`, never `float()`, to `Grade.grade` (`DecimalField(max_digits=4, decimal_places=2)`) — only binary-exact values (multiples of 0.5, 21 of 101 one-decimal grades) survive a float. Catch `InvalidOperation` (it inherits `ArithmeticError`, not `ValueError`). **Any new test for a numeric import must use a value like `2.66` or `7.7`; `7.5` passes against the broken code.** Row errors must surface Django's own message, not one catch-all.
- **`import_grades` never creates `School_year` or `Trimester`** — an upload must not invent a school year (`CsvImportTests` pins it); a missing one names the offending value. `Students` and `Subjects` match **by exact name string**.
- Exports write `Decimal`s through `csv.writer` (`str()`), so `2.66` stays `2.66` in the file while pages render `2,66`.
