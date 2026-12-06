# recruiting-pipeline

## Goal

Move candidates through a hiring pipeline (applied to hired) and report per stage. Our reference flow (`code/refflow.py`, stdlib sqlite) proves the records, allowed moves, numbers and export; the same rules carry over to the self-hosted app.

## Steps

1. Stages: applied, screen, interview, offer, hired, rejected; no skipping.
2. Score after the interview (0-10).
3. Report counts per stage each week.

## Edge cases

- Same person applying for two roles = two records (unique on email + role).

## Don'ts

- Don't keep rejected candidates' CVs longer than needed.

## Check

`lp pack check hr-and-people/recruiting-pipeline` runs outcome/checks.yaml.
