# Understanding the Privacy-Accuracy Tradeoff of Differential Privacy

| File | What it is |
|---|---|
| `report.pdf` / `report.docx` / `report.md` | The complete report: Chapters 1 to 6, references, plain-language guide (Appendix A) and reproducibility notes (Appendix B) |
| `introduction.md` | Chapter 1 after the humanizer pass, with objectives and research questions aligned to the project proposal and a PIPEDA paragraph |
| `chapters_2_6.md` | Chapters 2 to 6 and the appendices |
| `DP.ipynb` | The notebook used for the report: cells 1 to 10 (the first single-count experiment) plus cells 11 to 20 running Experiments A to D with a fixed seed |
| `DP_original.ipynb` | The notebook as supplied |
| `results/` | CSV tables and figures produced by `DP.ipynb`; every number in Chapter 4 comes from these files |
| `original_introduction.md` | Chapter 1 as first supplied |

Regenerate the documents: `pandoc report.md -o report.docx --resource-path=.` then convert to PDF.
