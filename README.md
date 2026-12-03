# Site content (managed by Veya)

This repository holds one musician's website **content** and publishes it.
It is edited through the Veya builder, by the musician and their AI assistant. Editing it by hand is rarely needed.

- `content/content.json`: all texts, gigs, videos, photo references and contact details
- `content/images/`: original photos (resized during the build)
- `.github/workflows/deploy.yml`: builds the site with Veya and deploys it

Branches:
- `main` is what is online. Every publish from the builder merges `draft` into `main`, which triggers a deploy.
- `draft` holds unpublished changes. The builder creates it and saves to it automatically.

## Setup (once)

1. Create this repo from the template, and keep `content/content.json`.
2. Settings → Pages → Source: **GitHub Actions**.
3. Create a fine-grained personal access token: Repository access is **only this repo**, and Permissions → Contents is **Read and write**.
4. The Veya system repo is private, so add the secret **VEYA_TOKEN**: a fine-grained token with read-only Contents access to the Veya repo, used by the build to fetch it.
5. Open the builder, go to Réglages, and enter the owner, repo name and token. Or send the musician a setup link:
   `https://<owner>.github.io/veya/builder/#setup&owner=<owner>&repo=<this-repo>`. The link fills in the repo, so they only paste their token (the builder shows a French guide).

## Moving to the musician's own GitHub account

The builder and the build only know this repo by its owner/name, so moving takes a few steps:
1. Transfer the repo (Settings → Danger zone → Transfer), or create a new repo from this template in their account and copy `content/` over.
2. Set up Pages, `VEYA_TOKEN`, and optionally `VEYA_REPO`/`VEYA_REF`, as above.
3. In the builder, Réglages → enter the new owner/repo and a new token (or send a new setup link).

## Other hosting

Set the repository variable `DEPLOY_TARGET=rsync` and the secrets `DEPLOY_HOST`, `DEPLOY_USER`, `DEPLOY_PATH` and `DEPLOY_SSH_KEY`.
The built site uses only relative links, so it works on any domain or in any folder. Handle HTTPS (e.g. Let's Encrypt) on the host.
