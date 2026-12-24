# Data format: healthcare-reports/1

This is what the `publish_health_report` tool takes. Extra fields are refused. Never hand this data to the person as a file (HR-42).

```json
{
  "format": "healthcare-reports/1",
  "person": {"name": "Meera Shah", "sex": "female", "age": 46},
  "reports": [
    {"id": "R1", "date": "2025-03-10", "time": "08:30", "lab": "City Diagnostics", "kind": "blood", "file": "city-diagnostics-march.pdf"},
    {"id": "R2", "date": "2026-11-02", "time": "08:10", "lab": "City Diagnostics", "kind": "blood", "file": "blood-test-nov-2026.pdf"},
    {"id": "R3", "date": "2026-11-02", "time": "12:15", "lab": "Scan Centre", "kind": "scan"}
  ],
  "results": [
    {"report": "R1", "test": "ldl", "name": "LDL Cholesterol", "value": 148, "unit": "mg/dL", "high": 100, "high_exclusive": true, "range_text": "Optimal <100", "page": 2},
    {"report": "R2", "test": "ldl", "name": "LDL Cholesterol", "value": 162, "unit": "mg/dL", "high": 100, "high_exclusive": true, "range_text": "Optimal <100", "page": 2},
    {"report": "R2", "test": "hba1c", "name": "HbA1c", "value": 5.7, "unit": "%", "high": 5.7, "high_exclusive": true, "range_text": "Below 5.7%: Normal; 5.7-6.4%: Prediabetic; 6.5% or more: Diabetic", "page": 4},
    {"report": "R2", "test": "alt", "name": "SGPT", "value": 39, "unit": "U/L", "high": 45, "range_text": "Up to 45", "page": 3},
    {"report": "R2", "test": "urine_protein", "name": "Protein", "value_text": "Trace", "range_text": "Nil", "page": 6},
    {"report": "R2", "test": "other", "name": "Ammonia", "value": 32, "unit": "µmol/L", "low": 11, "high": 51, "range_text": "11-51", "page": 3}
  ],
  "findings": [
    {"report": "R3", "title": "USG Abdomen", "text": "Impression: ...word for word...", "page": 1}
  ],
  "summary_points": [
    {"test": "ldl", "text": "LDL Cholesterol has been above the lab's range in both reports, from 148 mg/dL on 10 Mar 2025 to 162 mg/dL on 2 Nov 2026."}
  ],
  "made_with": "Claude"
}
```

## Fields

| Field | Rule |
|---|---|
| `person.name` | The name as printed on the reports. Letters only: no numbers (phone numbers and IDs are refused). |
| `person.sex` | `female`, `male`, `other` or `not stated`. |
| `person.age` | Age on the latest report, or leave it out. |
| `reports[].id` | Short and unique ("R1", "R2"). |
| `reports[].date` | Sample collection date, `YYYY-MM-DD`. |
| `reports[].time` | Collection time, `HH:MM` (24-hour), if printed. The page shows it when two reports share a date. |
| `reports[].kind` | `blood`, `urine`, `scan` or `other`. |
| `reports[].file` | The file name as uploaded, e.g. `thyrocare-apr-2021.pdf`. The page prints it in small type under the lab's own wording for a range ("From your lab report: …"). Leave it out if the name has a phone number, an ID (7 or more digits in a row are refused), an email or an address in it; the page then names the lab and the date. For a saved copy, keep each old report's `file` as it is. |
| `results[].test` | A key from tests.md, or `other`. |
| `results[].name` | The name exactly as printed. |
| `results[].value` | The number exactly as printed (230.3 stays 230.3), for a number result. |
| `results[].value_text` | The word, for a word result (Nil, Trace, Positive). Use this or `value`, not both. |
| `results[].unit` | As printed. Empty if none. |
| `results[].low`, `high` | The printed range, in the printed unit. Leave out what isn't printed. |
| `results[].low_exclusive`, `high_exclusive` | `true` when the limit itself is outside the range. "Below 5.7", "less than 5.7" or "<5.7" → `high: 5.7, high_exclusive: true` (so 5.7 is outside). "Above 40" or ">40" → `low: 40, low_exclusive: true`. "Up to 100", "≤100", "40 or more" and "≥40" leave them out. |
| `results[].range_text` | The range exactly as printed, **with the lab's own words** (Normal, Prediabetic, Deficiency…): the page shows them with their source. At most 300 characters: if the lab printed more (for example bands for men and women), keep the bands that apply to this person. |
| `results[].lab_flag` | `high`, `low` or `abnormal`, only if the lab marked it. |
| `results[].page` | The page number in that report. |
| `findings[]` | Scans and written reports: `title` plus `text` quoted word for word, with no patient details. |
| `summary_points` | 3 to 5 points, following wording.md: `test` (a key from tests.md, or an "other" test's printed name) and `text` (at most 300 characters). Every number must be printed on the reports. |
| `summary` | Only in older saved copies. Leave it out. |
| `made_with` | `Claude`, `ChatGPT` or `Other`. |

Never include phone numbers, addresses, patient or sample IDs or the referring doctor. A file name goes only in `reports[].file`, and only when it has none of these in it.
