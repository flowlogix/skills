# JStarter

Generate no-boilerplate Java projects, with tests and CI ready to go, and keep their Maven builds small. These [Agent Skills](https://agentskills.io) use the JStarter project generator (web, CLI and Maven archetype), the base-pom family of parent POMs and depchain dependency chains, by [Flow Logix](https://github.com/flowlogix/flowlogix). They specialize in Jakarta EE and Quarkus, but are not limited to them, and work for any company or product.

Install it in Claude Code:

```text
/plugin install jstarter --marketplace flowlogix/skills
```

See the [documentation](https://docs.flowlogix.com/skills) for other coding agents.

## Skills

| Skill | Covers |
|-------|--------|
| [`flowlogix-new-project`](skills/flowlogix-new-project/SKILL.md) | Creating new Java projects with a ready-made Maven build (tests, coverage, checkstyle, Maven wrapper, Dependabot) with JStarter, specializing in Jakarta EE and Quarkus (Payara, GlassFish, Quarkus or no server). Uses the web starter at start.flowlogix.com, the `jstarter` CLI, or the `com.flowlogix.archetypes:starter` Maven archetype. Includes options such as Shiro, OmniFaces, PrimeFaces, a JPA lazy data model and Arquillian tests. |
| [`flowlogix-base-pom`](skills/flowlogix-base-pom/SKILL.md) | Configuring, upgrading and troubleshooting Maven builds that let a parent POM carry the build, on the base-pom family (base-pom, infra-pom for any Java project, payara-pom, glassfish-pom for Jakarta EE servers, quarkus-pom for Quarkus) and `com.flowlogix.depchain` dependency chains. Covers properties, profiles (server-local, server-docker, native, coverage), JaCoCo, Arquillian, Testcontainers, `server:dev` and adopting a parent in an existing project. |

## What the skills do

The skills are instructions. They run nothing by themselves, collect no data and need no account. While following them, an agent may, with the permissions the user gives it:

- download a project from start.flowlogix.com, sending it the project's options, such as its Maven coordinates
- install the `jstarter` CLI once, if the user agrees, as below
- run `jstarter` or Maven
- look up versions on Maven Central, and rules and scripts on GitHub
- change files in the user's project

### Optional set-up: the CLI

If the `jstarter` CLI is missing, the agent asks before installing it. It uses tools the user already has, and tries these in order:

| Package | Source | Command |
|---------|--------|---------|
| `jstarter` | Homebrew tap [`flowlogix/tap`](https://github.com/flowlogix/homebrew-tap) | `brew install flowlogix/tap/jstarter` |
| `jstarter` | Flow Logix APT repository, `dl.flowlogix.com/apt/jstarter` | `apt-get install jstarter` |
| `jstarter` | Flow Logix DNF repository, `dl.flowlogix.com/dnf/jstarter` | `dnf install jstarter` |
| `jstarter` | Flow Logix JBang catalog, `flowlogix` | `jbang app install jstarter@flowlogix` |

These install the current release. Without the CLI, the project comes from start.flowlogix.com instead. APT and DNF are used only as root or with a `sudo` that needs no password. They first add the repository and its signing key, from the files in [`references/packages`](skills/flowlogix-new-project/references/packages), which stay on the system so that updates work. See also the [install instructions](https://docs.flowlogix.com/jstarter-cli#section-install).

See the [privacy policy](https://docs.flowlogix.com/privacy).

## License

[Apache License 2.0](https://github.com/flowlogix/skills/blob/main/LICENSE)
