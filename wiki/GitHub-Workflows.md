# GitHub workflows and contributions

## Existing GitHub Actions

### Rust CI

File: `.github/workflows/rust.yml`

Triggers:
- Pushes to `main`
- Pull requests targeting `main`

The workflow checks out the repository, runs `cargo build --verbose`, then `cargo test --verbose` on Ubuntu.

### Automatic release

File: `.github/workflows/release.yml`

Trigger:
- Push to `main`

The workflow reads the package version from `Cargo.toml`, forms a `v<version>` tag, checks whether that release already exists, and creates a GitHub Release when it does not. It uses generated release notes. Tags containing `-` are marked as prereleases.

The workflow requests `contents: write` permission to publish the release.

## Repository templates

The repository includes:
- Bug report template
- Feature request template
- Pull request template

The PR checklist asks for `cargo fmt`, `cargo clippy`, and `cargo test`, and asks contributors to bump the version in `Cargo.toml` when a release is intended.

The directory is named `contributuion_templates/` in the supplied repository snapshot. GitHub's standard issue-form/template discovery may require the conventional `.github/ISSUE_TEMPLATE/` and `.github/PULL_REQUEST_TEMPLATE.md` locations; verify or move templates if automatic GitHub form detection is desired.

## GitHub Wiki

The companion `github-wiki/` directory in this package contains pages named for GitHub Wiki usage:
- `Home.md`
- `_Sidebar.md`
- `Installation.md`
- `Quick-Start.md`
- `Configuration.md`
- `Features.md`
- `CLI-Reference.md`
- `Development.md`
- `GitHub-Workflows.md`

To publish:
1. Open the repository's **Wiki** tab and enable the wiki if it is not enabled.
2. Clone the wiki repository (GitHub exposes it as `<owner>/<repo>.wiki.git`).
3. Copy the contents of `github-wiki/` into that clone.
4. Commit and push.

## Documentation site

The `docs/` folder is the canonical documentation source in this package. A `mkdocs.yml` is included at the package root as an optional MkDocs configuration. You can preview locally after installing MkDocs:

```sh
python -m pip install mkdocs
mkdocs serve
```

To build static HTML:

```sh
mkdocs build
```

The package does not replace the repository's existing Rust/release workflows.
