# Locutus deployment notes

Operational notes for the Zulip instance running on `locutus`, behind
`tailscale serve` on `locutus.tail9def36.ts.net`.

Not intended for upstream; lives on the `locutus-config` branch of the
personal fork. Upstream is tracked as the `upstream` remote.

## Pulling upstream updates

Upstream occasionally edits `compose.override.yaml` (the template we've
customised), so updates need a rebase rather than a merge.

```
git fetch upstream
git checkout locutus-config
git rebase upstream/main
git push --force-with-lease
```

If `compose.override.yaml` conflicts, resolve by hand — keep the local
tailscale/HTTP-only settings and accept upstream changes to anything
else (e.g. new secrets, comment updates). Then:

```
git add compose.override.yaml
git rebase --continue
```

After rebasing, recreate the container to pick up any image bump:

```
docker compose pull
docker compose up -d
```

## First-run: create the organisation

The Zulip iOS/Android apps can only connect once a realm exists.
Generate a single-use creation link and open it in a browser:

```
docker exec -u zulip docker-zulip-zulip-1 \
    /home/zulip/deployments/current/manage.py generate_realm_creation_link
```

Visit the printed `https://locutus.tail9def36.ts.net/new/...` URL on any
tailnet device and complete the form. Leave the subdomain blank so the
realm lives at the bare hostname (which is what `SETTING_EXTERNAL_HOST`
in `compose.override.yaml` points at).

## Secrets

`./.env` holds generated passwords and `ZULIP__SECRET_KEY`. It is
gitignored and must be backed up out-of-band — losing `SECRET_KEY`
makes existing encrypted content (sessions, API keys, uploaded file
references) unrecoverable.

If the file is missing on a fresh checkout, regenerate it with
`./generate-env.sh` **only** when bootstrapping a new install; running
it against the existing data volume will break everything.

## Tailscale serve

The host runs:

```
tailscale serve --bg --https=443 http://127.0.0.1:48293
```

to terminate TLS on the tailnet and proxy to Zulip's loopback-only HTTP
port. Check with `tailscale serve status`. If the serve config is lost
(e.g. after a `tailscaled` reinstall), re-run the command above.
