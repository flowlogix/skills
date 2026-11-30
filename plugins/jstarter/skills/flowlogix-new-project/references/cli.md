# CLI: JStarter

`jstarter` is the command line client of JStarter, the project generator at start.flowlogix.com.
It sends the options to the generator, so the generator alone decides which
values are valid and the result matches the web page. Source: github.com/flowlogix/apps →
`starter-generator/cli` (artifact `starter-cli`).

## Getting it

"Route 1: the CLI" in `SKILL.md` says when to install it (only after the user agrees), and what to do when a method fails or is denied.

Check what is there, with exactly this, on its own (missing tools make it exit non-zero, which is fine):

```shell
command -v jstarter brew apt-get dnf jbang java; ls ~/.jbang/bin/jstarter; java -version
```

`jstarter` on PATH or as `~/.jbang/bin/jstarter` is already installed. Otherwise, the methods in order:

| Method | Where | Command |
|---|---|---|
| Homebrew (Linux, or macOS on Apple silicon) | system-wide | `brew install flowlogix/tap/jstarter` |
| APT, DNF | system-wide | see "APT and DNF" below |
| JBang, with Java 25 or newer | per-user | `jbang app install jstarter@flowlogix` |

https://docs.flowlogix.com/jstarter-cli#section-install is the authority on supported platforms and install
commands. Run each command on its own, not chained to other steps.

### APT and DNF

These add the Flow Logix package repository and its signing key, both of which come with this skill, in
`references/packages`. Don't download them. They need root. When already root, leave `sudo -n` out. Otherwise
run `sudo -n true` first, and if it fails, go on to the next method. Never ask for a password, or pass one to
`sudo`. The other methods don't need `sudo`, so don't use it with them. Run these from this skill's directory.

APT, for Debian 12 or Ubuntu 22.04 and newer:

```shell
sudo -n install -D -m 644 references/packages/flowlogix.asc /etc/apt/keyrings/flowlogix.asc
sudo -n install -m 644 references/packages/jstarter.list /etc/apt/sources.list.d/jstarter.list
sudo -n apt-get update
sudo -n apt-get install -y jstarter
```

DNF, for RHEL, Rocky Linux or AlmaLinux 9 and newer, Amazon Linux 2023 or Fedora:

```shell
sudo -n install -D -m 644 references/packages/flowlogix.asc /etc/pki/rpm-gpg/RPM-GPG-KEY-flowlogix
sudo -n install -m 644 references/packages/jstarter.repo /etc/yum.repos.d/jstarter.repo
sudo -n dnf install -y jstarter
```

### After installing


Check the install with `jstarter --help`. If JBang's isn't found on PATH, call it as `~/.jbang/bin/jstarter`.
Don't install Java, JBang or a package manager for this.
`jstarter` itself is not available from SDKMAN! yet.

It validates input, refuses to overwrite an existing directory, unpacks the project and makes `mvnw`
executable.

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
| `--json` | on success, print only a JSON object (see "JSON output" below). With `--help`, the options and their defaults |
| `-h, --help`, `-V, --version` | |

Options left out take the generator's defaults ("Parameters" in `SKILL.md` says where they come
from). There is one option per archetype property, generated from the archetype's descriptor, so
`--help` on the installed version is the authoritative list, defaults included. `--help --json` gives the
same list for reading one value, such as `jstarter --help --json | jq -r .baseType.default`.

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

With `--json`, the CLI prints only a JSON object on success, without progress messages.

| Field | Content |
|---|---|
| `projectDir` | absolute path of the project |
| `curlCommand` | command that downloads the project, only with `--dry-run` |
| `unpackCommand` | command that unpacks the download, only with `--dry-run` |
| `nextStep` | command that builds and verifies the project |

The fields are in the order their commands run. With `--dry-run` nothing is generated, so run
`curlCommand` and `unpackCommand` before `nextStep`, from the same directory. The commands are for a
POSIX shell.

With `--help --json`, the object has one entry for each option of the generator, under the option's name
without `--`:

| Field | Content |
|---|---|
| `default` | value the generator uses when the option is left out |
| `pattern` | regular expression the value has to match |
| `flag` | `true` for a true or false option |

Fields that don't apply are left out. `package` has no `default`, since it is `<group>.<artifact>`. It fails
with exit code 1 if the generator can't be reached, or with `--archetypeVersion`, whose defaults aren't known.

Errors are plain text on stderr, with nothing on stdout, and the exit codes below.

## Exit codes

| Code | Meaning | What to do |
|---|---|---|
| 0 | project created (or curl printed with `--dry-run`) | |
| 1 | target directory exists, generator failed, or generator unreachable | pick another `--artifact`/`--output-dir` (don't delete the user's directory without asking). On a network error fall back to `--dry-run` and let the user run it |
| 2 | invalid input, rejected by the CLI or the generator | read the message, fix the value — the generator's validation rules are under "Parameters" in `SKILL.md` |
