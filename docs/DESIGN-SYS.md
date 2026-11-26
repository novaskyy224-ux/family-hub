# FamilyHub — Design System

**Version:** 1.0  
**Related documents:** `PRD.md`, `UX-SPEC.md`  
**Status:** Initial visual foundation; refine through implementation and testing.

## 1. Design Identity

FamilyHub should communicate:
- Trust and privacy.
- Calm organization.
- Approachability for all ages.
- Professional but not corporate-heavy visual design.
- Clear information hierarchy.

The interface should be modern, minimal, and consistent across modules.

## 2. Color Tokens

| Token | Hex | Intended use |
|---|---|---|
| `color-navy-900` | `#172554` | Primary dark brand color, headings, navigation |
| `color-blue-600` | `#2563EB` | Primary actions, links, active states |
| `color-blue-50` | `#EFF6FF` | Subtle highlights and selected surfaces |
| `color-white` | `#FFFFFF` | Main surfaces and cards |
| `color-slate-500` | `#64748B` | Secondary text and muted labels |
| `color-green-600` | `#16A34A` | Success states |
| `color-amber-500` | `#F59E0B` | Warning and due-soon states |
| `color-red-600` | `#DC2626` | Error, overdue, destructive states |

### Color usage rules
- Use blue for primary interactive emphasis.
- Use navy for strong structure and navigation.
- Use green, amber, and red only when their status meaning is clear.
- Do not rely on color alone to convey status.
- Verify text/background contrast during implementation.

## 3. Typography

Preferred font: **Inter**.  
Alternative: **Plus Jakarta Sans**.

Suggested type scale:
- Page title: 28–32 px, semibold/bold.
- Section title: 20–24 px, semibold.
- Card title: 16–18 px, semibold.
- Body: 14–16 px, regular.
- Supporting text: 12–14 px, regular.
- Form labels: 13–14 px, medium.

Use a consistent line height and avoid overly small text, especially for financial values, dates, and form labels.

## 4. Spacing and Layout

Use a consistent spacing scale based on 4 px:
- `space-1`: 4 px
- `space-2`: 8 px
- `space-3`: 12 px
- `space-4`: 16 px
- `space-5`: 20 px
- `space-6`: 24 px
- `space-8`: 32 px
- `space-10`: 40 px
- `space-12`: 48 px

Guidelines:
- Use 16–24 px internal padding for standard cards.
- Separate major page sections with 24–32 px.
- Keep form fields consistently spaced.
- Maintain a readable maximum content width on large screens.
- Use a responsive grid rather than fixed desktop-only widths.

## 5. Shape, Borders, and Elevation

Suggested starting values:
- Small control radius: 6 px.
- Standard input/button radius: 8 px.
- Card radius: 12 px.
- Large panel radius: 16 px.
- Standard border: 1 px neutral/slate tint.
- Use subtle shadows sparingly; prefer borders and spacing to heavy elevation.

## 6. Core Components

### Buttons
- **Primary:** Blue background, white text; one primary action per main context where practical.
- **Secondary:** Neutral/white surface with border.
- **Tertiary/Ghost:** Minimal surface for low-emphasis actions.
- **Destructive:** Red styling for destructive operations.
- Include hover, focus, active, disabled, and loading states.

### Form fields
- Text input, email, password, number, date, time, textarea, and select.
- Always provide a visible label.
- Show helper text only when it clarifies expected input.
- Show validation state and an actionable error message.
- Password fields may include a visibility toggle.

### Cards
- Use for dashboard summaries, upcoming bills, tasks, and announcements.
- Keep title, key value/status, and action hierarchy consistent.
- Avoid excessive decoration.

### Badges
- Use text labels with restrained status colors.
- Examples: Pending, In Progress, Completed, Upcoming, Overdue, Paid, Low Stock.
- Do not use color as the only status indicator.

### Navigation
- Desktop sidebar with clear active state.
- Top bar for family context, notifications, and account.
- Mobile compact or bottom navigation.
- Ensure the current workspace is always apparent.

### Tables and lists
- Use clear column labels and row spacing.
- Provide responsive alternatives on narrow screens.
- Keep actions discoverable without clutter.
- Provide empty states and loading feedback.

### Dialogs and confirmation
- Use dialogs for focused tasks and confirmations.
- State the consequence of destructive actions.
- Provide Cancel and a clearly named confirm action.

### Notifications and toasts
- Use concise messages.
- Distinguish success, warning, and error.
- Do not make important information available only through a transient toast.

## 7. Iconography

- Use a consistent icon family and stroke weight.
- Icons should support, not replace, text labels for important actions.
- Use familiar symbols for calendar, tasks, finance, bills, inventory, members, settings, and notifications.
- Avoid mixing filled and outlined styles without a clear rule.

## 8. Responsive Breakpoints

Use the project's chosen CSS framework conventions, with behavior tested at:
- Small mobile: around 360 px.
- Standard mobile: around 390–430 px.
- Tablet: around 768 px.
- Desktop: 1024 px and above.

These are test widths, not rigid device categories.

## 9. Accessibility

- Check contrast for text, controls, and status indicators.
- Provide keyboard-visible focus states.
- Ensure form controls have labels and useful error associations.
- Use semantic HTML.
- Avoid tiny touch targets.
- Support zoom and text resizing.
- Test layouts without relying on color perception.

## 10. Tailwind Implementation Guidance

- Prefer reusable Blade components for buttons, fields, badges, cards, and dialogs.
- Centralize repeated color and spacing decisions in the Tailwind theme/configuration where appropriate.
- Avoid arbitrary one-off values when an existing token fits.
- Keep responsive variants consistent.
- Do not duplicate large blocks of component styling across pages.

## 11. Design Quality Checklist

- [ ] The page has a clear title and primary action.
- [ ] Visual hierarchy is consistent.
- [ ] Spacing and typography use the shared scale.
- [ ] Status is communicated by text as well as color.
- [ ] Interactive controls have hover/focus/disabled states.
- [ ] Mobile layout has no unintended horizontal overflow.
- [ ] Empty, loading, error, and success states are considered.
- [ ] Contrast and keyboard focus are checked.
