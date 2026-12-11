# UI/UX and Design System

Status: DRAFT | Owner: TPM | Version: 0.2 | Last reviewed: 2026-12-11

## Design direction

- Adapt the existing Laravel CRM interface. Do not replace the UI framework or add a second component library without owner approval.
- Light theme only. Dark theme is a later, separate decision; hide the theme toggle.
- The first UI task is an audit of components, layouts, navigation, typography, spacing, forms, tables, modals, alerts and responsive behaviour.
- TO VERIFY (Phase 0): the Tailwind, DaisyUI and MaryUI versions and how to apply the theme without editing `vendor/`.

## Color tokens

Components use token names, never hard-coded hex values. Token definitions are the only place for hex values.

```css
:root {
  --primary: #0063FF;
  --primary-hover: #0052D9;
  --primary-pressed: #0043B3;
  --primary-subtle: #E6F0FF;
  --primary-subtle-border: #B3D1FF;
  --primary-on-subtle: #003C99;
  --on-primary: #FFFFFF;
  --text: #0F172A;
  --text-secondary: #475569;
  --text-muted: #64748B;
  --background: #F8FAFC;
  --surface: #FFFFFF;
  --border: #E2E8F0;
  --border-strong: #CBD5E1;
  --focus-ring: #0063FF;
  --success-bg: #DCFCE7; --success-text: #166534; --success-strong: #16A34A;
  --warning-bg: #FEF3C7; --warning-text: #92400E; --warning-strong: #D97706;
  --danger-bg: #FEE2E2;  --danger-text: #991B1B;  --danger-strong: #DC2626;
  --info-bg: #E0F2FE;    --info-text: #075985;    --info-strong: #0284C7;
  --neutral-bg: #F1F5F9; --neutral-text: #334155; --neutral-strong: #64748B;
}
```

Status pairs (bg/text) are for badges and callouts. Strong colors are for icons and small accents.

## Typography

- Sans: `"Inter", system-ui, -apple-system, "Segoe UI", Roboto, Arial, sans-serif` (Inter self-hosted).
- Mono (IDs, code): `ui-monospace, "SFMono-Regular", Menlo, Consolas, monospace`.
- Weights: 400, 500, 600 only.

| Token | Size / line height | Use |
|---|---|---|
| xs | 12 / 16 px | Fine print; minimum size |
| sm | 14 / 20 px | Body, tables, labels, buttons |
| base | 16 / 24 px | Paragraphs; mobile inputs (minimum) |
| lg | 18 / 28 px | Section headers |
| xl | 20 / 28 px | Subheadings, key values |
| 2xl | 24 / 32 px | Page headings |
| 3xl | 30 / 36 px | Top-level headings, sparingly |

- Money: tabular numbers, right aligned, `₹` with Indian grouping (`₹ 12,34,567.89`).
- Sentence case for labels and headings.
- PDFs must embed a font that supports `₹` (verify when PDF work starts).

## Spacing, radius, shadows, layout (OPEN)

Spacing scale, border radius, shadows, breakpoints, control heights, table density and icon set: record the existing package values in the audit, then approve.

## Status mapping (PROPOSED colors)

| Domain | Status → pair |
|---|---|
| Lead | New → info; Contacted → info; Qualified → success; Unqualified → neutral; Converted → success; Lost → danger |
| Deal | Won → success; Lost → danger; other stages TO BE CONFIRMED |
| Quotation | Draft → neutral; Issued → info; Accepted → success; Rejected → danger; Expired → warning; Cancelled → danger |
| Invoice (future) | TO BE CONFIRMED by the module spec |

## Usage and accessibility

- One primary button per screen.
- Never show status by color alone; always include a text label.
- Danger is only for destructive actions and errors.
- Contrast at least 4.5:1 for normal text. Use `--text-muted` only on `--surface` or `--background`; use `--text-secondary` on tinted backgrounds.
- Visible keyboard focus on every interactive element.
- Form errors need text, not only color.
- All text/background pairs must pass a contrast check before approval.

## Component standards

Prefer existing CRM components for:
- Buttons.
- Inputs and validation.
- Selects and date pickers.
- Tables and pagination.
- Modals/drawers.
- Tabs.
- Badges/status.
- Alerts/toasts.
- Empty states.
- Breadcrumbs.
- Navigation.

Extend existing components consistently. Avoid one-off styles.

## UX requirements

- Responsive on desktop, tablet and mobile.
- Accessible labels and keyboard navigation.
- Visible validation messages.
- Confirm destructive/irreversible actions.
- Provide loading, empty, error, and success states.
- Use consistent date, currency, number, and status formatting.
- Tables need pagination, useful filters, and permission-aware actions.
- Do not expose unavailable modules as active navigation links.
- Disabled modules may be visible in the module manager as disabled, but not as usable application routes.

## Screens to audit/design

- Login and password recovery.
- Main dashboard.
- Company settings.
- User/role management.
- Module manager.
- Product list/form/detail.
- Contact/organisation list/detail.
- Lead list/form/detail and activity timeline.
- Deal pipeline/list/detail.
- Quotation list/create/edit/preview/PDF.
- Error/empty/permission-denied states.

## Approval and change process

- Before broad UI changes, provide screenshots or a component inventory and get approval for the token mapping and affected layouts.
- Adding or changing a color token needs TPM approval and a version bump.