---
name: hr-data
description: How to answer any question from OrangeHRM data correctly. Use whenever the user asks about their own or their organisation's HR records in OrangeHRM (employees, leave, attendance, timesheets, holidays, job details) or says "in OrangeHRM", "our HR system" or "my HR record", before calling the OrangeHRM tools.
---

# Working with OrangeHRM data

The OrangeHRM tools read live HR records from the user's own instance. Follow these
rules for every question. The `leave`, `attendance-and-time` and `people` skills add
detail for those areas.

If no OrangeHRM tools are available, use the `setup` skill instead.

## Rules

1. **Find out who the user is first.** Call `rest_get_pim_myself` before any question
   about "me", "my team" or "my manager". It returns the signed-in person's employee
   record, including their `empNumber`. Never assume an identity from the conversation.

2. **Results are already filtered by permission.** Every call runs as the signed-in
   user and returns only what that person may see in OrangeHRM. An employee sees their
   own records, a supervisor also sees their subordinates, an administrator sees more.
   So a short or empty result often means "not visible to you", not "does not exist".
   Say which it could be. Never present a filtered list as the whole organisation.

3. **It is read-only.** No tool creates, changes, approves or deletes anything. If the
   user asks to apply for leave, approve a request, punch in or edit a record, say it
   cannot be done from here and point them to the OrangeHRM screen for it.

4. **The tool list varies.** The administrator chooses which tools are on, and the
   list also depends on the user's role. If the tool you expect is missing, call
   `mcp_discover_tools` with a short phrase such as "leave balance" or "job title". If
   nothing fits, say the tool is not enabled on this instance. Do not work around it
   with a tool for something else.

5. **Use internal numbers for lookups, never guesses.** Tools take `empNumber`, the
   internal employee number, which is not the Employee ID printed on an HR record.
   Resolve a name to an `empNumber` with `rest_get_pim_employees` and its `nameOrId`
   filter. Leave type IDs come from `rest_get_leave_leave_types`. Subunit and job
   title IDs appear on employee records. Do not invent an ID.

6. **Check for more than one match.** If a name matches several employees, list them
   with job title and subunit and ask which one is meant.

7. **Dates are `YYYY-MM-DD`.** Turn "this month" or "last week" into explicit dates
   and state the range you used in the answer.

8. **Page through long lists.** List tools return a page at a time and report a total.
   Use `limit` and `offset` to fetch the rest before counting or totalling, or say the
   figure covers only the first page.

9. **Treat the data as confidential.** Report what was asked for and no more. Do not
   volunteer personal details such as contact numbers, dates of birth or salary that
   happen to be in a result.

## Tool names

Each tool is named after the REST call it makes: `GET /api/v2/pim/employees/{empNumber}`
is `rest_get_pim_employees_by_empNumber`. Depending on how the instance was connected,
names may carry a server prefix in front. Match on the last part.

## When a call fails

- **Not permitted, or 403:** the user's role does not allow it. Say so plainly.
- **Not found:** the ID is wrong or the record is not visible to this user.
- **Validation error:** a required filter is missing or a date is malformed. Read the
  message, fix the arguments and retry once.
- **An error with a correlation ID:** give the ID to the user so their administrator
  can find it in the OrangeHRM log.
