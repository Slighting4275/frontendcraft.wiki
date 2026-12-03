[Home](https://github.com/Slighting4275/frontendcraft/wiki) · [Install](https://github.com/Slighting4275/frontendcraft/wiki/Install) · [FrontendCraft](https://github.com/Slighting4275/frontendcraft/wiki/FrontendCraft) · [ChromeExtensions](https://github.com/Slighting4275/frontendcraft/wiki/ChromeExtensions) · [Examples](https://github.com/Slighting4275/frontendcraft/wiki/Examples)

## Prompts to give an agent

Use the skill name and workflow in the prompt. Add the scope, expected deliverable, and whether the agent should edit. If your client lists skills in its command picker, choose the name it displays. Codex can mention installed skills using `$`, and Claude Code and Antigravity expose available skills in their `/` menus. In Antigravity CLI, `/skills reload` refreshes newly added skills.

| Task | Copy-and-paste prompt |
| --- | --- |
| Web build | Use FrontendCraft Build to create this page. Keep the existing framework and tokens, and run a desktop and mobile audit before reporting. |
| Read-only web audit | Use FrontendCraft Audit on these URLs. Report only. Include screenshots, measurable evidence, source locations, and unchecked views. |
| Audit and fix | Use FrontendCraft Audit to find and fix confirmed issues on this page. Recheck every affected view and summarize remaining evidence gaps. |
| Compatibility lookup | Use FrontendCraft Modern Web Guidance to find browser-compatible guidance for a custom select. Report support assumptions and fallback behavior. |
| Broad modernization review | Use FrontendCraft Modern Web Guidance to run a legacy scan of this project. Verify each finding and report the ones worth addressing. |
| Broad modernization with edits | Run the FrontendCraft modernization workflow, fix confirmed legacy patterns, preserve necessary fallbacks, and rescan. |
| Extension build | Use ChromeExtensions Build to add a Manifest V3 side panel. Check the opener, permissions, messaging, and output checklist. |
| Extension debug | Use ChromeExtensions Build to diagnose this service worker and popup issue. Reproduce it in Chromium and verify the fix. |
| Extension preparation | Use ChromeExtensions Publish to prepare and review a Chrome Web Store release ZIP, listing, disclosures, and permission rationale. |
| Both skills | Use ChromeExtensions Build for my extension architecture and FrontendCraft to design and audit its popup UI. |

For an unfamiliar client, ask it to read the full `SKILL.md` from the checkout and follow the workflow links.


## GitHub Copilot and GitLab Duo

When the agent has a checkout of this repository, use a file-based prompt to point it at the original skill. For another repository, make the complete skill folder available in its workspace and use the appropriate relative path.

```text
Read skills/FrontendCraft/SKILL.md and follow its Audit workflow. Review the changed pages and report confirmed findings with evidence.

Read skills/ChromeExtensions/SKILL.md and follow its Build workflow. Review the extension’s manifest, side panel, and message passing against the linked references.
```

**GitHub Copilot.** For automatic project discovery, Copilot documents `.github/skills/`, `.agents/skills/`, and `.claude/skills/`. Copilot calls for lowercase identifiers. If you want automatic discovery, use complete copies in `frontendcraft` and `chrome-extensions` directories and set each copy’s `name` to match. In Copilot CLI, use `/skills list`, `/skills get frontendcraft`, and `/skills reload` to check the result. Once the adapted copy is listed, ask Copilot to use `/frontendcraft` or `/chrome-extensions`. Use the package verifier on the original folders before adapting the names. [GitHub Copilot skill setup](https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/add-skills) · [Copilot CLI skill commands](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills)

**GitLab Duo.** Supported project flows and local Duo clients can load project skills from `skills/` or `.agents/skills/`. Ask by name or relative path and use `/skills` to see what the current session loaded. Duo’s custom slash commands require its own opt-in metadata in the skill file. Project-skill availability varies by Duo surface and plan. [GitLab Duo agent skills](https://docs.gitlab.com/user/duo_agent_platform/customize/agent_skills/)

## Clone and verify

Clone from either public host, then run the verifier from the clone. The verifier accepts an optional skill name when only one skill is installed.

```text
git clone https://github.com/Slighting4275/frontendcraft.git
git clone https://gitlab.com/Slighting4275/frontendcraft.git
node scripts/VerifyInstall.mjs "<skills-directory>"
node scripts/VerifyInstall.mjs "<skills-directory>" FrontendCraft
node scripts/VerifyInstall.mjs "<skills-directory>" ChromeExtensions
```

## Modern Web Guidance CLI

Requires Node.js and npm. Use `npx.cmd` on Windows when invoking npm’s command from PowerShell. With pnpm, use `pnpm modern-web-guidance@latest` followed by the same subcommand. Consult the [checked-in workflow](https://github.com/Slighting4275/frontendcraft/blob/main/skills/FrontendCraft/Workflows/ModernWebGuidance.md) for the current search version flag, feature restrictions, and scan scope.

```text
npx -y modern-web-guidance@latest search "light dismiss dialog" --skill-version 2026_11_26-0b45137d
npx -y modern-web-guidance@latest retrieve "dialog,accessibility"
npx -y modern-web-guidance@latest list
npx -y modern-web-guidance@latest legacy-scan "<project path>" --json
npx --offline -y modern-web-guidance@latest list
```

Search with a short query, use guide IDs returned by search for retrieval, and reserve `legacy-scan` for broad modernization. For offline lookup, extract [ModernWebGuidance.zip](https://github.com/Slighting4275/frontendcraft/blob/main/skills/FrontendCraft/ModernWebGuidance.zip) or inspect it from the FrontendCraft folder.

```sh
unzip -Z1 ModernWebGuidance.zip
unzip -p ModernWebGuidance.zip guides/ui-components/dialog.md
```

On Windows PowerShell, `Expand-Archive` can extract the ZIP so the agent can inspect the matching Markdown files. Use the workflow's source-selection guidance when a CLI result requires project opt-in.

## Static audit preview

Requires Bun. Pass a directory holding the built site. The default port is 4173. Use `0` to request a free port and use the site URL printed by the server.

```text
bun "<skill dir>/Tools/Serve.ts" --help
bun "<skill dir>/Tools/Serve.ts" "<static output folder>" 4173
bun "<skill dir>/Tools/Serve.ts" --frame-url "http://127.0.0.1:4173/catalog/?sort=name&view=list#results"
```

If a browser tool can resize its viewport, measure the page directly. With the static helper’s mobile frame, target the frame document. Replace the placeholder with the full [Measure.js](https://github.com/Slighting4275/frontendcraft/blob/main/skills/FrontendCraft/Tools/Measure.js) expression in the browser evaluator, and run one of these calls.

```js
(<contents of Measure.js>)(document)
(<contents of Measure.js>)(document.querySelector('#frontendcraft-preview').contentDocument)
```

Use the [preview instructions](https://github.com/Slighting4275/frontendcraft/blob/main/skills/FrontendCraft/Preview.md) for scroll capture, browser states, and cleanup.

## Repository checks

From the checkout, run:

```text
node --test tests/VerifyInstall.test.mjs
node --test tests/Audit.browser.mjs
```

The browser test requires Bun, Playwright, and Chromium. The source shows optional environment variables for using an existing Playwright package or Chromium installation. [Browser test source](https://github.com/Slighting4275/frontendcraft/blob/main/tests/Audit.browser.mjs)
