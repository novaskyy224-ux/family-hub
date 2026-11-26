# FamilyHub — Interaction Specification

**Version:** 1.0  
**Related documents:** `PRD.md`, `UX-SPEC.md`, `DESIGN-SYS.md`  
**Status:** Behavioral baseline for implementation.

## 1. Purpose

This document defines how users interact with FamilyHub and how the interface should respond. It complements the visual rules in `DESIGN-SYS.md` and the screen descriptions in `UX-SPEC.md`.

## 2. Global Interaction Rules

- Every actionable control must perform the action indicated by its label.
- Provide immediate feedback after a successful save, update, or delete.
- Disable or guard repeated submissions while a request is processing.
- Preserve entered form values when validation fails where practical.
- Explain errors in plain language and identify the next step.
- Confirm irreversible or destructive actions.
- Enforce permissions on the server, regardless of which controls are shown in the UI.
- Do not expose data from another family in client responses, search results, or URLs.

## 3. Authentication Interactions

### Registration
1. User fills required fields.
2. Client performs basic input checks.
3. Server validates the request and creates the account.
4. Password is securely hashed.
5. On success, user receives confirmation and proceeds to the next appropriate step.
6. On failure, show field-specific errors without losing valid input.

### Login
1. User enters email and password.
2. Submit action changes to a loading state.
3. Server authenticates the user.
4. On success, redirect to the appropriate family selection/dashboard.
5. On failure, show a generic authentication error without revealing sensitive account details.

### Logout
- Ask for confirmation only if unsaved work could be lost.
- End the authenticated session and return to the public/login page.

## 4. Family Workspace Interactions

### Create family
- Present a clear Create Family path.
- Validate required family details.
- On success, assign the creator the Owner role and open the new workspace.

### Join family
- Accept an invitation code or link.
- Explain invalid, expired, revoked, or already-used invitations clearly.
- Add the user only after server-side invitation validation.
- Do not allow a user to bypass invitation rules by editing request data.

### Switch family
- If multi-family membership is enabled, provide a visible workspace switcher.
- Clearly identify the active family.
- Reload all family-scoped data after switching.
- Never retain stale data from the previous workspace.

### Manage members
- Confirm role changes and member removal.
- Explain the effect of each role.
- Prevent invalid Owner transitions.
- Record sensitive membership changes where audit logging is implemented.

## 5. Dashboard Interactions

- Summary cards can navigate to their relevant module when a meaningful destination exists.
- Empty cards should explain how to add the first record.
- Upcoming bills and pending tasks should show clear status and due information.
- Financial summary must not appear to users without the required permission.
- Loading skeletons or a clear loading state should be used for delayed data.
- Partial loading failures should not silently display incorrect totals.

## 6. Calendar Interactions

### Create/edit event
- Open a dedicated form or dialog.
- Require a title and valid date.
- Validate start/end time relationships if both are used.
- Allow participants and visibility to be selected where supported.
- On save, update the calendar and show confirmation.

### Event visibility
- Display visibility in the event details when relevant.
- Do not reveal private event details through calendar summaries, search, notifications, or API responses to unauthorized users.
- If an event is inaccessible, do not expose its title or description.

### Delete event
- Ask for confirmation.
- Explain that deletion removes the event from the family calendar.
- Refresh the relevant calendar view after success.

## 7. Task Interactions

- Task form captures title, description, assignee, and due date.
- Show the assignee and current status in list/detail views.
- Allow status changes only to authorized users.
- Use clear status labels, such as To Do, In Progress, and Completed.
- Reflect status changes immediately after server confirmation.
- Prevent repeated clicks from creating duplicate tasks or status updates.

## 8. Finance Interactions

### Add income/expense
- User chooses transaction type before entering details.
- Amount must be positive and valid.
- Category, date, and description are captured as required by the form design.
- Show a reviewable summary before saving if the form is complex.
- After saving, refresh the transaction list and monthly totals.
- Respect finance visibility and edit/delete permissions.

### Edit/delete
- Confirm deletion and clearly identify the transaction being removed.
- Do not allow unauthorized users to infer hidden transactions through totals or error messages.
- Keep currency formatting consistent.

## 9. Bill Interactions

- Bill form captures name, amount, due date, and initial status.
- Upcoming, overdue, and paid states must be visually and textually distinct.
- When changing a bill to Paid, provide clear confirmation or a simple reversible action according to the final product decision.
- Due-date changes should update the upcoming/overdue grouping.
- Do not imply that FamilyHub paid the bill; it only tracks the status unless payment integration is explicitly added in a future scope.

## 10. Family Board Interactions

- Announcement creation uses a clear title/content form.
- Show author and publication date.
- Editing and deletion are available only to authorized users.
- Confirm deletion.
- Empty state should guide the first announcement.

## 11. Inventory Interactions

- Item creation captures name, quantity, unit, and optional minimum threshold.
- Quantity updates should be quick and easy to understand.
- When quantity is at or below the threshold, show a Low Stock label and add the item to a low-stock view.
- Shopping list actions should clearly distinguish adding, checking off, and removing an item.
- Validate that quantity is not an invalid negative value unless a specific adjustment workflow is designed.

## 12. Notification Interactions

- Notification list distinguishes read and unread states.
- Selecting a notification opens the relevant authorized destination.
- Mark-as-read updates the state and unread count.
- Notifications must be scoped to their intended recipient and family.
- Do not include sensitive finance or private-event details in notification previews unless the recipient has permission.

## 13. Form Behavior

- Use inline validation for field-specific issues.
- Validate again on the server.
- Required fields must be indicated clearly.
- Use suitable input types for dates, times, numbers, and email.
- Preserve form data after recoverable validation errors.
- Prevent accidental double submission.
- Show loading state while submitting.
- On success, close the form or navigate only after the server confirms success.

## 14. Loading, Empty, Error, and Success States

### Loading
- Indicate that content is being retrieved or an action is processing.
- Avoid presenting stale information as current.

### Empty
- Explain why the section is empty.
- Provide a relevant first action, such as Add Event or Add Task.

### Error
- Explain what failed in user-friendly language.
- Preserve user input when possible.
- Provide retry where appropriate.
- Never display stack traces, SQL errors, secrets, or internal implementation details.

### Success
- Confirm what was completed.
- Update the relevant screen state.
- Use a toast for brief confirmation, but keep important state visible in the page.

## 15. Destructive Actions

For deleting a family, member, event, task, transaction, bill, announcement, or inventory item:
- Require authorization.
- Use a confirmation dialog for destructive operations.
- State the target and consequence clearly.
- Provide Cancel as the safe default.
- After confirmation, show success or a clear error.
- Consider soft deletion for records that may need recovery or audit history.

## 16. Security-Critical Interaction Rules

- Treat every client-supplied family ID, record ID, role, and permission as untrusted.
- Re-check membership and permission on every server request.
- Scope all queries to the active family and authenticated user's membership.
- Prevent IDOR and cross-family access.
- Do not rely on hidden buttons as authorization.
- Avoid leaking private information through counts, notifications, autocomplete, or error messages.
