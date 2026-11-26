# ipsw-skill

> [!IMPORTANT]
> The ipsw agent skill has moved into the [ipsw](https://github.com/blacktop/ipsw) repository, at
> [`skills/ipsw`](https://github.com/blacktop/ipsw/tree/master/skills/ipsw). It is now built into
> the `ipsw` binary, so the skill always matches the version of ipsw that installed it. This
> repository is archived and receives no further updates.

## Install the skill

[Install ipsw](https://github.com/blacktop/ipsw#install) (`brew install blacktop/tap/ipsw` on
macOS), then install the skill bundled with it:

```bash
ipsw skill install                 # ~/.agents/skills (Codex and other agents)
ipsw skill install --agent claude  # Claude Code
ipsw skill install --local         # only the current project
```

Re-run `ipsw skill install` after upgrading ipsw.

The same skill also installs through the usual agent tools, straight from the ipsw repository:

```bash
# skills.sh
npx skills add blacktop/ipsw --skill ipsw

# Claude Code plugin
claude plugin marketplace add blacktop/ipsw --sparse .claude-plugin skills
claude plugin install ipsw@ipsw

# Codex plugin
codex plugin marketplace add blacktop/ipsw --sparse .claude-plugin --sparse skills
codex plugin add ipsw@ipsw
```

Pick one install method per agent. An agent that finds the skill twice, for example as a plugin
and as a standalone copy, loads both.

## If you installed from this repository

| Installed with | What happens now | To switch |
|---|---|---|
| Claude Code plugin (`ipsw@ipsw-skill`) | Keeps working. This marketplace now fetches the plugin from `skills/` in blacktop/ipsw | Optional: `claude plugin uninstall ipsw@ipsw-skill`, then install `ipsw@ipsw` as above |
| Codex plugin (`ipsw@ipsw-skill`) | Keeps working, the same way | Optional: `codex plugin remove ipsw@ipsw-skill`, then add `ipsw@ipsw` as above |
| skills.sh (`npx skills add .../ipsw-skill`) | Stays at 2.0.0 | `npx skills add blacktop/ipsw --skill ipsw` replaces it |
| Gemini CLI (`gemini skills install`) | Stays at 2.0.0 | `gemini skills install https://github.com/blacktop/ipsw --path skills/ipsw` |
| A manual copy, Antigravity, or Pi | Stays at 2.0.0 | Remove the old copy or package, then use `ipsw skill install` |

## License

MIT
