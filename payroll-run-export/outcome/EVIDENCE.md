# Evidence: payroll-run-export

Recorded by `lp pack check` in the TechRealm sandbox (lp 1.0.7). Re-run it yourself: `logicpacks pack check payroll-run-export`.

## Checks

```yaml
checks:
  - {"name": "reference-flow", "run": "python3 code/refflow.py scenario code/schema.json outcome/fixtures/scenario.json --out outcome/out", "expect_stdout": "FLOW OK"}
  - {"name": "export-readable", "run": "python3 -c \"import glob,os;fs=glob.glob('outcome/out/*.csv')+glob.glob('outcome/out/*.json');assert fs and all(os.path.getsize(f)>20 for f in fs);print('EXPORTS',len(fs))\"", "expect_regex": "EXPORTS [1-9]"}
rubric:
  - "The outcome works for a real user: Run a monthly payroll sheet where every net pay adds up, approve it and export it"
```

## Version 1.0.0: 8 of 8 recorded runs passed

| when | route | inputs | env | result | secs |
|---|---|---|---|---|---|
| 2026-12-04T00:29:50 | stdlib-reference | default | darwin-a8f040c2 | PASS | 0.11 |
| 2026-12-04T10:13:26 | stdlib-reference | default | darwin-a8f040c2 | PASS | 0.25 |
| 2026-12-04T17:59:08 | stdlib-reference | default | darwin-a8f040c2 | PASS | 0.34 |
| 2026-12-04T17:59:08 | stdlib-reference | default | darwin-a8f040c2 | PASS | 0.26 |
| 2026-12-04T17:59:08 | stdlib-reference | default | darwin-a8f040c2 | PASS | 0.27 |
| 2026-12-04T18:11:10 | stdlib-reference | default | darwin-a8f040c2 | PASS | 0.51 |
| 2026-12-04T18:11:11 | stdlib-reference | default | darwin-a8f040c2 | PASS | 0.39 |
| 2026-12-04T18:11:11 | stdlib-reference | default | darwin-a8f040c2 | PASS | 0.17 |

## Inputs (fixtures)

- `outcome/fixtures/scenario.json`

