# UI and UX Guide

This guide defines the professional interface standard for Sonya Pira products. User interfaces must be clear, consistent, responsive, accessible, and focused on the real workflow.

## Product First

The first screen of an application should serve the user workflow. Do not create a marketing landing page when the requested product is a tool, dashboard, editor, game, or operational interface.

Interfaces should answer:

- Where am I?
- What can I do next?
- What changed?
- What requires attention?
- How do I recover from an error?

## Consistency

Consistency reduces cognitive load. Use consistent:

- Navigation.
- Layout rhythm.
- Button hierarchy.
- Form behavior.
- Icon style.
- Error patterns.
- Empty states.
- Modal behavior.
- Terminology.

Do not invent a new interaction pattern for one screen when an existing pattern works.

## Spacing

Spacing must make content scannable and controls usable.

- Use a spacing scale.
- Align related elements.
- Keep dense operational screens organized rather than decorative.
- Avoid nested cards.
- Keep repeated items visually consistent.
- Ensure text never overlaps controls or neighboring content.

## Typography

Typography must support hierarchy and readability.

- Use hero-scale type only for true hero content.
- Use compact headings inside panels, cards, dashboards, and toolbars.
- Keep body text legible.
- Avoid negative letter spacing.
- Do not scale font size directly with viewport width.
- Ensure long labels fit within controls.

## Icons

Icons must clarify actions, not decorate randomly.

- Use established icon libraries when available.
- Pair unfamiliar icons with accessible labels or tooltips.
- Keep icon size consistent within a toolbar or control group.
- Do not use custom icons when a familiar standard icon exists.
- Ensure icons have sufficient contrast.

## Buttons

Buttons must communicate action priority.

- Primary buttons are used for the main action.
- Secondary buttons are used for supporting actions.
- Destructive buttons require clear wording and confirmation where risk is meaningful.
- Icon buttons require accessible names.
- Disabled buttons must explain unavailable actions when practical.

## Loading States

Loading states must preserve user trust.

- Show progress for operations that take noticeable time.
- Avoid layout shifts during loading.
- Disable repeated submission while requests are in flight.
- Provide skeletons or stable containers for content-heavy areas.
- Communicate long-running work clearly.

## Notifications

Notifications must be useful and restrained.

- Success messages confirm important actions.
- Error notifications explain what failed and what the user can do.
- Avoid stacking excessive transient messages.
- Keep operational details in logs, not user messages.

## Dialogs

Dialogs interrupt flow and must be used intentionally.

- Use dialogs for confirmations, focused forms, and critical decisions.
- Keep dialog content concise.
- Provide clear primary and secondary actions.
- Support keyboard navigation and escape behavior.
- Return focus to the triggering element after close.

## Accessibility

Accessibility is a requirement.

- Use semantic HTML where applicable.
- Provide labels for inputs.
- Support keyboard navigation.
- Maintain visible focus states.
- Meet contrast requirements.
- Avoid color-only communication.
- Respect reduced-motion preferences.
- Provide meaningful alternative text for informative images.

## Error Messages

Error messages must be human-readable and actionable.

Good error messages:

- State what went wrong.
- Explain how to recover.
- Preserve user-entered data.
- Avoid blaming the user.
- Avoid leaking internal system details.

## Success Messages

Success messages should confirm meaningful changes.

- Tell the user what happened.
- Use precise language.
- Avoid unnecessary celebration for routine actions.
- Show the next available action when useful.

## Responsive Design

Responsive design must be planned, not patched.

- Define supported viewport ranges.
- Use fluid layouts with stable constraints.
- Ensure navigation works on small screens.
- Keep tap targets usable.
- Prevent text overflow.
- Test critical workflows on mobile and desktop.

