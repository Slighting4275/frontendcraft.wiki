[Home](https://github.com/Slighting4275/frontendcraft/wiki) · [Commands](https://github.com/Slighting4275/frontendcraft/wiki/Commands)

## Install from the agent’s chat

Paste one of the following prompts into your agent’s interactive session. Each prompt asks the agent to preserve existing installations and report the actual destination. Start a fresh session after installing.

### Codex

```text
Use $skill-installer to install skills/FrontendCraft and skills/ChromeExtensions from Slighting4275/frontendcraft on GitHub, branch main, for my Codex user account. Install missing skills only. Keep existing copies. Read the repository README's "Verify an installation" section and use a temporary source checkout if needed. Report both paths and how to invoke each skill in a new session.
```

If the installer is unavailable, ask Codex to fetch either public repository and copy the two whole skill folders to its user skill directory.

### Claude Code

```text
Install FrontendCraft and ChromeExtensions for my Claude Code user account. Fetch branch main from https://github.com/Slighting4275/frontendcraft, then copy the complete skills/FrontendCraft and skills/ChromeExtensions directories into my Claude Code user skill directory. Keep existing copies. Follow "Verify an installation" in the repository README, then report both paths and their available slash commands.
```

### Antigravity (agy)

```text
Install FrontendCraft and ChromeExtensions for my Antigravity user account. Fetch branch main from https://github.com/Slighting4275/frontendcraft. Find the global skill directory used by my current Antigravity installation. Copy the complete skills/FrontendCraft and skills/ChromeExtensions directories there, preserving existing copies. Follow "Verify an installation" in the repository README and report both paths and how to invoke the skills in agy.
```

Antigravity's App and CLI document `~/.gemini/config/skills` as their shared global skill directory. In an open `agy` session you can run `/skills reload` to pick up newly installed skills. [Antigravity skills documentation](https://antigravity.google/docs/skills)

## Manual installation

Clone the [GitHub repository](https://github.com/Slighting4275/frontendcraft) or [GitLab repository](https://gitlab.com/Slighting4275/frontendcraft), or download and extract a repository ZIP. Copy the complete folders from `skills/`, one folder per skill. Each folder should contain its own `SKILL.md`, workflows, and supporting files.

| Agent | Example user skill directory |
| --- | --- |
| Codex | `~/.agents/skills` on Linux. `%USERPROFILE%\.agents\skills` on Windows. |
| Claude Code | `~/.claude/skills` on Linux. `%USERPROFILE%\.claude\skills` on Windows. |
| Antigravity App and CLI | `~/.gemini/config/skills`, relative to the user's home directory. |
| Other agents | Use the configured skill directory or attach the entire skill folder. |

The [README](https://github.com/Slighting4275/frontendcraft/blob/main/README.md#manual-installation) has copy commands for Linux and Windows PowerShell. Claude Code lists loaded skills in its `/` menu. [Claude Code skills documentation](https://code.claude.com/docs/en/skills)

## Verify

Run these from the source checkout or extracted repository directory. Pass the parent directory containing the installed skill folders.

```text
node scripts/VerifyInstall.mjs "<skills-directory>"
node scripts/VerifyInstall.mjs "<skills-directory>" FrontendCraft
node scripts/VerifyInstall.mjs "<skills-directory>" ChromeExtensions
```

Use the first command when both are installed and a named command for a standalone install. The verifier checks package files and local references, including the packaged offline archive for FrontendCraft. With file-only access, compare the installed folder with `skills/` in the source and check that its workflow links resolve.

In a fresh session, ask the agent to confirm that it can load the installed skills. If it reads files directly, ask it to open `skills/FrontendCraft/SKILL.md` or `skills/ChromeExtensions/SKILL.md` from the checkout and follow the links for the task.
