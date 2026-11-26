# FamilyHub — UX Specification

**Version:** 1.0  
**Related document:** `PRD.md`  
**Status:** Initial UX baseline; requires user validation.

## 1. UX Direction

FamilyHub should feel modern, minimal, professional, friendly, and easy to use for family members of different ages and technical abilities.

The experience should reduce the effort required to answer common questions:
- What is happening today?
- What tasks are still pending?
- Which bills are due soon?
- How much has the household spent this month?
- What information has the family shared?
- Which household items need restocking?

## 2. UX Principles

1. **Simplicity:** Prioritize the most common actions and avoid unnecessary steps.
2. **Consistency:** Use the same patterns for navigation, forms, status labels, and feedback.
3. **Visibility:** Show important status and upcoming responsibilities clearly.
4. **Feedback:** Confirm successful actions and explain errors in plain language.
5. **Accessibility:** Use readable text, sufficient contrast, semantic labels, and keyboard support.
6. **Error prevention:** Confirm destructive actions and validate forms before submission.
7. **Privacy:** Make visibility and sharing understandable.
8. **Responsive behavior:** Keep core workflows usable on small screens.

## 3. Target Users and Working Personas

These are preliminary hypotheses, not validated research personas.

### Persona A — Parent / Financial Coordinator
- **Needs:** Record expenses, review monthly totals, track bills.
- **Potential frustration:** Expenses and due dates are scattered across notes and chats.
- **UX implication:** Make transaction entry short; show clear totals and upcoming bills.

### Persona B — Parent / Household Coordinator
- **Needs:** Coordinate family schedules, chores, and household stock.
- **Potential frustration:** Has to remind family members repeatedly.
- **UX implication:** Make task ownership, deadlines, and low-stock items visible.

### Persona C — University Student
- **Needs:** Check family activities and assigned tasks while managing personal activities.
- **Potential frustration:** Important updates are buried in message conversations.
- **UX implication:** Provide a clear daily overview and notification center.

### Persona D — School-age Child
- **Needs:** Understand upcoming activities and simple assigned tasks.
- **Potential frustration:** Complex screens and unfamiliar terminology.
- **UX implication:** Use plain labels, clear status, and a simple mobile layout.

## 4. Information Architecture

Primary navigation:

- Dashboard
- Family
  - Members
  - Invitations
- Activities
  - Calendar
  - Tasks
- Household
  - Finance
  - Bills
  - Inventory
- Family Board
- Notifications
- Settings
  - Profile
  - Family Settings
  - Roles & Permissions
  - Security

Navigation items must be shown or hidden according to permissions, but backend authorization remains mandatory.

## 5. Core User Flows

### Flow A — First-time user
1. Visitor opens the landing page.
2. Visitor selects Register or Login.
3. User creates an account or signs in.
4. User chooses to create a family workspace or join an existing one.
5. If creating, user enters basic family details and becomes Owner.
6. If joining, user enters a valid invitation code/link.
7. User lands on the family dashboard.

### Flow B — Invite a family member
1. Owner/Admin opens Family → Members or Invitations.
2. Selects Invite Member.
3. System creates an invitation with defined validity.
4. Owner/Admin shares the invitation.
5. Invitee signs in or registers.
6. Invitee accepts the invitation.
7. System adds the member with the assigned role.

### Flow C — Create a family event
1. Member opens Calendar.
2. Selects Add Event.
3. Enters title, date, time, description, and participants as applicable.
4. Chooses visibility if available.
5. Saves the event.
6. System displays confirmation and the event in the calendar.

### Flow D — Create and complete a task
1. Member opens Tasks.
2. Selects Add Task.
3. Enters task title, description, assignee, and due date.
4. Saves the task.
5. Assignee sees the task in their task list.
6. Assignee updates its status.
7. System reflects the updated status.

### Flow E — Record a transaction
1. Authorized member opens Finance.
2. Selects Add Income or Add Expense.
3. Enters amount, category, date, and description.
4. Reviews and saves.
5. System updates transaction history and monthly summary.
6. Visibility follows family settings and role permissions.

### Flow F — Track a bill
1. Authorized member opens Bills.
2. Selects Add Bill.
3. Enters bill name, amount, and due date.
4. Saves the bill.
5. Bill appears in the upcoming/overdue list.
6. Authorized member updates status when paid.

### Flow G — Update inventory
1. Member opens Inventory.
2. Adds an item or selects an existing item.
3. Updates quantity and unit.
4. System compares quantity with minimum-stock threshold.
5. Low-stock items are highlighted and can be added to the shopping list.

## 6. Screen Specifications

### 6.1 Landing page
Purpose: Explain FamilyHub and guide visitors to register or log in.
- Product name and concise value proposition.
- Short explanation of family workspace benefits.
- Primary Register action and secondary Login action.
- Responsive layout.

### 6.2 Registration
Purpose: Create an individual account.
- Name, email, password, password confirmation.
- Clear validation messages.
- Link to Login.
- Terms/privacy links if applicable.

### 6.3 Login
Purpose: Authenticate an existing user.
- Email and password.
- Password visibility control.
- Forgot password link.
- Clear invalid-credential feedback.

### 6.4 Family setup
Purpose: Create or join a family.
- Two clear paths: Create a Family or Join a Family.
- Creation form with basic family name/details.
- Join form with invitation code.
- Explain the Owner role for a newly created family.

### 6.5 Dashboard
Purpose: Provide a quick household overview.
- Today's activities.
- Pending tasks.
- Monthly income/expense summary, subject to permissions.
- Upcoming bills.
- Recent announcements.
- Low-stock items.
- Empty states when no data exists.

### 6.6 Calendar
Purpose: View and manage family events.
- Calendar/list view.
- Clear date navigation.
- Add Event action.
- Event detail with time, participants, and visibility.
- Edit/delete actions only when permitted.

### 6.7 Tasks
Purpose: Track household responsibilities.
- Task list with status and assignee.
- Due date and priority if priority is adopted.
- Filters for status and assignee.
- Add, edit, and status-update actions.
- Empty state for no tasks.

### 6.8 Finance
Purpose: Record and review household transactions.
- Income and expense totals.
- Monthly summary.
- Transaction list with date, category, amount, and description.
- Add Income and Add Expense actions.
- Respect financial visibility settings.

### 6.9 Bills
Purpose: Avoid missed household payments.
- Upcoming, overdue, and paid states.
- Bill name, amount, and due date.
- Add Bill action.
- Status update action with confirmation where appropriate.

### 6.10 Family Board
Purpose: Share important family announcements.
- Announcement feed.
- Author and publication date.
- Create/edit/delete controls according to permission.
- Empty state when no announcements exist.

### 6.11 Inventory
Purpose: Monitor household supplies.
- Item name, quantity, unit, and minimum stock.
- Low-stock indicator.
- Quantity update action.
- Shopping list view.

### 6.12 Members
Purpose: Help users understand who belongs to the workspace.
- Member name and role.
- Invitation management for Owner/Admin.
- Role changes and removal actions protected by confirmation and authorization.

### 6.13 Settings
Purpose: Manage account and family preferences.
- Profile settings.
- Family workspace settings.
- Role and permission information.
- Security settings.
- Clear separation between personal and family settings.

## 7. Responsive Behavior

### Desktop
- Persistent sidebar navigation.
- Top bar for active family, notifications, and profile.
- Dashboard cards arranged in a readable grid.
- Tables and calendar may use wider layouts.

### Tablet
- Collapsible navigation.
- Reduced dashboard columns.
- Forms remain comfortably readable.

### Mobile
- Compact navigation or bottom navigation.
- Single-column content.
- Stacked cards and forms.
- Touch-friendly controls.
- Avoid horizontal scrolling for core workflows.
- Keep primary actions easy to reach.

## 8. Content and Language

- Use simple, familiar Indonesian labels for the initial Indonesian audience.
- Avoid technical jargon in user-facing messages.
- Use consistent terms for Owner, Admin, Member, event, task, transaction, bill, and inventory item.
- Amounts should use an appropriate local currency format for the selected locale.
- Dates and times should be displayed in the user's local timezone.

## 9. Accessibility and Usability

- Maintain readable contrast.
- Do not communicate status by color alone; pair color with text or an icon.
- Use visible focus states.
- Ensure keyboard access to interactive controls.
- Associate form labels with inputs.
- Provide useful validation text near the relevant field.
- Support text resizing and responsive reflow.
- Use sufficiently large touch targets.
- Provide loading, empty, success, and error states.

## 10. Validation Plan

Validate the UX with members of at least one small family before broad implementation decisions are frozen.

Suggested activities:
- Ask participants how they currently coordinate schedules, expenses, tasks, bills, and household stock.
- Test whether users understand the Create Family and Join Family choices.
- Ask participants to create an event, complete a task, and record a transaction.
- Observe whether users understand privacy and financial visibility.
- Record confusion, completion, errors, and participant feedback.

Do not treat the preliminary personas or assumed workflows as confirmed until they have been tested.
