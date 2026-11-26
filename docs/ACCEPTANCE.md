# FamilyHub — Acceptance Criteria and Test Plan

**Version:** 1.0  
**Related documents:** `PRD.md`, `UX-SPEC.md`, `INTERACTION.md`  
**Status:** Initial acceptance baseline; update as requirements are validated.

## 1. Purpose

This document defines observable conditions for accepting the FamilyHub MVP. A feature is not accepted solely because its screen exists; its expected behavior, permission rules, and data handling must work.

## 2. Definition of Done

A feature is considered done when:
- Its stated requirement is implemented.
- Server-side validation is present.
- Server-side authorization is enforced.
- Relevant success, loading, empty, and error states exist.
- Responsive behavior is checked.
- Relevant automated or documented manual tests pass.
- No critical cross-family data exposure is present.
- Changes are reviewed and documented.

## 3. Acceptance Criteria by Module

### Authentication
- [ ] A visitor can register with valid required information.
- [ ] Invalid registration data produces clear validation messages.
- [ ] A registered user can log in with valid credentials.
- [ ] Invalid credentials do not reveal sensitive account details.
- [ ] A user can log out.
- [ ] Passwords are not stored in plaintext.
- [ ] Password reset flow works if enabled in the release.

### Family workspace
- [ ] An authenticated user can create a family.
- [ ] The creator is assigned Owner.
- [ ] An authorized Owner/Admin can issue an invitation.
- [ ] A valid invitee can join the correct family.
- [ ] Invalid, expired, or revoked invitations are rejected.
- [ ] A non-member cannot access the family's records.
- [ ] Role permissions are enforced by the backend.
- [ ] Family A users cannot access Family B data by changing URL or request IDs.

### Dashboard
- [ ] Dashboard shows today's activities when present.
- [ ] Dashboard shows pending tasks when present.
- [ ] Finance summary is shown only to users with permission.
- [ ] Upcoming bills are displayed correctly.
- [ ] Announcements and low-stock items appear when available.
- [ ] Empty states are useful and do not look like application errors.

### Calendar
- [ ] An authorized user can create an event.
- [ ] Events appear on the correct date and time.
- [ ] Authorized users can edit and delete permitted events.
- [ ] Invalid dates/times are rejected.
- [ ] Private event details are not visible to unauthorized users.
- [ ] Calendar remains usable on mobile.

### Tasks
- [ ] An authorized user can create a task.
- [ ] A task can be assigned to a family member.
- [ ] Due date and status are displayed correctly.
- [ ] Authorized users can update status.
- [ ] Unauthorized users cannot modify tasks.
- [ ] Duplicate submissions do not create duplicate tasks.

### Finance
- [ ] An authorized user can record income and expenses.
- [ ] Invalid or non-positive amounts are rejected according to the final validation rule.
- [ ] Transactions appear in history with correct date, category, and amount.
- [ ] Monthly totals are calculated correctly.
- [ ] Edit/delete operations respect permissions.
- [ ] Financial visibility settings are enforced in both UI and API responses.

### Bills
- [ ] An authorized user can create a bill with amount and due date.
- [ ] Upcoming, overdue, and paid states are calculated/displayed correctly.
- [ ] Authorized users can update payment status.
- [ ] Unauthorized users cannot modify bills.
- [ ] The UI makes clear that the app tracks bills and does not make payments.

### Family Board
- [ ] An authorized user can publish an announcement.
- [ ] Family members with access can view it.
- [ ] Edit/delete operations respect permissions.
- [ ] Empty state is displayed when there are no announcements.

### Inventory
- [ ] An authorized user can create an inventory item.
- [ ] Quantity and unit are saved correctly.
- [ ] Low-stock status is triggered at or below the configured threshold.
- [ ] Quantity updates are reflected correctly.
- [ ] Shopping list items can be added and updated.

### Notifications
- [ ] A user can view notifications addressed to them.
- [ ] A user can mark a notification as read.
- [ ] Unread count updates correctly.
- [ ] Users cannot view another user's notifications.
- [ ] Notification previews do not disclose unauthorized private information.

## 4. Authorization and Data Isolation Test Matrix

Test at minimum with:
- Owner in Family A.
- Admin in Family A.
- Member in Family A.
- A user who is not a member of Family A.
- A member of a separate Family B.

Required checks:
- [ ] Owner can perform permitted workspace administration.
- [ ] Admin can perform only delegated actions.
- [ ] Member can perform only member-level actions.
- [ ] Non-member cannot read or modify Family A records.
- [ ] Family B member cannot read or modify Family A records.
- [ ] Changing record IDs or family IDs in requests does not bypass authorization.
- [ ] Private events are not disclosed.
- [ ] Finance records and summaries follow visibility permissions.
- [ ] Notification records are recipient-scoped.

## 5. Nonfunctional Test Plan

### Usability
- Ask representative family members to complete core tasks without step-by-step coaching.
- Observe whether labels and role distinctions are understood.
- Record task completion, errors, and points of confusion.

### Responsive behavior
Test at approximately:
- 360 px mobile.
- 390–430 px mobile.
- 768 px tablet.
- 1024 px and wider desktop.

Check:
- No unintended horizontal overflow.
- Forms and dialogs fit the viewport.
- Navigation remains understandable.
- Primary actions remain reachable.

### Performance
- Measure key page load times under a normal network.
- Use the under-3-second main-page target as an initial benchmark.
- Record test conditions; do not claim performance based on an unmeasured assumption.

### Security
- Verify password hashing.
- Verify CSRF protection for state-changing web requests.
- Verify server-side validation and authorization.
- Verify rate limiting for sensitive endpoints.
- Check for IDOR and cross-family data access.
- Ensure secrets and environment files are not committed.

## 6. Pilot Evaluation Metrics

Initial experimental targets:
- 4–5 registered family members in a pilot.
- At least 3 weekly active members.
- At least 5 calendar entries during the pilot.
- At least 80% of test tasks completed.
- At least 80% of selected household transactions recorded.
- All selected test bills entered.
- At least 2 weeks of pilot use.

Use these as evaluation prompts, not universal success thresholds. Review and adjust them based on actual pilot evidence.

## 7. Release Gate

The MVP may be considered ready for a small pilot when:
- Core authentication and family setup flows pass.
- Core calendar, task, finance, bill, board, and inventory flows pass.
- Role and family-isolation tests pass.
- No known critical authorization vulnerability remains.
- Responsive checks pass on target screen sizes.
- Users can understand the main workflows in a basic usability session.
- Backup and deployment configuration are prepared.

## 8. Known Validation Gaps

- Personas are hypotheses and need interviews.
- Financial visibility defaults need agreement with pilot families.
- Notification preferences need validation.
- Multi-family membership behavior for the first release needs a final decision.
- Usability and performance targets need real testing.
