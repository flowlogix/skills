# CLI: JStarter

`jstarter` is the command line client of JStarter, the project generator at start.flowlogix.com.
It sends the options to the generator, so the generator alone decides which
values are valid and the result matches the web page. Source: github.com/flowlogix/apps →
`starter-generator/cli` (artifact `starter-cli`).

## Getting it

Check first: `command -v jstarter`. It is distributed through Homebrew, APT and DNF repositories, and
JBang. The commands for each platform are on https://docs.flowlogix.com/jstarter-cli#section-install. It
is not available from SDKMAN! yet. If it isn't installed, offer to install it with the package manager
the user already has, and install it once they agree. If they'd rather not, Route 2 (curl) in
`SKILL.md` gives the same project.

## Usage

```
jstarter [options]
```

| Option | Meaning |
|---|---|
| `-g, --group <id>` | Maven groupId |
| `-a, --artifact <id>` | artifactId and project directory name |
| `-p, --package <package>` | base Java package, `<group>.<artifact>` when left out |
| `--archetypeVersion <version>` | archetype version |
| `--baseType`, `--packagingType`, `--projectName <value>` | archetype properties, one option each |
| `--jar`, `--war`, `--ear` | same as `--packagingType=<value>`, one at most, and not with `--packagingType` |
| `--base`, `--infra`, `--quarkus` | same as `--baseType=<value>`, one at most, and not with `--baseType` |
| `--projectVersion <value>` | the archetype's `version` (renamed: `--version` prints the CLI's version) |
| `--useShiro[=<true\|false>]` and the other `use*` flags | bare flag means `true` |
| `-o, --output-dir <dir>` | where the project directory is created, `.` by default |
| `--generator-url <url>` | generator to call, `https://start.flowlogix.com/sg/` by default |
| `--dry-run` | print the equivalent curl command, with only the options given, and exit |
| `--json` | on success, print only a JSON object (see "JSON output" below) |
| `-h, --help`, `-V, --version` | |

Options left out take the generator's defaults ("Parameters" in `SKILL.md` says where they come
from). There is one option per archetype property, generated from the archetype's descriptor, so
`--help` on the installed version is the authoritative list, defaults included.

A bare boolean flag means `true`, so turning a feature **off** always needs an explicit value:
`--usePrimeFaces=false`.

## Examples

```shell
# All defaults, in ./orders
jstarter -g com.acme -a orders

# Backend jar on the minimal infra parent, no UI libraries, into ~/src
jstarter -g com.acme -a billing \
  --infra --jar \
  --usePrimeFaces=false --useLazyModel=false --useArquillianGraphene=false \
  -o ~/src

# Show the request without calling the generator (useful when the generator can't be reached from here)
jstarter -g com.acme -a orders --dry-run

# Quarkus project with the default features
jstarter -g com.acme -a orders --quarkus
```

On success it prints the created path and `cd <dir> && ./mvnw verify`. Run that to confirm.

## JSON output

With `--json`, the CLI prints only a JSON object on success, without progress messages. Needs 0.5.8 or
later (`jstarter --version`): older native executables print `{}`.

| Field | Content |
|---|---|
| `projectDir` | absolute path of the project |
| `curlCommand` | command that downloads the project, only with `--dry-run` |
| `unpackCommand` | command that unpacks the download, only with `--dry-run` |
| `nextStep` | command that builds and verifies the project |

The fields are in the order their commands run. With `--dry-run` nothing is generated, so run
`curlCommand` and `unpackCommand` before `nextStep`, from the same directory. The commands are for a
POSIX shell. Errors are plain text on stderr, with nothing on stdout, and the exit codes below.

## Exit codes

| Code | Meaning | What to do |
|---|---|---|
| 0 | project created (or curl printed with `--dry-run`) | |
| 1 | target directory exists, generator failed, or generator unreachable | pick another `--artifact`/`--output-dir` (don't delete the user's directory without asking). On a network error fall back to `--dry-run` and let the user run it |
| 2 | invalid input, rejected by the CLI or the generator | read the message, fix the value — the generator's validation rules are under "Parameters" in `SKILL.md` |
