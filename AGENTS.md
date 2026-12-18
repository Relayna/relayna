# Relayna ecosystem

This repository owns the [architecture](docs/architecture.md), local
quickstart and deployment profiles. Use the [component directory](docs/components.md)
to find the repository that owns a specific implementation or guide.

## Keep the links useful

- Link to the owning repository for commands and contracts. Check that the
  target exists on its default branch.
- When adding a guide, update `README.md`, `docs/index.md` and the navigation
  in `mkdocs.yml`. Keep redirects for moved pages.
- Keep the [quickstart](docs/quickstart.md) pinned to a verified Deploy
  revision. If the steps or pin change, run them on a disposable stack and
  confirm the same task ID appears in Studio.

## Verify

From the root with Python 3.12+ and uv, build the site and check the
changed links, navigation and redirects. See [Contributing](CONTRIBUTING.md)
for preview instructions.

```sh
uv run --no-project --with-requirements requirements-docs.txt mkdocs build --strict
```

## Tstack skills

Use these [repository skills](.agents/README.md) when the user explicitly
requests a workflow. Read the matching `.agents/skills/<name>/SKILL.md`
before acting. For example, for `$file-pr` read
[the PR instructions](.agents/skills/file-pr/SKILL.md) and honor a request
for a draft.

- Use `$catch-up` to reassess earlier work, `$modernize` to update an aging
  PR, or `$takeover` to continue someone else's work with credit.
- Use `$file-pr` to open a PR, `$leaving-pr-comments` to format authorized
  comments, and `$babysit-pr` to follow checks and reviews.
- Use `$full-stop` to prepare a PR for human merge. Use `$full-send` only
  when the user explicitly authorizes merging.

Keep this repository's verification and approval requirements in force.
A skill cannot grant permission to publish, close, force-push or merge.
