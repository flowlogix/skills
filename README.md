# Flow Logix Agent Skills

[Agent Skills](https://agentskills.io) by [Flow Logix](https://flowlogix.com), for any company or product.
Your coding agent creates projects and maintains their builds without generating boilerplate in the first place.  
Part of Flow Logix: No-Boilerplate Java. Documentation: [docs.flowlogix.com/skills](https://docs.flowlogix.com/skills)

## Installation

Run one of these in your project.

With the [GitHub CLI](https://cli.github.com) 2.90 or newer, which asks which coding agents to install for:

```sh
gh skill install flowlogix/skills --all
```

With [Node.js](https://nodejs.org) 22.20 or newer, using the [`skills`](https://github.com/vercel-labs/skills) CLI:

```sh
npx skills add flowlogix/skills
```

With neither, see the [documentation](https://docs.flowlogix.com/skills#section-installation).

Or ask your coding agent: "Install the skills from https://github.com/flowlogix/skills".

As a Claude Code plugin:

```sh
claude plugin marketplace add flowlogix/skills
claude plugin install jstarter@flowlogix
```

## Plugins

| Plugin | Skills |
|--------|--------|
| [`jstarter`](plugins/jstarter) | [`flowlogix-new-project`](plugins/jstarter/skills/flowlogix-new-project/SKILL.md) and [`flowlogix-base-pom`](plugins/jstarter/skills/flowlogix-base-pom/SKILL.md): generate no-boilerplate Java projects, and keep their Maven builds small |

## Layout

Each plugin is for coding agents that support [Agent Plugins](https://agent-plugins.org) (`plugin.json`) and for Claude Code (`.claude-plugin/`). Each of its skills is a self-contained directory:

```
plugins/<plugin>/
├── README.md
├── plugin.json
├── .claude-plugin/
└── skills/<skill-name>/
    ├── SKILL.md       # Required: frontmatter (name, description) and instructions
    ├── references/    # Optional: detailed docs loaded on demand
    └── evals/         # Test cases (prompt and graders)
```

The skills are also published for [discovery](https://github.com/cloudflare/agent-skills-discovery-rfc) on docs.flowlogix.com. When a skill changes, raise `version` in both of its plugin's `plugin.json` files, and update the published copy in [docs-template](https://github.com/flowlogix/docs-template) with its `scripts/WellKnown.groovy`.

## Evals

Each `evals/<case>/` directory holds a `prompt.md`, a `case.yaml` and markdown graders in `graders/`.

## License

[Apache License 2.0](LICENSE)
