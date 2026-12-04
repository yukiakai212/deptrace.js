# @yukiakai/deptrace

Dependency auditing and upgrade planning for JavaScript and TypeScript projects.

`@yukiakai/deptrace` helps identify:

- Vulnerable dependencies
- Available upgrades
- Upgrade blockers
- Dependency transparency information
- Root dependencies responsible for vulnerable dependency chains

Unlike traditional vulnerability scanners, deptrace does not rely on
advisory-level upgrade suggestions alone.

For each vulnerable dependency, deptrace traces the dependency graph
back to the root dependencies that introduce it and evaluates whether
an upgrade actually removes the vulnerable package from the resolved
dependency tree.

This helps avoid remediation recommendations that appear valid but
still leave vulnerable dependencies reachable after installation.

## Installation

```bash
npm install --global @yukiakai/deptrace
```

Then run:

```bash
deptrace --help
```

Or run it without a global installation:

```bash
npx @yukiakai/deptrace --help
```

## Commands

### `deptrace security`

Analyze project dependencies for known vulnerabilities.

```bash
deptrace security
```

### `deptrace latest`

Analyze available dependency upgrades. Its default minimum release
age is `7d`; use `--minimum-release-age` to change it.

```bash
deptrace latest
```

Each invocation audits one project. To audit multiple packages in a monorepo,
run the command once for each package directory.

## Common usage

Audit the current project:

```bash
deptrace security
```

Audit a package below the current directory:

```bash
deptrace latest --project-directory packages/api
```

Include prerelease versions while evaluating upgrades:

```bash
deptrace latest --include-prerelease
```

Write a JSON report:

```bash
deptrace security --output-format json > report.json
```

## Options

| Option                                       | Description                                                                                                                                 |
| -------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `-d, --project-directory <directory>`        | Project directory to audit. Defaults to `.`.                                                                                                |
| `--lock-file-directory <directory>`          | Directory containing the lock file and, when applicable, the workspace root.                                                                |
| `--use-lock-file`                            | Build the dependency tree from a supported lock file. Requires `--lock-file-directory`.                                                     |
| `--workspace-package-manager <manager>`      | Package manager used to resolve workspace dependencies. Defaults to `none`; `npm` is currently supported. Requires `--lock-file-directory`. |
| `--output-format <format>`                   | Report format: `console` (default) or `json`.                                                                                               |
| `--show-transparency`                        | Show dependency transparency information in console output.                                                                                 |
| `--allow-external-sources`                   | Allow non-registry dependency sources in dependency chains.                                                                                 |
| `--include-prerelease`                       | Include prerelease versions in upgrade evaluation.                                                                                          |
| `--minimum-release-age <age>`                | Minimum age for releases considered during upgrade evaluation. Defaults to `7d` for `latest` and `0s` for `security`.                       |
| `--follow-transitive-dependencies <type...>` | Dependency types to follow transitively: `production`, `peer`, or `optional`. Defaults to `production`.                                     |

## Lock files and workspaces

`--project-directory` identifies the package being audited. In a monorepo,
the lock file and workspace metadata commonly live at a different directory,
usually the repository root. Use `--lock-file-directory` for that location.

Use a lock file as the dependency-tree source:

```bash
deptrace security \
  --project-directory packages/api \
  --lock-file-directory . \
  --use-lock-file
```

Resolve npm workspace dependencies while auditing a package:

```bash
deptrace latest \
  --project-directory packages/api \
  --lock-file-directory . \
  --workspace-package-manager npm
```

`--lock-file-directory` is valid only when `--use-lock-file` is enabled or
a workspace package manager is selected.

## External dependency sources

By default, deptrace applies a dependency source policy that only allows packages resolved from package registries when evaluating upgrade candidates.

Upgrade candidates are excluded if their dependency graphs contain dependencies from disallowed sources, including:

- `git:`
- `file:`
- `directory:`
- `workspace:`
- Remote tarball URLs

This conservative policy helps ensure that recommended upgrades remain reproducible, deterministic, and independent of platform-specific package manager behavior.

To allow upgrade candidates that depend on external sources, enable:

```bash
deptrace latest --allow-external-sources
```

## Output formats

### Console

Human-readable output for local development:

```bash
deptrace latest
```

### JSON

Machine-readable output for CI or other automation:

```bash
deptrace security --output-format json
```

## Release age filtering

New package releases may occasionally contain regressions.

Use release age filtering to avoid recommending versions that were published too recently.

Example:

```bash
deptrace latest --minimum-release-age 7d
```

Supported units:

- `s`
- `m`
- `h`
- `d`

For example: `30m`, `12h`, `7d`, or `30d`.

## Why not `npm audit`?

deptrace focuses on dependency graph remediation rather than advisory reporting.

npm audit may recommend upgrades based on advisory metadata alone.

deptrace evaluates whether a remediation actually removes or patches the vulnerable dependency in the resolved dependency graph before reporting it as a fix candidate.

## License

MIT Yuki Akai
