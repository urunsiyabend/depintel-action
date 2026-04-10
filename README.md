# depintel-action

GitHub Action for [depintel](https://github.com/urunsiyabend/depintel) — Maven
dependency intelligence CLI.

Installs depintel and runs it against your Maven project. Supports all depintel
commands: `audit`, `conflicts`, `why`, `list`, `tree`, `bump`.

## Usage

### Audit for CVEs

```yaml
- uses: urunsiyabend/depintel-action@v1
  with:
    command: audit
    severity: high
```

### Score dependency conflicts

```yaml
- uses: urunsiyabend/depintel-action@v1
  with:
    command: conflicts
    severity: high
```

### Preview a version bump

```yaml
- uses: urunsiyabend/depintel-action@v1
  with:
    command: bump
    artifact: com.google.guava:guava
    bump-to: 33.0-jre
```

### Analyze a remote project

```yaml
- uses: urunsiyabend/depintel-action@v1
  with:
    command: audit
    pom-url: https://github.com/spring-projects/spring-petclinic
```

### Save JSON output as artifact

```yaml
- uses: urunsiyabend/depintel-action@v1
  with:
    command: audit
    output-format: json
    output-file: depintel-audit.json
    fail-on-findings: false

- uses: actions/upload-artifact@v4
  with:
    name: depintel-report
    path: depintel-audit.json
```

### Full workflow example

```yaml
name: Dependency Check
on: [push, pull_request]

jobs:
  depintel:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17

      - uses: urunsiyabend/depintel-action@v1
        with:
          command: audit
          severity: high

      - uses: urunsiyabend/depintel-action@v1
        with:
          command: conflicts
          severity: high
```

## Inputs

| Input | Description | Default |
|-------|-------------|---------|
| `command` | Command to run: `audit`, `conflicts`, `why`, `list`, `tree`, `bump` | `audit` |
| `pom` | Path to pom.xml or project directory | `.` |
| `pom-url` | GitHub URL to analyze remotely (alternative to `pom`) | |
| `severity` | Minimum severity filter: `low`, `medium`, `high`, `critical` | |
| `artifact` | Artifact for `why`/`bump` commands (e.g. `com.google.guava:guava`) | |
| `bump-to` | Target version for `bump` command | |
| `group` | Filter by groupId prefix (`conflicts` command) | |
| `module` | Focus on a specific module in multi-module projects | |
| `include-test` | Include test-scope dependencies in audit | `false` |
| `output-format` | Output format: `text`, `json` | `text` |
| `output-file` | Write output to this file path | |
| `fail-on-findings` | Fail the step when HIGH/CRITICAL findings exist | `true` |
| `version` | depintel version to install (e.g. `v0.1.0`) | `latest` |

## Outputs

| Output | Description |
|--------|-------------|
| `exit-code` | Exit code from depintel (0=clean, 2=findings) |
| `output-file` | Path to the output file, if `output-file` was set |
| `finding-count` | Number of findings (from JSON output) |

## Exit codes

| Code | Meaning |
|------|---------|
| 0 | Clean — no findings above the severity threshold |
| 1 | Error — bad input, network failure, Maven error |
| 2 | Findings — at least one HIGH/CRITICAL finding (only fails if `fail-on-findings: true`) |

## Requirements

The runner must have Maven (`mvn`) available. Use `actions/setup-java` to ensure
JDK and Maven are installed.

## License

MIT
