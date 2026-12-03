# Deployment spec

Goal: run the Chopin Streamlit app as a container on a small AWS host, usable from a browser or a phone,
with the Spotify account kept private to a single user.

## 1. Changes made so far

All changes are uncommitted in the working tree. 141 tests pass. The image builds and runs locally.

### Application code

- `chopin/client/settings.py`: rewritten.
  - The Spotify client is built lazily on first use (`get_client()`, cached), not at import time. `_client` is now a
    thin proxy, so `endpoints.py` and the tests' `patch("chopin.client.endpoints._client.<method>")` calls are unchanged.
  - Importing the module no longer needs credentials or triggers an authorization flow.
  - `SpotifyConfig` gains `refresh_token` (optional), `cache_path` (default `.cache`) and `open_browser` (default
    `False`), and ignores unknown env vars (`extra="ignore"`).
  - With a `refresh_token`, an in-memory cache handler is seeded with an expired token, and spotipy refreshes it
    transparently. This needs no browser, no redirect and no writable filesystem. Without one, the previous
    file-based cache is used, so local CLI usage is unchanged.
  - The default scope is no longer `user-library-read`. It is now `constants.SPOTIFY_SCOPE`.
  - The unused `Settings` class and `spotify_settings` instance were removed.
- `chopin/constants.py`: added `SPOTIFY_SCOPE`, the five scopes the app needs.
- `scripts/bootstrap_token.py`: new. Runs the interactive OAuth flow once on a machine with a browser and prints the
  refresh token to inject into the deployed instance. It never reads an existing cache.

### Packaging and build

- `Dockerfile`: new, multi-stage.
  - Builder stage uses uv (`uv sync --extra app --frozen --no-editable`).
  - Runtime stage contains only the virtualenv, `app/`, `confs/` and `.streamlit/`. It has no uv and runs as a
    non-root user (uid 10001).
  - Includes a health check on `/_stcore/health`. The server listens on `0.0.0.0:8501` inside the container.
  - Local result: 541 MB uncompressed, about 42 MiB RAM at idle, health check returns 200.
- `.dockerignore`: allowlist approach. Only the files needed are sent to the build, and `.env` and `.cache` are always
  excluded.
- `.gitignore`: `confs/` is no longer ignored, because the app loads its presets from there at runtime.
- `mise.toml`: Python pinned to 3.13 (was 3.10, which contradicted `requires-python >= 3.12`). New tasks:
  `bootstrap-token`, `app`, `docker-build`, `docker-run`.
- `pyproject.toml`: added a `[[tool.uv.index]]` entry pinning public PyPI as the default index. This stops the
  user-level uv config (a corporate mirror) from leaking into the lock file.

### CI

- `.github/workflows/docker.yml`: new, but it targets GHCR. **It is superseded by section 2.**

### Findings that shaped the work

- Streamlit (1.53.1) hard-depends on `pyarrow`, `pandas` and `numpy`, and there is no lighter flavor. They add disk
  size (about 220 MB in the virtualenv), not meaningful RAM. The app's runtime footprint is roughly 150 to 300 MB, so a
  nano or micro instance is enough.
- The env vars bound by `SpotifyConfig` are `client_id` and `client_secret` (no prefix), while the README and
  AGENTS.md document `SPOTIFY_CLIENT_ID` and similar. This mismatch is not fixed yet (see open questions).
- Two ruff errors (`endpoints.py:140`, `tools/dates.py:6`) and one unformatted file
  (`tests/schemas/test_playlist.py`) existed before these changes and are untouched.

## 2. Spec: container registry moves from GHCR to ECR

### Requirements

- Images are pushed to a private **ECR** repository (already created), not GHCR.
- CI authenticates to AWS with **GitHub OIDC and an IAM role**. No long-lived AWS access keys are stored in GitHub.
- The deployment host is a Lightsail instance, which cannot have an IAM role. It pulls images with a **pull-only IAM
  user** (section 5.3). No registry tokens or PATs are involved.
- The ECR repository only keeps a small number of recent images.

### Workflow (`.github/workflows/docker.yml`, rewritten)

- Triggers: push of a tag matching `v*` (release-please creates these), and `workflow_dispatch`.
- Permissions: `contents: read` and `id-token: write`. `packages: write` is removed.
- Configuration (GitHub repository variables, not secrets, because none are sensitive):
  - `AWS_REGION`
  - `AWS_ROLE_ARN`: the role CI assumes
  - `ECR_REPOSITORY`: the repository name
- Steps, in order:
  1. Check out the code.
  2. Install uv and generate the lock file (section 3).
  3. Set up QEMU and Buildx (only needed if building a non-native architecture).
  4. `aws-actions/configure-aws-credentials` with `role-to-assume` and `aws-region`.
  5. `aws-actions/amazon-ecr-login`.
  6. Compute tags and labels (`docker/metadata-action`): `{{version}}` from the git tag, plus `latest`. Images are
     named `<registry>/<ECR_REPOSITORY>`, with the registry taken from the ECR login step's output.
  7. `docker/build-push-action` with `push: true`, `platforms` set to the host architecture, and the GitHub Actions
     cache.
- Actions are referenced by version tag unless the repository decides to pin commit SHAs like its other workflows.
- Caveat: the CI role trust policy below only accepts tag refs, so a `workflow_dispatch` run from a branch cannot
  assume the role. Run it on a tag ("Use workflow from: tag vX.Y.Z"), or drop the `workflow_dispatch` trigger.

### AWS configuration (outside the repo)

- IAM OIDC identity provider for `token.actions.githubusercontent.com`.
- IAM role for CI:
  - Trust policy: only this repository, and only tag refs (`repo:<owner>/<repo>:ref:refs/tags/v*`), with audience
    `sts.amazonaws.com`.
  - Permissions: `ecr:GetAuthorizationToken` (resource `*`), and on the repository's ARN only:
    `ecr:BatchCheckLayerAvailability`, `ecr:InitiateLayerUpload`, `ecr:UploadLayerPart`,
    `ecr:CompleteLayerUpload`, `ecr:PutImage`, and the two read actions BuildKit needs while pushing:
    `ecr:BatchGetImage` and `ecr:GetDownloadUrlForLayer`.
- ECR lifecycle policy: keep the last 3 to 5 images, expire the rest.
- Deployment host: IAM user `chopin-host`, pull-only on this repository (section 5.3).

### Target architecture

Lightsail instances are x86_64, so the build uses `platforms: linux/amd64`, the native architecture of GitHub's
runners. No QEMU step is needed: remove it from the workflow.

### Acceptance criteria

- Pushing a `v*` tag results in a new image tagged with the version and `latest` in ECR.
- The workflow contains no AWS keys, and no reference to `ghcr.io` remains.
- The host can `docker pull` the image from ECR with the `chopin-host` credentials only.
- The ECR repository never holds more images than the lifecycle policy allows.

## 3. Spec: `uv.lock` is generated in CI (option A)

### Decision

`uv.lock` stays **untracked**. It is excluded locally by a `*.lock` rule in `.git/info/exclude`, and the repository
neither adds nor commits it. CI generates it before building the image.

### Requirements

- The `Dockerfile` is **unchanged**: it keeps `COPY uv.lock` and `uv sync --frozen`. This keeps local and CI builds on
  the same path.
- The workflow runs `uv lock` before `docker build`, so the file exists in the build context.
- `.dockerignore` keeps allowing `uv.lock`.
- No `git add -f uv.lock` is performed anywhere.

### Workflow step

- Install uv (for example `astral-sh/setup-uv`), then run `uv lock` at the repository root, before the build step.
- CI has no user-level uv configuration, so resolution goes to public PyPI. The `pyproject.toml` index pin makes this
  explicit.

### Local usage

- Run `uv lock` (or any `uv sync`) once to create `uv.lock` before `mise run docker-build`.
- `mise run docker-build` should make this explicit, for example by depending on a lock step. This is optional.
- If a local build fails because the lock file is missing, the fix is to run `uv lock`.

### Consequences and trade-offs

- **Builds are not reproducible.** Dependency versions are resolved at each release. A new upstream release of
  Streamlit or any transitive dependency can reach production without a commit, and can occasionally break a build.
- A failed resolution fails the workflow before anything is pushed, so a bad build never reaches ECR.
- Since the lock is regenerated each time, CI could also log the resolved versions (for example with `uv tree` or by
  printing the lock) to make a production image traceable after the fact. Optional.
- The `pyproject.toml` index pin is now only needed for local builds, where the corporate mirror would otherwise end
  up in the lock file. It can be reverted if local Docker builds are not needed, but nothing requires it.

### Acceptance criteria

- A fresh clone with no `uv.lock` builds through the workflow successfully.
- `git status` shows no `uv.lock` changes after a local or CI run.
- The built image contains the same dependency set as the lock generated in that workflow run.

## 4. Open questions (resolved)

1. Target architecture: **`linux/amd64`**, because the host is Lightsail (section 5).
2. Env var names: **`SPOTIFY_` prefix** (section 5.2).
3. Runtime secrets: **root-only env file on the host**, no SSM (section 5.3).
4. Pinning actions by commit SHA: still open, and independent from the deployment.

## 5. Tailscale and deployment

Goal: the Streamlit app runs on a small Lightsail instance. It is reachable over HTTPS from my laptop and phone, and
from nowhere else.

### 5.1 Design

| Topic | Decision |
|---|---|
| Host | Lightsail, Ubuntu 24.04 (OS only), 1 GB plan, dual-stack (public IPv4 + IPv6). |
| Exposure | Tailscale only. The Lightsail firewall has no inbound rule once setup is done. |
| HTTPS | `tailscale serve`, which provides a valid certificate for `https://chopin.<tailnet>.ts.net`. |
| Image pull | Pull-only IAM user + `amazon-ecr-credential-helper`. No AWS CLI on the host. |
| Secrets | `/etc/chopin/chopin.env` (root, 0600), passed with `docker run --env-file`. |
| Process supervision | Docker's restart policy (`--restart unless-stopped`). No systemd unit of our own. |
| Setup | One interactive script, run once. One update script, run for each release. Both in `deploy/`. |

Why this shape:

- **Dual-stack, not IPv6-only.** The host must reach ECR, Spotify's API, Tailscale and the Ubuntu mirrors. I have not
  verified that all of them work over IPv6 only, and if one doesn't the deployment fails in confusing ways. The price
  difference is about USD 2 per month (check current Lightsail pricing). The IPv4 is only used for outbound traffic.
- **1 GB** gives plenty of headroom: the app idles at about 42 MiB and should stay under 300 MB in use, and tailscaled
  needs 30 to 60 MB. No swap file is needed. If the instance turns out tight, adding swap is a one-liner.
- **No systemd unit.** Ubuntu's `docker.io` package enables the Docker service, and Docker restarts the
  container after a reboot or a crash. A systemd unit wrapping `docker run` would duplicate this, and would conflict
  with `--restart` if both were used.
- **No AWS CLI.** `docker pull` gets ECR credentials from the `amazon-ecr-credential-helper` apt package, which
  reads the root user's `~/.aws/credentials`. This removes the `docker login` step, and with it the 12-hour ECR
  token expiry.

### 5.2 Code changes, before the first deployment

The app keeps reading plain environment variables, with no AWS code in Chopin. One breaking change:

- `chopin/client/settings.py`: add `env_prefix="SPOTIFY_"` to `SettingsConfigDict`. The variables become
  `SPOTIFY_CLIENT_ID`, `SPOTIFY_CLIENT_SECRET`, `SPOTIFY_REFRESH_TOKEN`, `SPOTIFY_REDIRECT_URI`, and so on. Update the
  `SpotifyConfig` docstring.
- `settings.py`: change the default `redirect_uri` to `http://127.0.0.1:8888/callback`. Spotify no longer accepts
  `localhost` redirect URIs and requires a loopback IP (to be confirmed in the dashboard). Register the same URI in
  the Spotify app settings.
- `scripts/bootstrap_token.py`: print `SPOTIFY_REFRESH_TOKEN=...` and fix its docstring.
- `tests/conftest.py`: set `SPOTIFY_CLIENT_ID` and `SPOTIFY_CLIENT_SECRET`, instead of `client_id` and
  `client_secret`.
- `README.md`: the `.env` sample (currently `client_id=""`) and the redirect URI. `AGENTS.md` already uses the prefixed
  names.
- `Dockerfile`: the header comment.
- My local `.env`: rename the keys.

Run `pytest`, `ruff check .` and `ruff format .`. Commit it as `feat!:`, since existing `.env` files break.

### 5.3 How secrets and auth work

**Spotify auth.** The OAuth flow, which needs a browser and a redirect, runs once, on the laptop, through
`scripts/bootstrap_token.py`. The deployed app only holds the refresh token, and refreshing an access token is an
outbound HTTPS call. Nothing on the instance needs a callback or an inbound port.

- The token refreshed at runtime is kept in memory only. After a restart the app starts again from the refresh token
  in the env file. With the Authorization Code flow, Spotify normally keeps the same refresh token valid. If it ever
  gets revoked (password change, app access removed, scope change), run the bootstrap again and update the env file.

**Runtime secrets.** `/etc/chopin/chopin.env` holds `SPOTIFY_CLIENT_ID`, `SPOTIFY_CLIENT_SECRET` and
`SPOTIFY_REFRESH_TOKEN`. To change a value, edit the file and run the update script, since the env file is only read
when the container is created. A plain `docker restart` does not pick up changes.

**AWS credentials.** A dedicated IAM user, `chopin-host`, without console access. Its only permissions are
`ecr:GetAuthorizationToken` (resource `*`), and `ecr:BatchGetImage`, `ecr:GetDownloadUrlForLayer`,
`ecr:BatchCheckLayerAvailability` on the repository ARN. It can only pull this image, so a leak exposes nothing more.
The key is stored in `/root/.aws/credentials` (0600).

**What the file permissions do and do not protect.** Root-only files keep the secrets out of the image, the repository
and the Lightsail launch script. On the host itself, the default `ubuntu` user has passwordless sudo, and `docker
inspect` shows the env vars, so anyone with a shell on the instance can read them. Tailscale SSH is the only way in,
and only my devices are on the tailnet. For a single-user app this is acceptable.

### 5.4 Network and Tailscale

- Personal tailnet, default policy. The default ACL lets my devices reach each other, and its default SSH rule lets me
  SSH into my own (untagged) devices, so no tags, custom ACL or auth key are needed.
  - If I ever share the tailnet, the app has no login of its own: I would then need an ACL restricting access to the node.
- `tailscale up --ssh` prints a login URL. Opening it on the laptop adds the node to my account.
- In the admin console, **disable key expiry** for the `chopin` node. Otherwise it drops off the tailnet after the
  default key lifetime (180 days) until it is logged in again.
- Enable MagicDNS and HTTPS certificates (DNS settings, once). Certificate requests are public (Certificate
  Transparency), so the name `chopin.<tailnet>.ts.net` becomes public. The app itself stays private.
- `tailscale serve --bg 8501` proxies `https://chopin.<tailnet>.ts.net` to `127.0.0.1:8501`, websockets included. The
  setting persists across reboots. **Not** `tailscale funnel`, which would publish the app on the internet.
- The container is published on loopback only (`-p 127.0.0.1:8501:8501`), so it is unreachable even if a firewall
  rule is added by mistake.
- With no inbound rule, Tailscale may relay traffic through its DERP servers instead of connecting directly. That adds
  a little latency, which is fine for this app.
- Updates: `tailscale set --auto-update` for Tailscale. For the OS, Ubuntu's `unattended-upgrades` is enabled by
  default.

### 5.5 Files (`deploy/`)

```
deploy/
├── README.md     # the runbook of 5.6, short
├── setup.sh      # run once on a fresh instance, as root, interactive
└── update.sh     # installed as /usr/local/bin/chopin-update: pull and (re)create the container
```

`setup.sh`, using `set -euo pipefail` and safe to re-run:

1. `apt-get install docker.io amazon-ecr-credential-helper`.
2. Prompt for the AWS access key and the image URI (`<account>.dkr.ecr.<region>.amazonaws.com/<repo>`), and write:
   - `/root/.aws/credentials` (0600);
   - `/root/.docker/config.json` with `{"credHelpers": {"<registry>": "ecr-login"}}`;
   - `/etc/chopin/image`, containing the image URI.
3. Prompt for the three Spotify values, and write `/etc/chopin/chopin.env` (0600; the `/etc/chopin` directory is 0700).
4. Install Tailscale (official install script), then run `tailscale up --ssh --hostname=chopin`,
   `tailscale set --auto-update` and `tailscale serve --bg 8501`.
5. Install `update.sh` as `/usr/local/bin/chopin-update`, and run it.

`update.sh [tag]`, where the tag defaults to `latest`:

1. `docker pull <image>:<tag>`.
2. `docker rm -f chopin` (ignore the error if it doesn't exist).
3. `docker run -d --name chopin --restart unless-stopped -p 127.0.0.1:8501:8501 --env-file /etc/chopin/chopin.env
   --memory 512m <image>:<tag>`.
4. `docker image prune -f`, so old images don't fill the disk.

Passing a version tag (`chopin-update 1.4.0`) is the rollback procedure.

Both scripts are checked with `shellcheck`. `deploy/` is already kept out of the image, because `.dockerignore` is an
allowlist. Add `deploy/` to the project structure in `AGENTS.md`.

### 5.6 Runbook

**Once, outside the instance**
1. Make the code change of 5.2, and run the bootstrap on the laptop to get the refresh token.
2. AWS: create the `chopin-host` IAM user (5.3) and an access key. Set `platforms: linux/amd64` in the workflow, and
   publish an image.
3. Tailscale: enable MagicDNS and HTTPS. Install Tailscale on the laptop and phone, signed in to the same account.

**Once, the instance**
1. Create the Lightsail instance (Ubuntu 24.04, 1 GB, dual-stack), with an empty launch script. Keep the default SSH
   rule for now.
2. `scp -r deploy/ ubuntu@<ip>:` then `ssh ubuntu@<ip> sudo ./deploy/setup.sh`. Open the Tailscale login URL it prints.
3. Disable key expiry for the node in the Tailscale admin console.
4. From the laptop, check that `tailscale ssh ubuntu@chopin` works.
5. Delete **all** Lightsail firewall rules, IPv4 and IPv6 (the defaults are SSH 22 and HTTP 80). From now on, the
   browser-based SSH in the Lightsail console no longer works, which is expected.

**For each release**
- `tailscale ssh ubuntu@chopin sudo chopin-update`

### 5.7 Acceptance criteria

- `https://chopin.<tailnet>.ts.net` opens from the laptop and the phone with a valid certificate, and a Spotify action
  (for example reading a playlist) works.
- From a device outside the tailnet, the URL does not resolve, and the public IPv4 and IPv6 have no open port.
- `docker ps` shows `chopin` as healthy, published on `127.0.0.1:8501` only.
- After `sudo reboot`, the app comes back without any manual action.
- No secret is in the repository, the image, or the Lightsail launch script.
- Re-running `setup.sh` on a configured host leaves it working.

### 5.8 To verify during implementation (not checked yet)

- That the chosen Lightsail plan is x86_64 (I believe all Lightsail plans are). Check with `uname -m` on the instance.
- That `amazon-ecr-credential-helper` is in Ubuntu 24.04 (universe repository). The fallback is
  `aws ecr get-login-password | docker login` in `update.sh`, which needs the AWS CLI.
- Spotify's current redirect URI rules.
- Lightsail's current pricing for the 1 GB dual-stack and IPv6-only plans.
