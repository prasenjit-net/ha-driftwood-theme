# Publishing checklist (maintainer notes)

## 1. Create the GitHub repository

- Name: `ha-driftwood-theme` under `prasenjit-net`, **public**
- Description: `A warm, calm Home Assistant theme with light and dark modes`
- Topics: `home-assistant`, `hacs`, `hacs-theme`, `home-assistant-theme`, `theme`, `lovelace`
- Keep **Issues** enabled (Settings → General → Features)

Push this folder to the `main` branch:

```sh
git init -b main
git add .
git commit -m "Driftwood theme v1.0.0"
git remote add origin https://github.com/prasenjit-net/ha-driftwood-theme.git
git push -u origin main
```

## 2. Check validation

The **Validate** workflow (`.github/workflows/validate.yml`) runs the official HACS action on every push. Open the **Actions** tab and make sure it passes with no errors.

## 3. Create a release

Releases → **Draft a new release** → tag `v1.0.0` → title `v1.0.0` → **Publish release**.
A tag alone is not enough; the Marketplace/HACS reads the version from the latest *release*.

At this point anyone can install it with **Add from link** (Marketplace) or as a HACS custom repository.

## 4. (Optional) Get listed in the default catalog

So people can find Driftwood by searching:

1. Fork [hacs/default](https://github.com/hacs/default) from your **personal** account and branch from `master`.
2. Add `prasenjit-net/ha-driftwood-theme` to the `theme` file, in **alphabetical order** (not at the end).
3. Open a pull request and mark it ready for review.

Checks the reviewers' bots run: repo has a description, topics and issues enabled; `hacs.json` has a `name`; README contains images; at least one release; an OSI-approved license (MIT is fine); repo not archived.

## Updating later

Edit `themes/driftwood.yaml`, commit, then publish a new release (`v1.1.0`, …). Users see the update in the Marketplace/HACS.
