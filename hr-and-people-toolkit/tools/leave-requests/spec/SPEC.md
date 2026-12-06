# leave-requests

## Goal

Handle leave requests without overlaps and keep each person's balance right. Our reference flow (`code/refflow.py`, stdlib sqlite) proves the records, allowed moves, numbers and export; the same rules carry over to the self-hosted app.

## Steps

1. Request -> approved/rejected/cancelled; an approved leave can only be cancelled.
2. Overlapping requests for the same person are rejected (rejected/cancelled ones don't count).
3. Balance = yearly allowance - approved days (refflow `leave_balance`).
4. Export the month for payroll.

## Edge cases

- Half days: days = 0.5.
- Public holidays are not subtracted automatically; enter working days.

## Don'ts

- Don't put medical details in the request; 'sick' is enough.

## Check

`lp pack check hr-and-people/leave-requests` runs outcome/checks.yaml.
