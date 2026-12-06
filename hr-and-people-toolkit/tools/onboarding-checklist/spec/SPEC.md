# onboarding-checklist

## Goal

Onboard a new hire with a checklist (HR, IT, manager, employee) and see progress. Our reference flow (`code/refflow.py`, stdlib sqlite) proves the records, allowed moves, numbers and export; the same rules carry over to the self-hosted app.

## Steps

1. Create the standard items for each hire: contract, laptop and accounts, first-week plan and buddy, handbook and security policy.
2. Owners tick items done; progress = done/total per hire.
3. Offboarding = the same flow in reverse (accounts off, hardware back).

## Edge cases

- Remote hires: laptop shipping can take a week; set the due date early.

## Don'ts

- Don't share passwords in the checklist; use the vault.

## Check

`lp pack check hr-and-people/onboarding-checklist` runs outcome/checks.yaml.
