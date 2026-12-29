---
license: cc-by-4.0
pretty_name: IRS IDRS Transcript Transaction Codes & CSED Tolling Rules (2026)
task_categories:
  - tabular-classification
language:
  - en
tags:
  - irs
  - tax
  - accounting
  - cpa
  - open-data
---

# IRS IDRS Transcript Transaction Codes & CSED Tolling Rules (2026)

Structured, machine-readable reference dataset of **57 official IRS IDRS Transaction Codes (TC 150–977)** and **7 statutory Collection Statute Expiration Date (CSED) tolling rules** derived from public IRS Document 6209 and Internal Revenue Manual (IRM) guidelines.

Maintained by **PDFWorkpapers Maintainers** as an open reference companion to **[PDFWorkpapers](https://pdfworkpapers.com/)** (100% browser-local offline CPA PDF workpaper & transcript toolkit).

## Files Included

- `irs-transcript-codes.json` — Nested schema with all 57 IRS transaction codes (`code`, `title`, `category`, `severity`, `csedImpact`, `plainEnglish`, `actionHint`) plus 7 statutory CSED tolling rules (`IRC § 6502`, `IRC § 6331(k)`, `IRC § 6503(h)`, `IRC § 6330(e)(1)`).
- `irs-transcript-codes.csv` — Flat 57-row CSV ready for Excel, pandas, DuckDB, or SQL import.
- `irs-csed-tolling-rules.csv` — Flat 7-row statutory CSED tolling buffer & overlap-merging matrix.

## Interactive Tools & Documentation

- **Interactive IRS Transcript Code Lookup**: https://pdfworkpapers.com/irs-transcript-codes/
- **Statutory IRS CSED Calculator (with Overlapping Tolling Merge & CDP 90-Day Floor)**: https://pdfworkpapers.com/irs-csed-calculator/
- **Offline IRS Transcript PDF to Excel/CSV Converter**: https://pdfworkpapers.com/irs-transcript-to-excel/
- **100% Local Offline CPA PDF Workpaper App**: https://pdfworkpapers.com/app/
- **Zenodo Permanent DOI**: https://doi.org/10.5281/zenodo.25739136
- **PyPI Package**: https://pypi.org/project/irs-csed-codes/
- **Source Repository**: https://github.com/pdfworkpapers/irs-csed-codes

## Quick Usage

### Python
```python
from irs_csed_codes import DATA

print(DATA["code_count"])  # 57
tc_846 = next(c for c in DATA["transaction_codes"] if c["code"] == "846")
print(tc_846["title"], "-", tc_846["plainEnglish"])
```

### JavaScript / Node.js
```js
const data = require("irs-csed-codes");
console.log(data.code_count); // 57
```

## License & Attribution

Published under **CC BY 4.0** by PDFWorkpapers Maintainers (`hello@pdfworkpapers.com`).
Informational and technical reference only — not legal or tax advice. Always verify against current IRS Document 6209 / IRM provisions.
