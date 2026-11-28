# FamilyHub – Technical Decisions

**Document Version:** 1.0  
**Project:** FamilyHub  
**Phase:** Week 1 – Day 2  
**Status:** Initial Technical Planning  
**Architecture:** Modular Monolith  
**Backend:** Laravel / PHP  
**Database:** MySQL

---

## 1. Overview

This document defines the initial technical direction and architectural decisions for FamilyHub.

Its purpose is to establish a consistent technical foundation before application implementation begins.

The decisions in this document are based on:

- FamilyHub Product Requirements Document (PRD).
- Initial product validation involving 14 questionnaire respondents.
- Multi-family platform architecture.
- Initial UI/UX and design system specifications.
- Maintainability, security, scalability, and future mobile integration considerations.

This document distinguishes between confirmed product directions, proposed technical decisions, and unresolved questions that require confirmation during implementation planning.

## 2. Technical Goals

The technical architecture of FamilyHub should support the following goals:

1. Maintain a clear separation between application modules.
2. Support multiple family workspaces within one platform.
3. Ensure that each family's data remains isolated.
4. Provide secure authentication and role-based authorization.
5. Support responsive web application development.
6. Make future REST API and Flutter integration possible.
7. Keep the initial implementation maintainable without unnecessary architectural complexity.
8. Allow new modules to be added without significantly restructuring the application.

## 3. Technology Stack

### 3.1 Proposed Technology Stack

| Layer | Technology | Purpose | Status |
|---|---|---|---|
| Backend | Laravel | Application logic and server-side processing | Proposed |
| Programming Language | PHP | Backend development | Proposed |
| Database | MySQL | Persistent application data | Proposed |
| Frontend | Laravel Blade | Server-rendered web interface | Proposed |
| CSS Framework | Tailwind CSS | Responsive interface and styling | Proposed |
| Client-side Interaction | Alpine.js / JavaScript | Lightweight interactive components | Proposed |
| API Architecture | REST-style API | Future mobile and external client integration | Proposed |
| ORM | Eloquent ORM | Database access and relationship management | Proposed |
| Authentication | Laravel Authentication | User authentication | Proposed |
| API Authentication | Laravel Sanctum | API authentication when required | Proposed |
| Local Environment | Laragon | Local development environment | Proposed |
| Version Control | Git and GitHub | Source code and documentation management | Confirmed |
| Mobile Application | Flutter | Potential future mobile client | Future |

### 3.2 Technology Selection Rationale

**Laravel**

Laravel is proposed as the main backend framework because it provides an organized application structure, routing, middleware, validation, authentication support, database migrations, Eloquent ORM, and authorization capabilities.

**PHP**

PHP is selected as the backend programming language to work with the Laravel ecosystem and the planned local development environment.

The exact PHP version will be determined after checking the installed environment and the compatibility requirements of the selected Laravel version.

**MySQL**

MySQL is selected as the relational database because FamilyHub contains related entities such as users, families, memberships, transactions, bills, tasks, and notifications.

**Laravel Blade and Tailwind CSS**

Blade is proposed for server-rendered pages, while Tailwind CSS provides a utility-based styling approach to support the FamilyHub design system and responsive layouts.

**Alpine.js**

Alpine.js can be used for lightweight client-side interactions without introducing a large frontend framework unnecessarily.

**REST API**

A REST-style API is proposed to provide a clear integration path for a potential Flutter application in the future.

**Laravel Sanctum**

Sanctum is proposed for API authentication if the application needs token-based authentication for external clients. Its use should be aligned with the chosen authentication architecture.

## 4. System Architecture

### 4.1 Architecture Style

FamilyHub will initially use a **Modular Monolith Architecture**.

The application will run as one deployable Laravel application, while its business logic is organized into separate functional modules.

This approach avoids the operational complexity of microservices during the initial development phase while maintaining clear boundaries between application responsibilities.

### 4.2 High-Level Architecture

The proposed architecture consists of the following layers:

1. Presentation Layer
   - Blade views.
   - Tailwind CSS.
   - Alpine.js and JavaScript.
   - Responsive web interface.

2. Application Layer
   - Controllers.
   - Form Requests and validation.
   - Middleware.
   - Policies and authorization.
   - Application services where useful.

3. Business Logic Layer
   - Authentication.
   - Family management.
   - Dashboard.
   - Calendar.
   - Tasks.
   - Finance.
   - Bills.
   - Family Board.
   - Inventory.
   - Notifications.

4. Data Access Layer
   - Eloquent Models.
   - Database relationships.
   - Query scopes.
   - Database migrations.

5. Database Layer
   - MySQL.
   - Relational tables.
   - Foreign keys.
   - Indexes.
   - Constraints.

### 4.3 Architecture Diagram

```mermaid
flowchart TD
    U[Family Members] --> UI[Responsive Web Interface]

    UI --> ROUTE[Laravel Routes]
    ROUTE --> MW[Middleware and Authorization]
    MW --> CTRL[Controllers and Validation]

    CTRL --> MOD[Application Modules]

    MOD --> AUTH[Authentication]
    MOD --> FAM[Family Management]
    MOD --> DASH[Dashboard]
    MOD --> CAL[Calendar and Tasks]
    MOD --> FIN[Finance and Bills]
    MOD --> BOARD[Family Board]
    MOD --> INV[Inventory]
    MOD --> NOTIF[Notifications]

    MOD --> MODEL[Eloquent Models]
    MODEL --> DB[(MySQL Database)]

    API[Future REST API] -.-> MOD
    MOBILE[Future Flutter App] -.-> API
```

The diagram describes the proposed architecture, not an implemented system.

## 5. Application Module Structure

The application should be organized around its main business responsibilities.

| Module | Responsibility |
|---|---|
| Authentication | Registration, login, logout, and profile |
| Family | Family workspace, memberships, invitations, and roles |
| Dashboard | Family activity and information overview |
| Calendar | Family events and schedules |
| Tasks | Household task assignments and status |
| Finance | Income, expenses, categories, and summaries |
| Bills | Payment records, due dates, and status |
| Family Board | Family announcements and information |
| Inventory | Household stock and shopping list |
| Notifications | In-app notifications and read status |

### Suggested Laravel Directory Structure

```text
app/
├── Models/
│   ├── User.php
│   ├── Family.php
│   ├── FamilyMember.php
│   ├── FamilyInvitation.php
│   ├── Event.php
│   ├── Task.php
│   ├── Transaction.php
│   ├── Bill.php
│   ├── Announcement.php
│   ├── InventoryItem.php
│   ├── ShoppingList.php
│   └── Notification.php
│
├── Http/
│   ├── Controllers/
│   │   ├── Auth/
│   │   ├── Family/
│   │   ├── DashboardController.php
│   │   ├── CalendarController.php
│   │   ├── TaskController.php
│   │   ├── FinanceController.php
│   │   ├── BillController.php
│   │   ├── AnnouncementController.php
│   │   └── InventoryController.php
│   │
│   ├── Middleware/
│   └── Requests/
│
├── Policies/
├── Services/
└── Providers/
```

This is a suggested structure. Exact file organization can be adjusted during implementation while maintaining clear module responsibilities.

## 6. Database Design Decisions

### 6.1 Proposed Core Entities

| Entity | Responsibility |
|---|---|
| users | Individual user accounts |
| families | Family workspace information |
| family_members | Relationship between users and families |
| family_invitations | Family invitation management |
| events | Family calendar events |
| tasks | Household task records |
| transactions | Income and expense records |
| bills | Household payment records |
| announcements | Family Board information |
| inventory_items | Household inventory records |
| shopping_lists | Household shopping needs |
| notifications | User notification records |

### 6.2 Multi-Family Data Isolation

FamilyHub follows a multi-family architecture.

Each family has a separate workspace. Family-owned records must be associated with the appropriate `family_id`.

Proposed rules:

1. Users must be authenticated before accessing protected family resources.
2. Users must be members of the requested family workspace.
3. Every family-scoped request must verify membership and authorization.
4. Queries must be restricted to the authorized family.
5. Users must not access another family's data by changing record IDs or request parameters.
6. Family membership must be checked on the server, not only in the frontend.

**Important:** Filtering data in the interface is not sufficient for data isolation. Authorization must be enforced by the backend.

### 6.3 Database Relationship Direction

The initial relationship design is:

- One user can participate in one or more family workspaces, subject to the membership rules.
- One family can have multiple members.
- One family can have multiple events.
- One family can have multiple tasks.
- One family can have multiple financial transactions.
- One family can have multiple bills.
- One family can have multiple announcements.
- One family can have multiple inventory items.
- One user can receive multiple notifications.

The exact cardinality and constraints will be finalized during database design.

### 6.4 Data Type Decisions

- Primary keys should use a consistent identifier strategy.
- Money values should use `DECIMAL`, not floating-point types.
- Dates and timestamps should use consistent storage rules.
- Quantity fields should use suitable numeric types.
- Foreign keys should be used for relational integrity.
- Indexes should be applied to frequently filtered columns, especially `family_id`, foreign keys, and relevant dates.
- Soft deletes should be considered for records that may need recovery or historical retention.

## 7. Authentication and Authorization

### 7.1 Authentication

Each person has an individual account.

The application should support:

- Registration.
- Login.
- Logout.
- Profile management.
- Password reset.

Passwords must be securely hashed.

### 7.2 Role-Based Access Control

FamilyHub initially defines three roles:

| Role | Main Responsibility |
|---|---|
| Family Owner | Owns and manages the family workspace |
| Family Admin | Helps manage family operations through delegated permissions |
| Family Member | Uses permitted family features |

Authorization should be implemented using Laravel Policies, Gates, middleware, or an equivalent centralized approach.

Role names alone are not sufficient. Each operation must verify the user's actual permission.

### 7.3 Authorization Rules

- Only authorized users can manage family settings.
- Only permitted users can invite or manage family members.
- Only permitted users can modify financial records.
- Private calendar events must only be accessible to authorized users.
- Users must only update tasks and records they are allowed to manage.
- Family Owner privileges must be protected against unauthorized changes.

Detailed permissions for Owner, Admin, and Member remain subject to finalization.

## 8. Family Invitation Decisions

The family invitation system should use protected invitation tokens or codes.

Proposed rules:

1. Only authorized users can generate invitations.
2. Each invitation belongs to a specific family.
3. Invitations should have an expiration time.
4. Invitations should be revocable.
5. The system should validate invitation status before allowing a user to join.
6. The system should prevent unauthorized users from accessing invitation information.
7. Joining a family must create an authorized membership record.

The invitation expiration period and whether invitations are email-based, code-based, or link-based remain open decisions.

## 9. Finance and Privacy Decisions

The questionnaire validation showed that income and expense recording was the most selected feature, with 11 of 14 respondents (78.6%).

Finance is therefore assigned high implementation priority.

However, financial records contain sensitive household information.

Initial technical requirements:

- Transaction records must belong to a family workspace.
- Only authorized members can create, edit, delete, or view financial records.
- Financial visibility must follow the family's agreed permissions.
- Sensitive financial operations should be validated and authorized on the backend.
- Transaction amounts should use fixed-precision decimal storage.
- Relevant changes should be traceable where appropriate.

**Open decision:** Whether all family members can view financial records by default, or whether visibility should be restricted to selected roles or members.

This decision must be finalized before the Finance module is implemented.

## 10. Bill and Notification Decisions

Bill management is a high-priority module based on the initial validation findings.

Proposed bill information:

- Bill name.
- Amount.
- Due date.
- Payment status.
- Creator.
- Relevant family workspace.

The notification module will initially use in-app notifications.

Potential notification events:

- Upcoming bill reminders.
- Overdue bills.
- Assigned tasks.
- Task status changes.
- Family invitations.
- Family announcements.

Notification delivery should be controlled by the intended recipient and family authorization rules.

Push notifications and external notification services are deferred from the initial web MVP.

**Open decision:** Whether bill reminders should remain visible until the bill is marked as paid.

## 11. Security Decisions

Security is a core requirement because FamilyHub stores family membership, financial information, household records, and personal schedules.

The application should implement:

1. Secure password hashing.
2. CSRF protection for state-changing web requests.
3. Server-side validation.
4. Backend authorization.
5. SQL injection protection through parameterized queries or Eloquent.
6. Protection against IDOR and cross-family data access.
7. Rate limiting for sensitive endpoints.
8. Secure invitation token handling.
9. Environment-based configuration for secrets.
10. HTTPS in production.
11. Database backup procedures.
12. Appropriate error handling without exposing sensitive internal information.

Security requirements should be tested throughout implementation, not only at the end.

## 12. Development Environment and Version Control

### 12.1 Local Development

Laragon is proposed as the local development environment.

The development environment should provide:

- PHP.
- Composer.
- Laravel.
- MySQL.
- Node.js and npm where required by frontend assets.
- Git.

Before creating the Laravel project, the installed PHP version and required PHP extensions must be checked.

The selected Laravel version must be compatible with the installed PHP version.

### 12.2 Git and GitHub

GitHub is used to store the source code and project documentation.

Repository:

`https://github.com/novaskyy224-ux/family-hub`

Development practices:

- Keep the main branch stable.
- Use descriptive commit messages.
- Commit changes in logical units.
- Do not commit `.env` files or secrets.
- Keep dependency lock files under version control.
- Review changes before merging or pushing.
- Document important architectural changes.

### 12.3 Environment Configuration

Environment-specific settings should be stored in `.env`.

Examples:

- Database connection.
- Application key.
- Application URL.
- Mail configuration.
- External service credentials.

The `.env.example` file should contain safe configuration placeholders without real secrets.

## 13. Testing Strategy

Testing should cover the following areas.

### Functional Testing

- Registration and login.
- Family creation and invitations.
- Calendar operations.
- Task assignment and updates.
- Finance transaction operations.
- Bill management.
- Family announcements.
- Inventory updates.
- Notification behavior.

### Authorization Testing

- Owner permissions.
- Admin permissions.
- Member permissions.
- Access to multiple family workspaces.
- Unauthorized family access.
- Private event visibility.
- Financial record visibility.
- Invitation validation.

### Security Testing

- Authentication enforcement.
- CSRF protection.
- Server-side validation.
- IDOR prevention.
- Cross-family data isolation.
- Sensitive data exposure.

### Usability Testing

- Navigation clarity.
- Form usability.
- Responsive layout.
- Error messages.
- Confirmation feedback.
- Accessibility of interactive controls.

## 14. Deployment Direction

The initial production environment is planned for a Linux VPS or compatible PHP hosting environment.

Deployment requirements:

- PHP version compatible with the selected Laravel release.
- Composer dependencies.
- MySQL database.
- HTTPS.
- Correct file and directory permissions.
- Environment configuration.
- Database migration process.
- Database backups.
- Production error logging.
- Secure application configuration.

The final hosting provider and deployment strategy have not yet been selected.

## 15. Open Technical Decisions

The following items require confirmation before or during implementation.

| ID | Decision | Current Status |
|---|---|---|
| TD-001 | Exact Laravel version | Pending PHP compatibility check |
| TD-002 | Exact PHP version | Pending local environment check |
| TD-003 | Finance visibility rules | Requires product decision |
| TD-004 | Owner, Admin, and Member permission matrix | Requires finalization |
| TD-005 | Family invitation type and expiration | Requires finalization |
| TD-006 | Whether one user can join multiple families in MVP | Requires finalization |
| TD-007 | Notification behavior and reminder rules | Requires finalization |
| TD-008 | Production hosting provider | Not selected |
| TD-009 | API authentication strategy for future Flutter application | Deferred until API implementation |

Open decisions must be updated when they are resolved. Avoid treating proposed decisions as implemented or confirmed.

## 16. Technical Decision Summary

| Area | Initial Decision |
|---|---|
| Architecture | Modular Monolith |
| Backend | Laravel / PHP |
| Database | MySQL |
| Frontend | Laravel Blade |
| Styling | Tailwind CSS |
| Client-side Interaction | Alpine.js / JavaScript |
| ORM | Eloquent |
| Authentication | Laravel Authentication |
| Authorization | Policies / Gates / Middleware |
| API Direction | REST-style API |
| API Authentication | Sanctum when required |
| Local Development | Laragon |
| Version Control | Git and GitHub |
| Mobile Client | Flutter in the future |
| Data Isolation | Family-scoped authorization |
| Deployment | Linux VPS or compatible hosting |

## 17. Conclusion

FamilyHub will initially use a Laravel-based modular monolith with MySQL as its database and Blade, Tailwind CSS, and lightweight JavaScript for the web interface.

The architecture is designed to support multiple family workspaces with strict data isolation, individual user accounts, and role-based permissions.

The technical direction prioritizes maintainability, security, and a manageable MVP implementation while leaving room for future API and Flutter integration.

Several technical decisions remain open, particularly the exact framework version, finance visibility rules, role permissions, invitation behavior, and production hosting.

These decisions will be finalized before their respective implementation stages.

---

**Document Change Summary — Version 1.0**

- Established the initial technical direction for FamilyHub.
- Defined the proposed modular monolith architecture.
- Documented the proposed technology stack.
- Established the initial module and database structure.
- Defined multi-family data isolation requirements.
- Documented authentication and authorization direction.
- Added security, privacy, testing, and deployment requirements.
- Identified unresolved technical decisions for subsequent implementation planning.