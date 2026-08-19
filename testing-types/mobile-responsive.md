# Mobile and Responsive Testing

## Purpose

Assess confirmed behavior across supported mobile, browser, viewport, orientation, touch, and interruption contexts.

## When It Adds Value

Use when a project supports responsive web, mobile web, or native/hybrid mobile experiences.

## Inputs Needed

Supported device/browser matrix, viewport ranges, orientations, platform versions, network expectations, interruption behavior, and approved designs.

## Coverage Heuristics

- Consider viewport, responsive layout, orientation, touch target interaction, keyboard behavior, scrolling, and platform differences.
- Exercise supported interruptions, background/foreground transitions, network changes, rotation, and relaunch when applicable.
- Verify continuity and data integrity across layout or lifecycle changes.

## Common Risks

Clipped or overlapping content, inaccessible action, accidental touch, state loss, duplicated submission, platform inconsistency, or poor recovery after interruption.

## Evidence to Capture

Device or emulator, OS, browser/app version, viewport, orientation, network state, steps, and project-authorized screenshots or recordings.

## Common Mistakes

Inventing the support matrix, testing one viewport as proof of compatibility, or assuming native and responsive-web lifecycle behavior match.

## Industry Profile Interaction

Use profiles to prioritize critical domain flows. The project defines supported platforms, devices, and expected interruption behavior.
