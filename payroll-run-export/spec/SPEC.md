# payroll-run-export

## Goal

Run a monthly payroll sheet where every net pay adds up, approve it and export it. Our reference flow (`code/refflow.py`, stdlib sqlite) proves the records, allowed moves, numbers and export; the same rules carry over to the self-hosted app.

## Steps

1. One payslip per employee per period: gross, tax, deductions, net.
2. Every row must satisfy net = gross - tax - deductions (rejected otherwise).
3. draft -> approved -> paid; a draft can't jump to paid.
4. Export the period CSV for the bank upload.

## Edge cases

- Tax rules change each budget; tax is an input here, not computed.
- Mid-month joiners: prorate gross before entering.

## Don'ts

- Don't email payroll exports; share them through the vault or drive with access control.
- Fixtures use made-up people and amounts.

## Check

`lp pack check hr-and-people/payroll-run-export` runs outcome/checks.yaml.
