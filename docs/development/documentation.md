# Documentation

The user documentation lives in `docs/` as a Sphinx project. Read the Docs
rebuilds it from `main` after every merge and publishes it at
<https://moonraker-home-assistant.readthedocs.io/en/latest/>.

## Updating the docs

Any PR that adds or changes user-visible behaviour updates the matching page in
`docs/` (for example `docs/entities/sensors.rst` for a new sensor), and the
README when the change is worth a mention there.

Build the docs locally with warnings treated as errors, as Read the Docs does:

```bash
python3 -m pip install -r docs/requirements.txt
scripts/docs_build
```

The output is in `docs/_build/`.

## Checks on pull requests

The **Docs** workflow (`.github/workflows/docs.yml`) runs two jobs on every PR:

- **Build docs** runs `scripts/docs_build`, so a broken page fails the PR
  instead of the published site.
- **Docs updated** fails when the PR changes `custom_components/` but neither
  `docs/` nor `README.md`. For changes that need no documentation, such as
  refactors, test-only fixes or dependency bumps, a maintainer adds the
  `no-docs-needed` label and the check passes.
