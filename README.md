# Kanonak Protocol Packages

Source of the Kanonak Protocol packages.

## Publishing a version

Add it as `{package}/{version}.kan.yml`, then run `kanonak release-lock` and commit the `{version}.kanonak.lock` it
writes beside it: the closure the version resolves to now, recorded once and never changed. kanonak.org serves it at
`https://kanonak.org/{package}/{version}/kanonak.lock`, and this repository's check refuses a version without one.

## Signing your own packages

[Sign your packages](docs/signing.md) is for any publisher, and [A key was lost or stolen](docs/lost-or-stolen-keys.md) is
for the day something goes wrong.

## The site

Every push to `main` deploys kanonak.org from this repository, by the workflow `Deploy site`: one `kanonak publish`,
by the CLI `.github/kanonak-cli` pins, renders every page and every endpoint a client reads, and GitHub Pages serves
it. A merge is live once that run finishes: the same build took 8 to 13 minutes on GitHub's runners where it ran
before.
