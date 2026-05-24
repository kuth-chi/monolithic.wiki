# HR Working Hours + Holiday + Payroll Blueprint

## Objective

Provide an accurate and manageable HR operating model where:

- Employee check-in/check-out is validated against working calendar and policy.
- Leave conditions and holiday rules are reflected in payable time.
- Payroll is calculated from deterministic standard functions.
- HR System Administrator can configure working hours, day-off behavior, and holiday settings.
- Calendar overview shows workforce coverage (working, leave, day-off) by date.

---

## Current Gaps (as of 2026-05-24)

1. Attendance flow is event-based only.

- Check-in/check-out exists.
- No schedule/shift assignment linkage.
- No late/early/OT normalization pipeline.

1. Leave flow is approval-focused only.

- Request/approve/reject exists.
- No entitlement balance ledger.
- No hourly/half-day leave handling.

1. Payroll flow is status workflow only.

- Create/submit/approve/finalize exists.
- No policy-driven line-item calculation engine from attendance + leave + holiday.

1. Calendar intelligence is limited.

- No workforce coverage heatmap by date.
- No unified working/day-off/leave/holiday operational dashboard.

---

## Phase Plan

## Phase 1 — Foundation (now)

### Deliverables

1. HR Calendar Overview screen (operation app)

- Date selector.
- Workforce counts by date:
  - Active employees
  - Checked in
  - Checked out
  - On approved leave
  - Potential day off

1. HR Policy quick configuration (using existing business settings API)

- Default shift start
- Default shift end
- Late grace minutes
- Week start day
- Holiday country code
- Auto-import public holidays toggle

1. Route integration

- `/operation/hr/calendar-overview`
- Linked from HR dashboard quick actions.

### Notes

- Phase 1 uses existing APIs and surfaces actionable coverage now.
- Dedicated shift roster/day-off templates/public-holiday itemization are Phase 2+.

---

## Phase 2 — Policy Engine

### Data model additions

1. `ShiftTemplate`

- Type: fixed/flexible/rotating/split/overnight
- Start/end, break policy, grace, overtime thresholds

1. `ShiftAssignment` (effective-dated)

- Employee/team/location scoped

1. `WorkCalendarDay`

- Day type: Working / WeeklyOff / PublicHoliday / CompanyHoliday
- Scope: business/site/team

1. `CalendarOverride`

- Per-date override with reason and audit info

### Behavior

- Derive expected work minutes per employee/date from assignment + calendar.
- Resolve precedence:
  Approved Leave > Public Holiday > Company Holiday > Weekly Off > Working Day.

---

## Phase 3 — Leave Entitlement + Payroll Accuracy

### Data model additions (phase 3)

1. `LeaveEntitlementPolicy`

- Leave type, accrual rule, carry-forward, cap, paid/unpaid

1. `LeaveEntitlementLedger`

- Earned, used, adjusted, remaining

1. `AttendanceComputedFact`

- Per employee/date derived values:
  expected minutes, worked minutes, late minutes, OT minutes, payable buckets

1. `PayrollPolicyVersion`

- Snapshot of policy used by payroll run

1. `PayrollLineItem`

- Earning/deduction categories for audit and payslip transparency

### Payroll formula skeleton

- Regular Pay = Regular Hours × Base Rate
- OT Pay = OT1 Hours × OT1 Multiplier + OT2 Hours × OT2 Multiplier
- Holiday Pay = Holiday Hours × Holiday Multiplier
- Leave Deduction = Unpaid Leave Hours × Base Rate
- Gross = Regular + OT + Holiday + Allowances - Deductions

---

## Standard Calculation Functions

1. Worked minutes

- `worked = max(0, checkout - checkin - unpaidBreakMinutes)`

1. Late minutes

- `late = max(0, actualStart - scheduledStart - graceMinutes)`

1. Early leave minutes

- `early = max(0, scheduledEnd - actualEnd - graceMinutes)`

1. Overtime minutes

- `ot = max(0, worked - scheduledMinutes)`

1. Payable buckets

- Regular
- Overtime
- Holiday
- Paid Leave
- Unpaid Leave
- Absence Without Leave

---

## Admin UX Targets

1. HR > Calendar Overview

- Workforce coverage counts by date
- Day-level drilldown to employee list and exceptions

1. HR > Working Hours Policy

- Shift defaults and grace settings

1. HR > Day Off & Public Holiday

- Weekly off patterns
- Country/public holiday source and overrides

1. HR > Leave Rules

- Entitlement and conversion rules

1. HR > Payroll Rules

- OT multipliers, roundings, cut-off rules

---

## Audit + Compliance Requirements

1. Every manual attendance correction must include:

- editor, timestamp, reason, previous value, new value

1. Every payroll run must store:

- policy version ID
- data cutoff timestamp
- calculation hash/checksum (optional but recommended)

1. Every leave approval/rejection must store:

- reviewer, time, comment

---

## Risks and Mitigation

1. Risk: Incorrect payroll from mixed policy states

- Mitigation: versioned payroll policy snapshots + immutable run inputs

1. Risk: Date boundary errors (timezone/overnight shift)

- Mitigation: timezone-aware normalization and date ownership rules

1. Risk: Operational confusion during rollout

- Mitigation: release flags and phased enablement by business/site

---

## Acceptance Targets

1. HR administrator can configure working-hour and holiday defaults in app.
2. Calendar Overview shows daily workforce counts with refreshable data.
3. Attendance + leave signals are reflected in day-level coverage metrics.
4. Foundation architecture is ready for phase 2 shift/day-off engine and phase 3 payroll computation.
