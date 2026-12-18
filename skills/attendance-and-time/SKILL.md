---
name: attendance-and-time
description: Answer attendance and timesheet questions from OrangeHRM. Use for punch in and punch out records, hours worked on a day or in a week, attendance summary for a team, whether someone is currently punched in, my timesheet, timesheet status (submitted, approved, rejected), hours logged per project or activity, and lists of projects and customers.
---

# Attendance and timesheets in OrangeHRM

Read the `hr-data` skill's rules first: identify the user with `rest_get_pim_myself`,
remember results are filtered by permission, and nothing here can punch in or out,
or edit, submit or approve a timesheet.

OrangeHRM keeps two separate records of working time. Pick the right one.

| The user asks about | Module | What it holds |
|---|---|---|
| Punch in, punch out, hours present, lateness | Attendance | Clock records with a punch-in and punch-out time |
| Hours on a project or task, weekly timesheet, its approval | Time | Timesheets with entries per project and activity |

The two are not reconciled by OrangeHRM. If the user compares them, show both figures
and say they come from different records.

## Attendance

**"What were my hours this week?" / "When did I punch in today?"**
`rest_get_attendance_records` for the signed-in user's own records in a date range.
`rest_get_attendance_records_latest` gives the most recent record, which shows
whether the user is punched in right now (a punch-in with no punch-out).

**"Show attendance for my team" / "Who was in on Monday?"**
`rest_get_attendance_employees_summary` with `date`, or `fromDate` and `toDate`,
returns total duration per employee. For one person's individual records use
`rest_get_attendance_employees_by_empNumber_records`.

- Punch times are stored with a time-zone offset. Report times in the zone recorded
  on the punch and name the zone when it is not obviously the user's own.
- A record with no punch-out is still open. Do not count it as a full day and do not
  estimate its length.
- No record for a day does not mean absent. The person may be on leave or it may be
  a holiday or a non-working day. Check with the `leave` skill before saying someone
  was absent.

## Timesheets

**"Show my timesheet"**
1. `rest_get_time_timesheets_default` for the current timesheet, or
   `rest_get_time_timesheets` to list the user's timesheets and pick by start date.
2. `rest_get_time_timesheets_by_timesheetId_entries` for its rows: project, activity
   and hours on each day.

**"Has my timesheet been approved?"**
The timesheet carries a status: not submitted, submitted, approved or rejected.
`rest_get_time_timesheets_by_timesheetId_action_logs` shows who did what and when,
with any comment.

**"Show a team member's timesheet"**
`rest_get_time_employees_by_empNumber_timesheets` lists that person's timesheets, and
`rest_get_time_employees_timesheets_by_timesheetId_entries` gives the entries.
`rest_get_time_employees_timesheets_list` lists timesheets across the employees the
user may see, which is the way to find ones waiting for approval.

**"How many hours went on project X?"**
Find the project with `rest_get_time_projects` (and customers with
`rest_get_time_customers`), then total the matching timesheet entries for the period.
Say which timesheets were included, and whether any are still unsubmitted, since
unsubmitted hours can change.

## Presenting the answer

- State the period covered and give durations in hours and minutes.
- Total only what the tools returned. If a week has missing days, list them as
  missing. Do not fill them in.
- For a team summary, remind the user it covers only the people they may see.
