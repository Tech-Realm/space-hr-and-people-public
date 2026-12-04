# Evidence: employee-directory

Recorded by `lp pack check` in the TechRealm sandbox (lp 1.0.7). Re-run it yourself: `logicpacks pack check employee-directory`.

## Checks

```yaml
checks:
  - {"name": "reference-flow", "run": "python3 code/refflow.py scenario code/schema.json outcome/fixtures/scenario.json --out outcome/out", "expect_stdout": "FLOW OK"}
  - {"name": "export-readable", "run": "python3 -c \"import glob,os;fs=glob.glob('outcome/out/*.csv')+glob.glob('outcome/out/*.json');assert fs and all(os.path.getsize(f)>20 for f in fs);print('EXPORTS',len(fs))\"", "expect_regex": "EXPORTS [1-9]"}
rubric:
  - "The outcome works for a real user: Keep an employee directory: add people, block duplicate emails, mark leavers, count by department, export"
```

## Version 1.0.0: 8 of 8 recorded runs passed

| when | route | inputs | env | result | secs |
|---|---|---|---|---|---|
| 2026-12-04T00:29:49 | stdlib-reference | default | darwin-a8f040c2 | PASS | 0.11 |
| 2026-12-04T10:13:24 | stdlib-reference | default | darwin-a8f040c2 | PASS | 0.16 |
| 2026-12-04T17:59:05 | stdlib-reference | default | darwin-a8f040c2 | PASS | 0.55 |
| 2026-12-04T17:59:06 | stdlib-reference | default | darwin-a8f040c2 | PASS | 0.27 |
| 2026-12-04T17:59:06 | stdlib-reference | default | darwin-a8f040c2 | PASS | 0.35 |
| 2026-12-04T18:11:08 | stdlib-reference | default | darwin-a8f040c2 | PASS | 0.44 |
| 2026-12-04T18:11:08 | stdlib-reference | default | darwin-a8f040c2 | PASS | 0.44 |
| 2026-12-04T18:11:08 | stdlib-reference | default | darwin-a8f040c2 | PASS | 0.48 |

## Inputs (fixtures)

- `outcome/fixtures/scenario.json`

