# employee-directory

## Goal

Keep an employee directory: add people, block duplicate emails, mark leavers, count by department, export. Our reference flow (`code/refflow.py`, stdlib sqlite) proves the records, allowed moves, numbers and export; the same rules carry over to the self-hosted app.

## Steps

1. Fields: name, work email (unique), department, role, manager, start date, status active/leaver.
2. Run the scenario; then load the same CSV into Frappe HR (Data Import) or Horilla if the team needs the full app.

## Edge cases

- Rehires: move leaver -> active, keep the same record.
- Departments are a fixed list; change the schema, not free text.

## Don'ts

- Don't store CNIC/passport numbers, salaries or home addresses in the directory.
- Don't export the directory outside the company.

## Check

`lp pack check hr-and-people/employee-directory` runs outcome/checks.yaml.
