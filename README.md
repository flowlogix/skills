# Flow Logix Agent Skills

[Agent Skills](https://agentskills.io) for creating and maintaining Java projects built with Maven, for any company or product, using tools by [Flow Logix](https://github.com/flowlogix/flowlogix): the JStarter project generator (web, CLI and Maven archetype), the base-pom family of parent POMs, and depchain dependency chains. They specialize in Jakarta EE and Quarkus, but are not limited to them.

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

With neither, download them. Most coding agents read `.agents/skills`. For Claude Code, use `.claude/skills` instead:

```sh
SKILLS=.agents/skills
mkdir -p $SKILLS && curl -fsSL https://github.com/flowlogix/skills/archive/main.tar.gz |
    tar -xz -C $SKILLS --strip-components 2 skills-main/skills
```

Or ask your coding agent: "Install the skills from https://github.com/flowlogix/skills".

As a Claude Code plugin:

```sh
claude plugin marketplace add flowlogix/skills
claude plugin install flowlogix@flowlogix
```

## Skills

| Skill | Covers |
|-------|--------|
| [`flowlogix-new-project`](skills/flowlogix-new-project/SKILL.md) | Creating new Java projects with a ready-made Maven build (tests, coverage, checkstyle, Maven wrapper, Dependabot) with JStarter, specializing in Jakarta EE and Quarkus (Payara, GlassFish, Quarkus or no server). Uses the web starter at start.flowlogix.com, the `jstarter` CLI, or the `com.flowlogix.archetypes:starter` Maven archetype. Includes options such as Shiro, OmniFaces, PrimeFaces, a JPA lazy data model and Arquillian tests. |
| [`flowlogix-base-pom`](skills/flowlogix-base-pom/SKILL.md) | Configuring, upgrading and troubleshooting Maven builds that let a parent POM carry the build, on the base-pom family (base-pom, infra-pom for any Java project, payara-pom, glassfish-pom for Jakarta EE servers, quarkus-pom for Quarkus) and `com.flowlogix.depchain` dependency chains. Covers properties, profiles (server-local, server-docker, native, coverage), JaCoCo, Arquillian, Testcontainers, `server:dev` and adopting a parent in an existing project. |

## What the skills do

The skills are instructions and one small Java program. They run nothing by themselves, collect no data and need no account. While following them, an agent may, with the permissions the user gives it:

- download a project from start.flowlogix.com, sending it the project's options, such as its Maven coordinates
- run `jstarter`, Maven or the bundled `StarterUrl.java`, which only prints a URL
- look up versions on Maven Central, and rules and scripts on GitHub
- change files in the user's project

## Layout

The repository is a plugin for coding agents that support [Agent Plugins](https://agent-plugins.org) (`plugin.json`) and for Claude Code (`.claude-plugin/`). Each skill is a self-contained directory:

```
skills/<skill-name>/
├── SKILL.md       # Required: frontmatter (name, description) and instructions
├── references/    # Optional: detailed docs loaded on demand
├── scripts/       # Optional: helper scripts
└── evals/         # Test cases (prompt, graders, fixture files)
```

`scripts/WellKnown.groovy` publishes the skills for [discovery](https://github.com/cloudflare/agent-skills-discovery-rfc) on docs.flowlogix.com. Run it with [Groovy](https://groovy-lang.org) when a skill changes, with a checkout of [docs-template](https://github.com/flowlogix/docs-template), and commit the result there:

```sh
groovy scripts/WellKnown.groovy ../docs-template/assets/.well-known/agent-skills
```

## Evals

Each `skills/<skill-name>/evals/<case>/` directory holds a `prompt.md`, a `case.yaml`, markdown graders in `graders/`, and optional fixtures (`files/`, `place-files.sh`).

## License

[Apache License 2.0](LICENSE)
