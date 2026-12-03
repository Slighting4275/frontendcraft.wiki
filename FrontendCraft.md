[Home](https://github.com/Slighting4275/frontendcraft/wiki) · [Install](https://github.com/Slighting4275/frontendcraft/wiki/Install) · [Commands](https://github.com/Slighting4275/frontendcraft/wiki/Commands)

FrontendCraft covers web design, implementation, browser compatibility, and rendered-page review. It bundles Modern Web Guidance as a workflow and an offline archive.

| Workflow | Use it for | Prompt |
| --- | --- | --- |
| [Build](https://github.com/Slighting4275/frontendcraft/blob/main/skills/FrontendCraft/Workflows/Build.md) | New screens, components, landing pages, dashboards, and redesigns. | Use FrontendCraft Build to redesign this dashboard. Keep the existing data model and design system. Check the result at desktop and mobile sizes. |
| [Audit](https://github.com/Slighting4275/frontendcraft/blob/main/skills/FrontendCraft/Workflows/Audit.md) | Review or polish a rendered interface and confirm fixes through a browser. | Use FrontendCraft Audit on the homepage and product template. Report only. Cover desktop, mobile, keyboard focus, reduced motion, and JavaScript-off evidence where relevant. |
| [Modern Web Guidance](https://github.com/Slighting4275/frontendcraft/blob/main/skills/FrontendCraft/Workflows/ModernWebGuidance.md) | Find guidance on platform features, compatibility, fallback strategies, or broad modernization. | Use FrontendCraft Modern Web Guidance to find a browser-compatible pattern for a light-dismiss dialog. Explain its fallback for our supported browsers. |

## Run a browser audit

1. Choose one real page for each relevant template. Use the project preview or the [bundled static preview](https://github.com/Slighting4275/frontendcraft/blob/main/skills/FrontendCraft/Preview.md).
2. Capture desktop and mobile views, interactions, and relevant theme, JavaScript-off, and reduced-motion states. Record missing views with their limitations.
3. Use [Measure.js](https://github.com/Slighting4275/frontendcraft/blob/main/skills/FrontendCraft/Tools/Measure.js) for contrast, font, layout, and related evidence. Inspect effects flagged for manual contrast review and use the browser’s rendered-font inspector when widths are inconclusive.
4. Walk the [checklist](https://github.com/Slighting4275/frontendcraft/blob/main/skills/FrontendCraft/Checklist.md). Ask for a report-only review or explicitly include fixes and rechecks.

## Look up platform guidance

Use a focused query for each capability. Ask for a broad legacy scan when you want a site-wide modernization review. The [offline archive](https://github.com/Slighting4275/frontendcraft/blob/main/skills/FrontendCraft/ModernWebGuidance.zip) includes 214 guides and the upstream license. Follow the lookup workflow's browser support and project opt-in guidance when switching sources.

Read the [skill manifest](https://github.com/Slighting4275/frontendcraft/blob/main/skills/FrontendCraft/SKILL.md) for routing, optional Claude PAI integration, and attribution.
