# Python Template

A template for a Python application. It uses the `src` layout, `uv` for the environment, `ruff` with every rule enabled, `pyrefly` for types, and `pytest`. It starts from [github-project-template](https://github.com/tabmadi/github-project-template), so it has the same hooks, quality gate, and documentation convention.

## Stack

| Tool | Owns |
| --- | --- |
| [Python](https://www.python.org) | The interpreter |
| [uv](https://docs.astral.sh/uv) | The environment, the lock file, and running code |
| [ruff](https://docs.astral.sh/ruff) | Lint and format |
| [pyrefly](https://pyrefly.org) | The type check and the editor language server |
| [pytest](https://pytest.org) | Tests |
| [Nix](https://nixos.org) with flakes | Tool versions, the dev shell, and the sandboxed checks |
| [uv2nix](https://github.com/pyproject-nix/uv2nix) | The locked environment for the checks |
| [tabkit](https://github.com/tabmadi/tabkit) | The shared dev shell, git hooks, and checks, and the rules for prose, comments, and ADRs |
| [just](https://just.systems) | Tasks |
| [Zed](https://zed.dev) | The supported editor, with project settings in `.zed/` |
| [git-hooks.nix](https://github.com/cachix/git-hooks.nix) | Git hooks |
| [cocogitto](https://docs.cocogitto.io) | Conventional Commits checks |
| [rumdl](https://github.com/rvben/rumdl) | Markdown lint |
| [dprint](https://dprint.dev) | JSON, TOML, and YAML format |
| [gitleaks](https://github.com/gitleaks/gitleaks) | Secret scan |
| [Renovate](https://docs.renovatebot.com) | Updates to the pinned versions |

## Getting started

1. Install [Nix](https://nixos.org/download) and enable flakes. For the editor, also install [Zed](https://zed.dev), and [direnv](https://direnv.net) with [nix-direnv](https://github.com/nix-community/nix-direnv). direnv enters the dev shell on `cd`, and Zed loads it through direnv.
2. Clone the repo and enter the dev shell. The first entry downloads every tool and installs the git hooks:

   ```bash
   git clone git@github.com:tabmadi/python-template.git
   cd python-template
   nix develop
   ```

3. Install the locked environment, then run the app:

   ```bash
   just setup
   just run
   ```

4. Call it from another terminal:

   ```bash
   curl http://localhost:8080/health
   ```

A wheel with native code, such as `numpy`, works in the dev shell. The shell gives it the C++ runtime and zlib.

## Editor

Open the folder in Zed, and run `direnv allow` once. Zed suggests its Nix extension when you open `flake.nix`, so install it once on each machine. Zed then uses the language servers and formatters of the dev shell, formats on save, and lists every recipe under `task: spawn`. Zed loads the dev shell when it opens the folder. After a change to `flake.nix`, open the folder again, so Zed loads the new tools. Any other editor works through the same dev shell.

## Tasks

| Recipe | Does |
| --- | --- |
| `just setup` | Builds the dev shell, installs the locked environment, and installs the git hooks |
| `just run` | Runs the app |
| `just format` | Applies every formatter and every safe lint fix |
| `just lint` | Runs every linter: `lint-py`, `lint-prose`, `lint-md`, `lint-secrets`, `lint-data`, `lint-nix`, and `lint-just` |
| `just test` | Runs the tests |
| `just check` | Runs `lint` and `test`. Run it before you finish a change |
| `just ci` | Runs `nix flake check`, the same command as CI: the tests and every linter. The `pre-push` hook runs it too |

## Layout

```text
.
├── .config/
│   ├── cog.toml      Commit types
│   ├── dprint.json   JSON, TOML, and YAML format rules
│   ├── gitleaks.toml Secret scan rules
│   ├── ruff.toml     Lint and format rules, with every rule enabled
│   ├── rumdl.toml    Markdown rules
│   └── tabkit.toml   Prose rules, and the paths they skip
├── .github/          Issue forms, the CI workflow, Renovate, SECURITY.md, and CODE_OF_CONDUCT.md
├── .zed/             Zed project settings and tasks
├── src/
│   ├── main.py       The entry point. It logs in JSON and stops the server on a signal
│   ├── config.py     The configuration, checked at startup
│   └── server.py     The HTTP routes
├── tests/            The pytest tests
├── docs/adr/         The decisions of the project: foundations, doc conventions, toolchain, and the shared principles
├── template/         What only the template needs: its contract, shared-file list, update guide, and checks
├── .envrc            Enters the dev shell through direnv
├── flake.nix         The dev shell, the git hooks, and the checks
├── flake.lock        The pinned nixpkgs, inputs, and template commit
├── pyproject.toml    The project, its dependencies, and the pytest settings
├── uv.lock           The locked dependencies
├── justfile          Tasks
├── AGENTS.md
├── README.md
└── LICENSE
```

## Configuration

| Variable | Description | Default |
| --- | --- | --- |
| `PORT` | The port the server binds, from 1 to 65535 | `8080` |
| `LOG_LEVEL` | One of `debug`, `info`, `warn`, or `error`, in any case | `info` |

An unset or empty variable takes its default. A bad value stops the app at startup, with the error on standard error.

## Starting a project

Make a new project with Nix. It copies every file except the `template/` folder, which holds what only the template needs. This is the preferred way:

```bash
nix flake new -t github:tabmadi/python-template my-project
```

Then follow these steps:

1. In the new folder, run `git init` and `git add -A`. A flake sees only the files that git tracks.
2. Change `name` in `pyproject.toml` to your own.
3. Run `nix develop`. It installs the git hooks, and each tool downloads on its first use.
4. Pin the template version of the copy with the command that `nix flake new` printed: `just template-pin <commit>`. ADR-0102 describes how a later template version reaches the project.
5. Run `just setup`. It installs the locked environment.
6. Replace the sample service in `src/` with your own code.
7. Rewrite this README for the project, with the sections that ADR-0001 sets for its kind of repo.
8. Update the contacts in `.github/SECURITY.md` and the copyright line in `LICENSE`.
9. Delete the line that starts with `A new copy` from `AGENTS.md`.
10. Set the squash merge message to the pull request title, with no body, and turn off the other merge styles:

    ```bash
    gh api -X PATCH repos/OWNER/REPO -f squash_merge_commit_title=PR_TITLE -f squash_merge_commit_message=BLANK -F allow_merge_commit=false -F allow_rebase_merge=false
    ```

11. Add a `RENOVATE_TOKEN` repository secret. The `renovate` workflow uses it to open update pull requests.

### With the GitHub template button

The button copies every file, the `template/` folder included. Its first commit, `Initial commit`, is not a Conventional Commit.

1. Clone the new repository, and run `nix develop` in it.
2. Run `just init`. It pins the template commit that the copy came from, and removes the `template/` folder and the `A new copy` line of `AGENTS.md`.
3. Replace the first commit of GitHub. This is safe before anyone else clones the repository:

   ```bash
   git add -A
   git commit --amend -m "chore: start from <template> <release>"
   git push --force-with-lease
   ```

4. Follow the steps above from step 2, and skip the steps on the pin and on `AGENTS.md`. Your repository already has git.

## Decisions

The ADRs in [docs/adr](docs/adr/README.md) record every decision and the reason for it. `template/adr/0000-template-contract.md` records what makes this repo a template. [ADR-0001](docs/adr/0001-documentation-conventions.md) is the house style for all text.

## Contributing

Follow the [Code of Conduct](.github/CODE_OF_CONDUCT.md). Commit messages follow [Conventional Commits](https://www.conventionalcommits.org), and the `commit-msg` hook checks them. Run `just check` before you open a pull request.

## Security

To report a vulnerability, follow [SECURITY.md](.github/SECURITY.md).

## License

Apache License 2.0. See [LICENSE](LICENSE).
