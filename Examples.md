[Home](https://github.com/Slighting4275/frontendcraft/wiki) · [Commands](https://github.com/Slighting4275/frontendcraft/wiki/Commands) · [FrontendCraft](https://github.com/Slighting4275/frontendcraft/wiki/FrontendCraft) · [ChromeExtensions](https://github.com/Slighting4275/frontendcraft/wiki/ChromeExtensions)

These prompts show different ways to use the two skills. Replace example routes, selectors, files, and browser targets with your own. Each prompt says what the agent should deliver.

- [Design and build](#design-and-build)
- [Rendered audits and debugging](#rendered-audits-and-debugging)
- [Modern web features](#modern-web-features)
- [Extension features](#extension-features)
- [Extension debugging](#extension-debugging)
- [Store and release preparation](#store-and-release-preparation)
- [Use both skills together](#use-both-skills-together)

## Design and build

### Editorial page with a distinct identity

> Use FrontendCraft Build to create an editorial landing page for a neighborhood film festival. Use the supplied program, venue photos, and dates. Let one featured screening lead the opening and make the full schedule easy to scan. Ground the typography and palette in the festival’s identity, build the page, and show desktop and mobile screenshots.

### Operations dashboard with realistic states

> Use FrontendCraft Build to design a dispatch dashboard. Put the active queue and the next action in the first viewport. Reuse the project’s table, filters, tokens, and fixtures. Include loading, empty, partial-data, and error states. Test keyboard behavior and narrow layouts before reporting.

### Extend a design system through one component

> Use FrontendCraft Build to add a product comparison panel using our existing tokens and controls. Handle long headings, missing values, and disabled actions. Build the panel in its real page, confirm it works in both themes, and show the relevant states.

### Plan a redesign before touching files

> Use the planning steps of FrontendCraft Build for our appointment booking flow. Deliver a desktop and mobile wireframe, the proposed token roles, a plan for the confirmation and error states, and what you would reuse. Stop after the design plan.

### Design for content that expands

> Use FrontendCraft Build to adapt our pricing and checkout content for longer translated labels, multiline prices, and right-to-left reading. Keep the existing information architecture. Check representative translated fixtures and show where the layout wraps or reorders.

## Rendered audits and debugging

### Audit keyboard navigation and the opening

> Use FrontendCraft Audit on the homepage and signup flow. Report only. Check the first viewport on desktop and mobile, heading order, keyboard focus, focus return after dialogs, and whether the opening remains readable with JavaScript off and reduced motion. Attach evidence and record any state you cannot test.

### Diagnose low contrast in context

> Use FrontendCraft Audit to investigate the hero and muted labels in both themes. Check the rendered contrast over translucent parents, illustrations, and gradients. Inspect anything flagged for manual review and report the rendered evidence and CSS source. Fix the confirmed issues and capture the same views again.

### Catch silently substituted fonts

> Use FrontendCraft Audit to compare the heading and body fonts on the homepage and an article page after a cold load. Check the rendered-font inspector when the width evidence is inconclusive. Trace differences to the font loader, CSS declarations, or missing assets and confirm the fix after a fresh navigation.

### Find overflow inside a nested mobile route

> Use FrontendCraft Audit to find why `/catalog/?sort=name#results` scrolls sideways on a narrow screen. Keep the query and fragment in the preview. Isolate the first element that overflows, fix it, and verify the same route at 390×844 and 1440×900.

### Check deferred sections and card layout

> Use FrontendCraft Audit on the listing page. Measure the initial viewport, then scroll to render deferred sections. Check card reading order, actions that break up the description, and footer alignment within each actual grid. Show the failing row and confirm the corrected render.

### Check network and interaction failures

> Use FrontendCraft Audit on this search UI. Trigger slow and failed responses using local fixtures or browser tooling. Look for requests that fail unexpectedly and verify the loading, empty, error, and retry states. Return the reproduction steps and screenshots.

## Modern web features

### Choose between a dialog and a popover

> Use FrontendCraft Modern Web Guidance to choose a native dialog or popover for each part of our interface. The confirmation needs a modal interaction, and the filter panel should close when users click outside. Explain focus, Escape behavior, browser support, and the fallback. Implement the chosen pattern and test it with the keyboard.

### Design a form for real browser behavior

> Use FrontendCraft Modern Web Guidance and Build to improve our address form. Check autocomplete tokens, appropriate input modes, accessible validation, error announcements, and submission feedback. Test empty, invalid, and valid input and show the mobile behavior.

### Make a widget respond to its container

> Use FrontendCraft Modern Web Guidance to make our article card adapt in a sidebar, a grid, and a full-width feed. Evaluate container queries against our browser support target. Implement the layout, preserve a readable fallback, and show the three placements.

### Improve loading without hurting the first screen

> Use FrontendCraft Modern Web Guidance to inspect our first-screen image, font loading, and heavy sections below the fold. Pick changes based on observed requests and layout shifts. Test a representative slow connection and report before and after evidence for the changes.

### Adapt motion to user preferences

> Use FrontendCraft Modern Web Guidance to replace our page-opening animation with restrained motion. Keep content legible from the start and make it usable under reduced motion. Verify first paint and keyboard-driven transitions in both preference states.

### Check a platform choice while offline

> Use FrontendCraft’s bundled Modern Web Guidance archive to research semantic tables and accessible sort controls while offline. Name the guides you used, describe browser assumptions, and flag claims that need a current lookup when connectivity returns.

### Modernize only the patterns with a clear benefit

> Use FrontendCraft Modern Web Guidance to scan this project for legacy frontend patterns. Verify each match against its rubric and our supported browsers. Fix confirmed cases where the replacement preserves behavior. Rescan and document intentional fallbacks that remain.

## Extension features

### Save a page from a context menu

> Use ChromeExtensions Build to add “Save this page” to the context menu. Store only the details needed for the saved list. Confirm a successful save in the UI, and test duplicate saves and storage errors with an unpacked extension.

### Build an omnibox shortcut

> Use ChromeExtensions Build to let users search their saved bookmarks from the omnibox. Use local fixtures, show useful suggestions, and handle empty queries and results. Document the manifest entries and verify selection behavior in Chromium.

### Make a side panel follow the current tab

> Use ChromeExtensions Build to add a side panel that shows context for the selected tab on our supported sites. Check the explicit open trigger, permissions, and active-tab changes. Verify the panel behaves sensibly on unsupported tabs and after a tab closes.

### Build a developer tools panel

> Use ChromeExtensions Build to create a DevTools panel for inspecting structured data from our demo page. Check panel paths, message passing, empty results, and updates when the inspected tab navigates. Load the unpacked extension and verify it on two local fixtures.

### Add user-controlled tab capture

> Use ChromeExtensions Build to add a user-initiated recording of the current tab for local review. Show capture status and provide an explicit stop action. Verify cancellation, a second start click, and cleanup when the tab closes. Explain the permissions used.

### Use on-device AI from an extension panel

> Use ChromeExtensions Build and the Prompt API reference to summarize text the user explicitly selects. Check availability, download progress, cancellation, and an unavailable-model fallback. Keep processing local and test the supported Chromium environment. Follow any applicable project opt-in guidance.

## Extension debugging

### Fix state that disappears after a worker restart

> Use ChromeExtensions Build to find why saved filters disappear after the background worker goes idle. Trace which state belongs in storage, reproduce the restart locally, and verify that filters persist after reload and update.

### Trace unreliable messaging

> Use ChromeExtensions Build to diagnose intermittent “receiving end does not exist” errors between the popup, worker, and content script. Reproduce the sequence using local pages, check listener registration and message replies, and verify how the UI handles absent or stale tabs.

### Repair a local-only OAuth setup

> Use ChromeExtensions Build to debug why sign-in works in our development extension but fails in the installed build. Compare the extension IDs and configured redirect URLs. Use test accounts and redact credentials from the report. Explain and verify the configuration change.

### Narrow host permissions

> Use ChromeExtensions Build to map each host permission to the feature that uses it. Test with access granted and denied on our own fixtures. Narrow the permissions to the required sites, make the fallback clear, and list the resulting manifest changes.

### Check page-rule behavior on a test host

> Use ChromeExtensions Build and the Declarative Net Request reference to inspect our extension’s user-controlled request rules. Use a local fixture with predictable requests. Verify enabling, disabling, priority conflicts, and tab behavior, and return the tested rules and outcomes.

## Store and release preparation

### Get an extension ready for its first submission

> Use ChromeExtensions Publish to prepare the first release. Read the current manifest and packaged files. Draft the listing copy, permission justifications, privacy disclosures, and screenshot plan in `CHROMEWEBSTORE.md`. Verify the release ZIP and stop at the ready-for-review package.

### Submit an approved extension for review

> Use ChromeExtensions Publish to submit the approved ZIP at `<path>`, version `<version>`, for extension `<extension ID>` to the Chrome Web Store for review. I authorize the upload and review submission for this version. Verify the package, listing, and disclosures against `CHROMEWEBSTORE.md`. Select deferred publishing and confirm that automatic publication is disabled before submitting. If you cannot confirm that setting, stop before submission. After submitting, verify and report the exact dashboard status, item ID, and version. Leave publication to me.

[Chrome Web Store submission and deferred publishing](https://developer.chrome.com/docs/webstore/publish)

### Prepare a response to a store review

> Use ChromeExtensions Publish to review the rejection message I supply. Map each cited concern to the affected file or disclosure. Prepare the source and packaging changes where requested, update `CHROMEWEBSTORE.md`, and draft a concise response for me to approve.

### Review changes between two releases

> Use ChromeExtensions Build and Publish to compare the current extension with its previous release tag. Identify changes to user-facing behavior, permissions, storage, and data transmission. Update the release notes and disclosures and list what still needs a real-browser check.

## Use both skills together

### Build and audit an accessible extension popup

> Use ChromeExtensions Build for the popup entry point, storage, and messaging. Use FrontendCraft Build and Audit for the popup’s layout, focus order, contrast, and states. Test inside the unpacked extension at its actual popup size and show the empty, success, and error views.

### Add options while preserving existing user settings

> Use ChromeExtensions Build to migrate our saved preferences when the extension updates. Use FrontendCraft to design the options page around the resulting settings model. Test a fresh install and an upgrade with older stored data, include screenshots, and document the migration outcome.

### Review a pull or merge request

> Read `skills/FrontendCraft/SKILL.md` and `skills/ChromeExtensions/SKILL.md` in this workspace. Review the changed extension screens and manifest. Audit the rendered popup and side panel where you can. Give each finding a source location and reproduction steps. Return a report only.

### Make a release demo testable

> Use ChromeExtensions Build to set up a predictable local demo for this extension’s main feature. Use FrontendCraft Audit to inspect the demo site and extension UI together. Deliver a reproducible test flow, realistic sample data, and screenshots suitable for the release checklist.
