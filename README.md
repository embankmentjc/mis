# EPC's make-it-so

The Embankment Preservation Coalition's [make-it-so] deployment, at [edit.embankment.org]. Board members ask for changes to [embankment.org] by email (`site@edit.embankment.org`) or on the web; an agent makes them on a branch of the site's private repo, with a preview, and a publisher approves them to go live.

This repo holds only EPC's configuration; make-it-so is a dependency, pinned by commit ([config repos]).

- `make-it-so.jsonc`: the deployment: admins, who may prompt sessions, the site (`www`), its repos, editable paths, previews, prompt and limits
- `wrangler.jsonc`: EPC's Cloudflare settings: account, route, email senders, D1 databases and R2 bucket. The deployment is live, so none of these names may change
- `package.json`: the make-it-so commit
- `pnpm-workspace.yaml`: `overrides` pinning make-it-so's dependencies to its own lockfile's versions (written by `pnpm mkit lock`), so a build here is the build make-it-so tested; a deploy refuses any drift
- `.envrc` (not committed, mode 600): `CLOUDFLARE_API_TOKEN` (account-owned, "make-it-so deploy") and `CLOUDFLARE_ACCOUNT_ID`

## Deploying

```bash
pnpm install
pnpm mkit lock && pnpm install    # after bumping make-it-so in package.json
pnpm mkit deploy --dry-run        # build everything; upload and migrate nothing
pnpm mkit deploy                  # migrate both databases, build, and upload the committed code
pnpm mkit wr -- <args>            # wrangler as EPC's deploy token, on the merged Worker config
```

Docker builds the sandbox image; without it here, use a VM's: `DOCKER_HOST=ssh://<host> pnpm mkit deploy`. A real deploy refuses uncommitted changes.

Secrets live on the Worker (`pnpm mkit wr -- secret put <name>`): `SESSION_SECRET`, `ANTHROPIC_API_KEY`, `GITHUB_TOKEN`, `DISCORD_WEBHOOK_URL`, and `LOGIN_CLIENT_SECRET` (the `epc-make-it-so` client on EPC's sign-in broker, auth.embankment.org, for "Sign in with Google"; emailed codes stay on beside it). Email reaches the Worker through an Email Routing rule for `site@edit.embankment.org` (Email Routing subdomain `edit.embankment.org`, also onboarded for Email Sending), with subaddressing on (replies go to `site+<session>@edit.embankment.org`).

[make-it-so]: https://github.com/runsascoded/make-it-so
[config repos]: https://github.com/runsascoded/make-it-so#deploying
[edit.embankment.org]: https://edit.embankment.org
[embankment.org]: https://embankment.org
