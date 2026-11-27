# Flow Logix Agent Skills

[Agent Skills](https://agentskills.io) for creating and maintaining Java projects built with Maven, using tools by [Flow Logix](https://github.com/flowlogix/flowlogix): the JStarter project generator (web, CLI and Maven archetype), the base-pom family of parent POMs, and depchain dependency chains. They specialize in Jakarta EE and Quarkus, but are not limited to them.

## Skills

| Skill | Covers |
|-------|--------|
| [`flowlogix-new-project`](flowlogix-new-project/SKILL.md) | Creating new Java projects with a ready-made Maven build (tests, coverage, checkstyle, Maven wrapper, Dependabot) with JStarter, specializing in Jakarta EE and Quarkus (Payara, GlassFish, Quarkus or no server). Uses the web starter at start.flowlogix.com, the `jstarter` CLI, or the `com.flowlogix.archetypes:starter` Maven archetype. Includes options such as Shiro, OmniFaces, PrimeFaces, a JPA lazy data model and Arquillian tests. |
| [`flowlogix-base-pom`](flowlogix-base-pom/SKILL.md) | Configuring, upgrading and troubleshooting Maven builds that let a parent POM carry the build, on the base-pom family (base-pom, infra-pom for any Java project; payara-pom, glassfish-pom for Jakarta EE servers) and `com.flowlogix.depchain` dependency chains. Covers properties, profiles (server-local, server-docker, coverage), JaCoCo, Arquillian, Testcontainers, `server:dev` and adopting a parent in an existing project. |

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

Or use the [`skills`](https://github.com/vercel-labs/skills) CLI:

```sh
npx skills add flowlogix/skills
```

## Evals

Each `evals/<case>/` directory holds a `prompt.md`, a `case.yaml`, markdown graders in `graders/`, and optional fixtures (`files/`, `place-files.sh`).

## License

[Apache License 2.0](LICENSE)
