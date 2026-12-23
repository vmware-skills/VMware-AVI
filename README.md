<!-- mcp-name: io.github.vmware-skills/vmware-avi -->

MCP onboarding: [positioning, connections, safety and audit](https://github.com/vmware-skills/marketplace/blob/main/docs/mcp-guide.md).

# VMware-AVI

<!-- weekly-highlights:2026-12-07:start -->
## This week — 7–13 December 2026

Based on main and published releases at the time of this update.

- Merged but not yet published: version 2.5.3 raises the Python floor to >=3.11.5 and constrains Soup Sieve to >=4.0,<5.0 for the avisdk/Beautiful Soup dependency chain.
- The latest GitHub release remains 2.5.2, which still allowed Python 3.10 and an unpatched Soup Sieve. 2.5.3 is prepared on main but has no published package yet.

See [release notes](RELEASE_NOTES.md) for details.
<!-- weekly-highlights:2026-12-07:end -->

<a id="readme-overview"></a>

Investigate and manage AVI / NSX Advanced Load Balancer services.

English · [简体中文](https://github.com/vmware-skills/VMware-AVI/blob/main/README-CN.md)

Community-maintained · MIT · Not an official VMware/Broadcom product.

[![24-second illustrative investigation demo](https://raw.githubusercontent.com/vmware-skills/marketplace/main/assets/demos/vmware-skills-en.gif)](https://github.com/vmware-skills/marketplace/releases/download/demos-2026-11-13-operations/vmware-skills-en.mp4)

Synthetic-data GIF; video includes redacted historical screenshots. [Download the AI-narrated family introduction (~3 min)](https://github.com/vmware-skills/marketplace/releases/download/demos-2026-11-13-operations/vmware-skills-en.mp4)

<a id="readme-capabilities-and-workflows"></a>

## Why use it?

- Inspect virtual services, pools and service engines.
- Use health and certificate evidence for troubleshooting.
- Coordinate supported AKO operations.

<a id="readme-quick-start"></a>

## Get started

Install the published CLI and inspect its commands:

```sh
uv tool install vmware-avi==2.5.3
vmware-avi --help
```

Requires uv and Python >=3.11.5. Configure targets and credentials locally before remote queries. [Setup guide](https://github.com/vmware-skills/VMware-AVI/blob/main/skills/vmware-avi/references/setup-guide.md).

One-click installs, after local setup: [Claude Desktop extension (.mcpb)](https://github.com/vmware-skills/VMware-AVI/releases/download/v2.5.3/vmware-avi-2.5.3.mcpb) · [Install in VS Code](https://insiders.vscode.dev/redirect/mcp/install?name=vmware-avi&config=%7B%22type%22%3A%22stdio%22%2C%22command%22%3A%22uvx%22%2C%22args%22%3A%5B%22--from%22%2C%22vmware-avi%3D%3D2.5.3%22%2C%22vmware-avi-mcp%22%5D%7D). Both run the same pinned 2.5.3 server. The desktop extension starts with read-only tools; change *Tools to offer* to `all` for writes.

For agent-host installation, use the [setup guide](https://github.com/vmware-skills/VMware-AVI/blob/main/skills/vmware-avi/references/setup-guide.md) and [Cursor, Codex, Gemini CLI, Cline and local-model examples](https://github.com/vmware-skills/marketplace/blob/main/docs/agent-hosts.md).

Choose a model with the [shared model-fit workflow](https://github.com/vmware-skills/marketplace/blob/main/model-fit/RUNNER.md): compare the same tasks, review quality and safety, then select the smallest tested passing configuration per task group; this is not a production guarantee.

<a id="readme-safety-and-audit"></a>

## Know the boundaries

Includes load-balancer configuration and AKO writes. Controller permissions, local Policy and documented confirmation boundaries apply.

<a id="readme-mcp-configuration"></a> <a id="readme-troubleshooting"></a> <a id="readme-reference"></a>

## Go deeper

- [Capabilities](https://github.com/vmware-skills/VMware-AVI/blob/main/skills/vmware-avi/references/capabilities.md)
- [CLI reference](https://github.com/vmware-skills/VMware-AVI/blob/main/skills/vmware-avi/references/cli-reference.md)
- [Agent guardrails](https://github.com/vmware-skills/VMware-AVI/blob/main/skills/vmware-avi/references/agent-guardrails.md)
- [Detailed usage and architecture](https://github.com/vmware-skills/VMware-AVI/blob/main/skills/vmware-avi/references/detailed-guide.md)
- [MCP launch configuration](https://github.com/vmware-skills/VMware-AVI/blob/main/.mcp.json)
- [Canonical skill instructions](https://github.com/vmware-skills/VMware-AVI/blob/main/skills/vmware-avi/SKILL.md)

<a id="readme-companion-skills"></a>

Part of [VMware Skills](https://github.com/vmware-skills/marketplace): 15 skills, 14 MCP servers and one shared Policy library. If it helps your work, star the family portal.

<a id="readme-license"></a>

[Issues and feedback](https://github.com/vmware-skills/VMware-AVI/issues) · [MIT](https://opensource.org/license/mit/)

Testing: [local tests and validation boundaries](TESTING.md).
