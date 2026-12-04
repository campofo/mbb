# CIS*6530 Assignment 5: malware analysis drafts (pack szde33rw)

Drafts written from a static read of the sample (never run). Due 5 December 2026.

| File | Status |
|---|---|
| `config.json` | Filled from the analysis; check each value in Binary Ninja |
| `decoding.csv` | 10 rows, every row checked against the sample bytes |
| `iocs.csv` | Draft: 11 defanged indicators with strength, lifespan, false-positive risk and evidence |
| `attack_mapping.csv` | Draft: 8 techniques, IDs checked on attack.mitre.org |
| `report.html` / `report.pdf` | Draft report, parts A to F, BLUF and TLP:GREEN on page 1 |

Still to do by the student, in Binary Ninja Free:

- `analysis.bndb` with the five functions renamed and the patch at 0x401224 (ja to jmp) saved.
- `evidence/` with at least five screenshots; the report cites file names such as `evidence/01_entry_stub.png`, so rename to match or edit the report.
- `config.json` and `decoding.csv`, filled in by hand from the templates (values are in the report).
- `ai_use.md`: drafted; complete the bracketed "What I did myself" lines so they are true.
- Name and student number in the report header.

The sample (`.malz`) is deliberately not stored in this repository.
