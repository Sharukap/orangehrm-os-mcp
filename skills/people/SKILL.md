---
name: people
description: Look up employees and reporting lines in OrangeHRM. Use to find an employee by name or employee ID, see someone's job title, department, employment status, location or contact details, find who someone reports to or who reports to them, list my direct reports or my team, count employees, and read my own HR record.
---

# People in OrangeHRM

Read the `hr-data` skill's rules first: identify the user with `rest_get_pim_myself`,
remember results are filtered by permission, and nothing here can edit a record.

Employee records live in the PIM module.

## Two different employee identifiers

| Field | What it is | Where it is used |
|---|---|---|
| `empNumber` | Internal number | Every tool argument that identifies a person |
| `employeeId` | The ID the organisation prints on HR records | What the user knows and says |

Always resolve to an `empNumber` before calling a per-employee tool.

## Common questions

**"Who is Priya?" / "Find employee 0042"**
`rest_get_pim_employees` with `nameOrId`. It returns name, employee ID, job title,
subunit, employment status and supervisor. If several people match, list them and
ask which one. Past employees are left out unless `includeEmployees` asks for them.

**"What is my job title, department or start date?"**
`rest_get_pim_myself`, then `rest_get_pim_employees_by_empNumber_job_details` for
joined date, job title, employment status, subunit and location.

**"Who do I report to?" / "Who is Sam's manager?"**
`rest_get_pim_employees_by_empNumber_supervisors`. An employee can have more than one
supervisor, each with a reporting method such as direct or indirect. List them all.

**"Who are my direct reports?" / "Show my team"**
`rest_get_pim_employees_by_empNumber_subordinates` with the user's own `empNumber`.
"My team" is ambiguous: it can mean direct reports or everyone in the same subunit.
If it matters to the answer, say which one you used.

**"How many people work in Engineering?"**
Take the subunit's ID from the record of any employee in it, then call
`rest_get_pim_employees` with `subunitId`, or `rest_get_pim_employees_count`. Remember the count covers only employees the user may
see, so for anyone but an administrator it is not the headcount of the organisation.

**"How do I contact someone?"**
`rest_get_pim_employee_by_empNumber_contact_details`. Give work contact details.
Share personal phone numbers or a home address only when the user asked for them
specifically.

## Sensitive records

Salary, immigration documents, dependents, emergency contacts and attachments are
marked highly sensitive in OrangeHRM, and their tools ship switched off. If such a
tool is not available, say the administrator has not enabled it. If it is available,
return only the specific item asked for.

## Presenting the answer

- Give the full name, job title and subunit so the person is unambiguous.
- Show the employee ID the user would recognise. Leave the internal `empNumber` out
  of the answer.
