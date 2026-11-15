# Flow Logix Agent Skills

[Agent Skills](https://agentskills.io) for the [Flow Logix](https://github.com/flowlogix/flowlogix) ecosystem: base-pom and the other parent POMs, depchain dependency chains, the starter archetype, and the web and CLI starters.

## Skills

| Skill | Covers |
|-------|--------|
| [`flowlogix-new-project`](flowlogix-new-project/SKILL.md) | Creating new Jakarta EE projects (Payara, GlassFish or no server) with JStarter. Uses the web starter at start.flowlogix.com, the `jstarter` CLI, or the `com.flowlogix.archetypes:starter` Maven archetype. Includes options such as Shiro, OmniFaces, PrimeFaces, a JPA lazy data model and Arquillian tests. |
| [`flowlogix-base-pom`](flowlogix-base-pom/SKILL.md) | Configuring, upgrading and troubleshooting builds on the Flow Logix parent POMs (base-pom, infra-pom, payara-pom, glassfish-pom) and `com.flowlogix.depchain` dependency chains. Covers properties, profiles (server-local, server-docker, coverage), JaCoCo, Arquillian, Testcontainers, `server:dev` and adopting a parent in an existing project. |

## Layout

Each skill is a self-contained directory:

```
<skill-name>/
├── SKILL.md       # Required: frontmatter (name, description) and instructions
├── references/    # Optional: detailed docs loaded on demand
├── scripts/       # Optional: helper scripts
└── evals/         # Test cases (prompt, graders, fixture files)
```

There is no root-level index file. Agents discover skills by scanning for `<skill-name>/SKILL.md`, so this README is for humans only.

## Installation

Copy or symlink the skill directories into your agent's skills location, for example:

```sh
cp -R flowlogix-new-project flowlogix-base-pom ~/.claude/skills/
```

Or use the [`skills`](https://github.com/vercel-labs/skills) CLI:

```sh
npx skills add flowlogix/skills
```

## Evals

Each `evals/<case>/` directory holds a `prompt.md`, a `case.yaml`, markdown graders in `graders/`, and optional fixtures (`files/`, `place-files.sh`).

## License

[Apache License 2.0](LICENSE)
