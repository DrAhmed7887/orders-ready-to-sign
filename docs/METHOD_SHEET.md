# Firma: method sheet (one page, for Ahmed to rehearse)

Every number here is in [`CLAIMS.md`](CLAIMS.md) with its holding file. Nothing is new data. Checked against the repo on 22 Nov 2026 (`python3 -m pytest -q`: 796 passed, 4 skipped).

## In one sentence
Each morning Firma reads a family doctor's patient list, finds people whose kidney check is overdue, unrepeated or getting worse, and prepares the next lab order with its reason; the doctor signs or dismisses it, and nothing is sent anywhere.

## Pipeline (five steps, traced in [`workflow.svg`](workflow.svg))
| # | Step | Code | What it does |
|---|---|---|---|
| 1 | Extract | [`ejecutar.py`](../ejecutar.py) `construir()`, `_validar()` | Loads an OMOP-shaped SQL extract into an in-memory SQLite DB. The extract may only INSERT into data tables (`_solo_insertar` authorizer). `_validar()` rejects it if the reference date is missing, a date is not `YYYY-MM-DD`, a result is non-numeric text such as "<3", or a row points to a missing row. "Today" is the extract's reference date, never the clock, so the same extract always gives the same output. |
| 2 | Signed rules | [`rules/`](../rules/) (SQL, one file per rule); thresholds in [`00_parametros.sql`](../rules/00_parametros.sql) | S1a no ACR in more than 12 months; S1b last ACR ≥ 30 mg/g, not repeated in more than 6 months, no CKD code; S3 eGFR slope below −5/year (≥ 3 values over ≥ 12 months) or a fall in G category with ≥ 25 % drop; S3c isolated eGFR fall above 20 %. Each threshold has a source (KDIGO 2012 / 2024, PROT-AP ERC 2025) or is marked a design decision. Signed by Ahmed (13–14 Nov 2026). |
| 3 | Note reader (the only AI step) | [`notas/leer.py`](../notas/leer.py), [`notas/verificar.py`](../notas/verificar.py) | Qwen3-4B-Instruct-2507 (Apache-2.0; temperature 0, seed 35) only points to a numbered sentence and a label. The code copies that sentence from the note, rejects negations, plans, requests, other people and instructions aimed at the model, and reads the value and date itself (`verificar()`). Any failed check means no effect. |
| 4 | Final rules | `rules/n1_nota_confirma.sql`, [`rules/supresion.sql`](../rules/supresion.sql) | Per [`REGLAS.md`](REGLAS.md) (N1, signed 14 Nov): a checked "test already done" finding (one date read by the code, within 12 months) retires that test like a pending order, except an abnormal ACR, which never retires and can instead give S1c (two abnormal ACRs ≥ 3 months apart: consider a CKD code). Refusal (N1b) and Nephrology follow-up (N1c) only add a note line; they never retire. Any doubt = no effect. Suppression keeps the list quiet (test already ordered or recently repeated; incomplete extract; missing value or unknown unit = "insufficient information", never normal). |
| 5 | The doctor signs | [`ui/index.html`](../ui/index.html) | Three groups (Getting worse, No follow-up, Test due), reason with date and value, prepared order, progress-note line, review date. Sign, postpone, or dismiss with a reason. Decision log is browser-only. It never proposes a drug; a diagnosis stays with the doctor. |

## Evidence in four lines
1. **Gap sized on real public data (NHANES 2021–2023, survey-weighted, n = 2,216):** 143 per 1,000 adults with diabetes or hypertension have ACR ≥ 30 mg/g with eGFR ≥ 60 (95 % CI 128–159), "1 in 7". A last-eGFR-below-60 filter finds 481 per 1,000 single-visit markers.
2. **Non-circular secondary result (NHANES 2009–2010, n = 360):** 52.4 % (95 % CI 44.1–60.6) of the engine's repeat-ACR orders were ≥ 30 again on a second urine within 10 days. A second positive, not a diagnosis (that needs more than 3 months).
3. **Pre-registered:** protocol committed and signed before the evaluation code (15 Nov 2026); amendments dated ([`EVAL_PROTOCOL.md`](EVAL_PROTOCOL.md)). Files pinned by SHA-256 (`eval/nhanes/MANIFEST.json`). No random step.
4. **Reproduce:** `pip install -r requirements-eval.txt && python3 eval/nhanes/fetch.py && python3 eval/nhanes/run.py`. No keys. CI on every push.

## What is weak (say it before they do)
- Note reader, real Spanish case reports: found a finding in 3 of 98 notes that had one (3.1 %, CI 0.6–8.7); no creatinine/eGFR value read in 94 notes; ACR found in 5 of 21 notes, value read in 0 of 5. It can add a grey line; it cannot be relied on to find tests already done.
- Accepted findings on 300 held-out CodiEsp cases: 4 accepted, 1 wrong. On 300 LivingNER cases: 25 accepted, 3 wrong (round 13–14 checks; round 15 removes 2 of the 3 but is a descriptive re-score, not a new test).
- The review of those findings was by an AI agent, not a physician. Ahmed's check of 20 verdicts is still open.
- On one NHANES visit the engine flag and the ACR ≥ 30 reference are the same threshold: 143 per 1,000 sizes the gap, it is not an accuracy claim. Note reader, S1c and suppression never ran on real data.
- US data, hospital case reports, synthetic sets written by the same AI that wrote the rules (not blind). FHIR R4 reader tested on synthetic bundles only. Not connected to any health record.
