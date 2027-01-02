# Native UI improvement

**Inputs:** actual app repo and target platforms, current screen screenshots, interaction requirements, design identity, existing customization, preview and accessibility features.

**References:** [native mobile and desktop](../links/mobile-desktop.md), [UI sources](../links/ui.md), [testing](../links/testing.md), [UI sources skill](../skills/ui-component-sources/SKILL.md).

## Procedure

1. Inspect real screen files and current behavior before sketching changes. Inventory controls, menus, gestures, keyboard interactions, loading/empty/error states, playback/status, customization, live previews and state persistence. Identify platform-specific functionality and shared components.
2. Choose a coherent hierarchy and visual direction. Use existing product typography, spacing, colors, shapes and motion. Reference real interfaces for interaction patterns; do not copy copyrighted screens/assets or transplant web components into native code. Preserve current native stack.
3. Sketch the smallest meaningful change in context. Group related actions, keep critical actions visible and make lesser actions accessible without disabling them. Confirm contrast, touch targets, text scaling, localization, dark/light themes, keyboard and accessibility semantics.
4. Implement using existing theme tokens/state/callbacks. Keep business logic, data, playback and hardware behavior intact unless explicitly in scope. Preserve the full set of user options and preview controls, including per-platform limitations and reduced-motion behavior.
5. Verify actual native rendering: screenshots or Compose previews with synthetic fixtures, default and custom settings, long titles, empty/loading/error views, small screens and large windows, keyboard open and scroll behavior. Use a debug build on an authorized device; never erase production data or uninstall for convenience.
6. Exercise all retained interactions, persistence after reopening, back navigation and asynchronous updates. Confirm no excessive redraws or dropped frames when performance is relevant. Actual previews do not prove physical hardware behavior.

## Acceptance and report

Include before/after screenshots or a runnable concept when requested, changed paths, preserved feature checklist, native platform validation, test/build results and limitations. Clearly distinguish prototype, implementation, debug installation and production release.
