# The denominators report
# generated: 2026-11-23T03:34:45Z

The register (manifest.jsonl)                       6598 rows
Document-backed rows (local_path)                   5229
Distinct PDFs on disk                               5205
Register-only rows (no file ever existed)           1369

Vision tier: raws committed                          4204
  + legacy md-era extractions                        962 (approx; md files without vision raws)
  filter-blocked certificates (page-level markers)   0

Structured records (pipeline-work/yaml)             5166
  coverage of document-backed rows                   99.3%

History dataset: rows                                6598
  rows with a joined document                        5187 (78.6% of register)

Organizations dataset: entities                      1643

Completion arithmetic:
  6598 register rows
    = 5205 document-backed  → vision-extracted via glm-5.3-flash + 962 legacy
      → 5166 structured records today
    + 1369 register-only rows (name, applicant, year, status — no document exists)
