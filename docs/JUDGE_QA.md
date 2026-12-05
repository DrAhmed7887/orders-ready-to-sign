# Seven questions judges may ask, with answers from the repo

For Ahmed to rehearse. Each answer uses only numbers in [`CLAIMS.md`](CLAIMS.md); the file that holds each is named. Method overview: [`METHOD_SHEET.md`](METHOD_SHEET.md). Checked 22 Nov 2026 (796 tests passed, 4 skipped).

**1. Is there a real pipeline, or a prompt and a UI?**
A real one, and the AI is the smallest part. Signed SQL rules (S1a, S1b, S3, S3c) run over an OMOP-shaped extract in `ejecutar.py`; the extract is validated and can only insert data. A 4-billion-parameter open model (Qwen3-4B-Instruct-2507) reads free-text notes, but it only points to a numbered sentence: `notas/verificar.py` copies the sentence, rejects negations, plans, other people and instructions aimed at the model, and reads the value and date itself. The rules then decide.

**2. What does the headline number actually mean? Is it an accuracy claim?**
No. In NHANES 2021–2023 (n = 2,216), 143 per 1,000 adults with diabetes or hypertension (95 % CI 128–159) have ACR ≥ 30 mg/g with eGFR ≥ 60, which a last-eGFR-below-60 filter misses. On a single visit the engine's flag and that reference are the same threshold, so this sizes the gap the tool targets. It does not measure accuracy (`eval/results/nhanes.json`; protocol stated this up front in `EVAL_PROTOCOL.md`).

**3. Then what is your non-circular result?**
In NHANES 2009–2010, which has a second urine sample, 52.4 % (95 % CI 44.1–60.6; n = 360) of the engine's repeat-ACR orders were ≥ 30 mg/g again within 10 days. That is a second positive sample, not a diagnosis, which needs more than 3 months. About half of the repeat orders therefore come back normal; the README says so under "Who could be harmed".

**4. Can a stranger rerun it?**
Yes, with no keys: `pip install -r requirements-eval.txt && python3 eval/nhanes/fetch.py && python3 eval/nhanes/run.py`. Source files are pinned by SHA-256 (`eval/nhanes/MANIFEST.json`), there is no random step, and CI runs on every push. The protocol was committed and signed before the evaluation code (15 Nov 2026); later changes are dated amendments. Model outputs are recorded, so CI and the demo replay them without calling a model.

**5. How good is the AI note reader?**
Weak, and we report it. On real published Spanish case reports it found a finding in 3 of 98 notes that had one (3.1 %, CI 0.6–8.7) and read no creatinine/eGFR value in 94 notes; for urine albumin it found 5 of 21 and read the value in none of the 5. When it accepts something it can be wrong: 4 accepted and 1 wrong on 300 held-out CodiEsp cases; 25 accepted and 3 wrong on 300 LivingNER cases. Its role is limited by design: it can add a line or retire a test only after the code has checked the sentence, and a refusal or a Nephrology mention never retires anything. These case reports are hospital text, not primary-care notes.

**6. Who checked the clinical rules and the note-reading verdicts?**
The rules and thresholds were signed by Ahmed, a physician (MB BCh), on 13–14 Nov 2026, each with a KDIGO / PROT-AP ERC source or marked as a design decision (`rules/00_parametros.sql`). The review of real-text findings was by an AI agent, not a physician, and is labelled that way everywhere; the physician check of 20 verdicts is not yet done. The synthetic sets and labels were written by the same AI that wrote the rules, so they are not blind.

**7. Who could be harmed, and what is not built?**
Extra tests (about half of repeat orders return normal); false reassurance (not being on the list does not mean cleared); a rule error repeated across a whole list, which is why every rule has a test, every order shows its reason, and nothing happens without the doctor's signature. Not built: any connection to a real health record (FHIR R4 reader tested on synthetic bundles only, never checked with the HL7 validator), any use of real patient data, any Spanish-data evaluation (the evidence is US NHANES). Next step is a blind test by an independent family doctor on 200 synthetic charts.

## If asked "what does this function do?"
- `ejecutar.construir()`: loads schema, extract and rules into in-memory SQLite; the authorizer lets the extract only INSERT into data tables.
- `ejecutar._validar()`: refuses the extract if the reference date is missing, any date is not `YYYY-MM-DD`, a result is non-numeric text, or a row points to a missing row.
- `ejecutar.generar()`: turns the rows that are on the list into the doctor's screen data (reason, prepared order, note line, review date).
- `notas.verificar.verificar()`: takes the note, its date and the model's output; any failed check returns a row with `verificada = 0`, which has no effect.
