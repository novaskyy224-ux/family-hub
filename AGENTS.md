# AGENTS.md — FamilyHub Development Guidelines

This file provides working instructions for AI coding agents and human contributors working on FamilyHub.

## 1. Product Context

FamilyHub is a multi-family household coordination platform. Each family has a private workspace. Every person uses an individual account and accesses family data according to membership and role.

The product's initial scope is defined in:
- `PRD.md` — product vision, scope, requirements, rules, and technical direction.
- `UX-SPEC.md` — user experience, information architecture, flows, and screen expectations.
- `DESIGN-SYS.md` — visual tokens and reusable UI guidance.
- `INTERACTION.md` — behavior, feedback, form, and security-critical interaction rules.
- `ACCEPTANCE.md` — acceptance criteria and test expectations.

Read the relevant documents before implementing or changing a feature. If documents conflict, do not silently choose one: identify the conflict and ask for a decision or propose a documented resolution.

## 2. Fixed Product Decisions

- Product name: **FamilyHub**.
- Product model: **Multi-family platform** with separate family workspaces.
- Design direction: **Modern, minimal, professional, and easy to use for all ages**.
- Initial client: responsive web application.
- Proposed stack: Laravel/PHP, MySQL, Blade, Tailwind CSS, and JavaScript/Alpine.js where useful.
- Architecture: modular monolith for the MVP.
- Future mobile direction: Flutter consuming an API; do not build the mobile app unless explicitly requested.
- MVP must not silently expand into real bank integration, automated payments, chat, AI features, barcode scanning, or other deferred features.

## 3. Core Engineering Rules

1. Keep implementation aligned with the six specification documents.
2. Prefer simple, maintainable solutions over unnecessary abstractions.
3. Use Laravel conventions and framework security features.
4. Keep controllers focused; use Form Requests, Policies, Services, or equivalent structures when they improve clarity.
5. Validate all untrusted input on the server.
6. Enforce authorization on the server for every protected operation.
7. Use database foreign keys and appropriate indexes.
8. Use migrations for schema changes; do not rely on manual-only database edits.
9. Use fixed-precision decimal storage for monetary values.
10. Keep secrets in environment variables and never commit `.env`.
11. Do not commit credentials, private invitation tokens, or production data.
12. Add or update tests when behavior changes.
13. Avoid breaking existing working features without a documented reason.
14. Keep naming consistent and code readable.
15. Do not claim a feature is complete unless it has been implemented and tested.

## 4. Mandatory Family Data Isolation

This is a critical product requirement.

- Every family-owned record must be associated with `family_id`.
- Every read, create, update, and delete must verify that the authenticated user belongs to the relevant family and has the required permission.
- Never trust a `family_id`, `user_id`, `role`, or record ID supplied by the client.
- Scope database queries to the authenticated user's authorized family membership.
- Prevent IDOR by checking ownership/membership and permission on every request.
- Do not rely on hiding buttons or navigation links as a security mechanism.
- Do not expose private event details, restricted finance data, or another user's notifications through API responses, counts, search, or error messages.
- Add tests that attempt to access another family's records by manipulating IDs.

## 5. Roles and Permissions

Initial roles:
- **Owner:** Owns and manages the family workspace.
- **Admin:** Performs delegated administrative operations.
- **Member:** Uses permitted family features.

Do not assume all roles can perform all actions. Centralize permission checks using Laravel Policies/Gates or a consistent authorization layer. If a permission is unclear in the specification, flag it rather than inventing a broad permission.

## 6. Suggested Project Structure

Adapt to the actual Laravel version and repository, but keep responsibilities organized.

```text
app/
  Http/
    Controllers/
      Auth/
      Family/
      Dashboard/
      Calendar/
      Tasks/
      Finance/
      Bills/
      Announcements/
      Inventory/
      Notifications/
    Requests/
  Models/
  Policies/
  Services/
resources/
  views/
    layouts/
    components/
    auth/
    family/
    dashboard/
    calendar/
    tasks/
    finance/
    bills/
    announcements/
    inventory/
    notifications/
  css/
  js/
database/
  migrations/
  seeders/
  factories/
routes/
  web.php
  api.php
tests/
  Feature/
  Unit/
```

Do not create empty folders or abstractions without a current need.

## 7. Database Guidance

Expected core entities:
- users
- families
- family_members
- family_invitations
- events
- tasks
- transactions
- bills
- announcements
- inventory_items
- shopping_lists
- notifications

Guidelines:
- Use foreign keys and indexes.
- Add `family_id` to family-owned data.
- Use `created_by` and `assigned_to` where appropriate.
- Add timestamps.
- Use appropriate delete behavior; consider soft deletes for records requiring recovery/audit history.
- Store money using `DECIMAL`, not floating-point types.
- Define timezone handling consistently.
- Avoid storing redundant derived values unless there is a clear reason.

Before changing schema, inspect existing migrations and models. Do not overwrite or delete data as a shortcut.

## 8. UI Implementation Guidance

- Follow `DESIGN-SYS.md` for colors, typography, spacing, components, and responsive behavior.
- Follow `UX-SPEC.md` for page purpose, content hierarchy, and flows.
- Follow `INTERACTION.md` for behavior and feedback.
- Use reusable Blade components for repeated buttons, fields, cards, badges, dialogs, and navigation.
- Use semantic HTML and accessible labels.
- Provide loading, empty, error, and success states.
- Do not use color alone to communicate status.
- Test small mobile widths as well as desktop.
- Avoid adding decorative UI that makes core tasks harder.

## 9. Implementation Workflow

For each task:
1. Read the relevant specification sections.
2. Inspect the current repository and existing implementation.
3. State the intended change briefly before making broad modifications.
4. Implement the smallest complete slice.
5. Add/update migrations, validation, authorization, and tests as needed.
6. Run relevant automated tests and static checks.
7. Inspect the changed pages at mobile and desktop widths when UI is affected.
8. Review `git diff` for accidental changes, secrets, and unrelated edits.
9. Summarize files changed, behavior implemented, tests run, and known gaps.
10. Do not commit or push unless explicitly instructed by the user.

## 10. Testing Expectations

At minimum, test:
- Authentication and session behavior.
- Family creation and invitation acceptance.
- Owner/Admin/Member permissions.
- Cross-family read/write denial.
- Private event visibility.
- Financial visibility.
- Task assignment and status changes.
- Transaction totals and amount validation.
- Bill status and due-date behavior.
- Inventory threshold behavior.
- Notification recipient isolation.
- Responsive behavior for changed screens.

Prefer feature tests for authorization and workflows. Unit tests can cover calculations and isolated business rules.

## 11. Git and Repository Hygiene

- Use meaningful commit messages when asked to commit.
- Keep `.env`, credentials, local database dumps, and user data out of Git.
- Do not force-push or rewrite shared history without explicit approval.
- Do not change the repository's remote or account configuration without permission.
- Keep changes focused and review the diff before committing.

## 12. Handling Ambiguity

When a requirement is incomplete or contradictory:
- Do not fabricate a product rule.
- Identify the exact ambiguity.
- Explain the impact on implementation.
- Offer a minimal recommendation grounded in the current PRD.
- Wait for approval when the decision changes scope, privacy, permissions, or data structure.

## 13. Definition of Done

A task is complete only when:
- The requested behavior is implemented.
- Validation and authorization are enforced.
- Relevant tests pass or remaining test gaps are disclosed.
- UI follows the shared design and interaction guidance.
- No known cross-family data exposure is introduced.
- The final report accurately states what changed and what remains incomplete.
