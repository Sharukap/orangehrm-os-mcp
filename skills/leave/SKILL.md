---
name: leave
description: Answer leave and time-off questions from OrangeHRM. Use for leave balance, remaining or used days, vacation or sick leave entitlement, my leave requests and their status, pending requests waiting for approval, who is on leave or out of office on a date, team leave calendar, public holidays, and the leave period or working week.
---

# Leave in OrangeHRM

Read the `hr-data` skill's rules first: identify the user with `rest_get_pim_myself`,
remember results are filtered by permission, and nothing here can apply for, approve
or cancel leave.

## Concepts

- **Leave period.** Entitlements and balances belong to a leave period, usually a
  year. `rest_get_leave_leave_period` gives the current one. Use its start and end
  dates when the user does not name a range.
- **Leave type.** Annual, sick and so on, each with an ID from
  `rest_get_leave_leave_types`. `rest_get_leave_leave_types_eligible` lists the types
  the signed-in user can take.
- **Balance.** Entitled days minus used, scheduled and pending days. Report the parts
  as well as the remaining figure when the tool returns them.
- **Request status codes.** `-1` rejected, `0` cancelled, `1` pending approval,
  `2` approved (scheduled), `3` taken.
- **Working days.** A request's length depends on the working week
  (`rest_get_leave_workweek`) and holidays (`rest_get_leave_holidays`).

## Common questions

**"How much leave do I have left?"**
1. `rest_get_pim_myself` for the `empNumber`.
2. `rest_get_leave_employees_leave_balances` with that `empNumber`. Add `fromDate` and
   `toDate` only if the user asks about a specific period.
3. Give one line per leave type: entitled, used, pending, remaining.

For a single leave type, `rest_get_leave_leave_balance_leave_type_by_leaveTypeId`
returns the balance and its breakdown.

**"What leave have I taken or booked?"**
Use `rest_get_leave_leave_requests` for the user's own requests. Check its schema
for the required filters: it expects a date range and a leave type, so call it once
per leave type when the user wants everything. `statuses` takes one status code.
Open one request with `rest_get_leave_leave_requests_by_leaveRequestId`, and its
day-by-day lines with `rest_get_leave_leave_requests_by_leaveRequestId_leaves`.

**"Who is on leave next week?" / "Is anyone in my team off on Friday?"**
Use `rest_get_leave_employees_leave_requests` with `fromDate` and `toDate`.
`statuses` takes one code per call, so call it for `2` and again for `3` to get
confirmed absences. Call it for `1` only if the user wants requests that are still
pending, and label them as unconfirmed. Narrow with
`subunitId` or `empNumber` when asked about a department or a person.

This list contains only employees the user may see. For a supervisor that is their
subordinates. Say so, for example "among the people you supervise".

**"Which requests are waiting for my approval?"**
`rest_get_leave_employees_leave_requests` with `statuses` of `1`. Show employee, leave
type, dates and number of days. Approval itself happens in OrangeHRM under Leave.

**"When are the public holidays?"**
`rest_get_leave_holidays` with `fromDate` and `toDate`. Note whether each is a full
or half day and whether it recurs every year.

**"What is someone's entitlement?"**
`rest_get_leave_employees_by_empNumber_leave_entitlements` lists what was granted and
for which period.

## Presenting the answer

- State the date range or leave period the figures cover.
- Give days as the tool reports them. Do not convert to hours or round.
- When a balance looks wrong to the user, show the entitlement, the taken days and
  the pending days so they can see where the figure comes from. Do not speculate
  about HR policy.
