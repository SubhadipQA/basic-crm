# UI/UX and Design System

## Design direction

Adapt the existing Laravel CRM interface. Do not replace the UI framework or introduce a second component library without owner approval.

The first UI task is an audit of the current components, layouts, navigation, typography, spacing, forms, tables, modals, alerts, and responsive behaviour.

## Design tokens

Do not invent final brand colours. Extract existing package tokens and present a proposed token map for owner approval.

Maintain semantic tokens:
- color.brand
- color.brand-hover
- color.accent
- color.success
- color.warning
- color.danger
- color.info
- color.background
- color.surface
- color.surface-muted
- color.text
- color.text-muted
- color.border
- color.focus

Also document:
- Font families and type scale.
- Spacing scale.
- Border radius.
- Shadows.
- Breakpoints.
- Form control heights.
- Table density.
- Icon set.
- Focus/hover/disabled states.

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

## Approval rule

Before implementing broad UI changes, provide screenshots or a component inventory and obtain approval for the proposed token mapping and affected layouts.
