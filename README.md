# Chains Invent Insanity

![Chains Invent Insanity](https://ci2-assets.chainsinventinsanity.lol/images/Logo%20Black.png)

*A Markov Chain-based [Cards Against Humanity](https://cardsagainsthumanity.com) card generator.*

- - -

## Prerequisites

### API Prerequisites

* Pipenv: [pipenv](https://pipenv.pypa.io/)
* Python 3.14+
* **CORS / `APP_ENV`:** Set `APP_ENV=production` or `APP_ENV=prod` on the API for the default production browser origins, or `APP_ENV=development` / `APP_ENV=dev` for localhost defaults (see `api/env.example`). Optionally set `CORS_ORIGINS` to override the allowlist entirely.

### Frontend Prerequisites

* Node.js: [Node.js](https://nodejs.org/)
* Next.js: [Next.js](https://nextjs.org/)
* Tailwind: [Tailwind](https://tailwindcss.com/)

## Setup

### API Setup

Copy `api/env.example` to `api/.env` and configure variables. Use **`APP_ENV=prod`** (or `production`) when deploying the API so CORS allows the public site by default, or set **`CORS_ORIGINS`** to a comma-separated list of exact origins if you need a custom allowlist.

Install Pipenv Environment and all dependencies

```bash
pipenv install
```

Start the API server

```bash
pipenv run start
```

### Frontend Setup

Set **`APP_ENV=prod`** (or `production`) when building the UI for deployment so the client uses the production API and OpenAPI URL by default (`ui/.env.example`). Local development can omit this or use **`APP_ENV=dev`** / `development`.

Install Dependencies

```bash
npm install
```

Start the frontend server

```bash
npm run start
```

## Usage

### API Usage

The API is accessible at `http://localhost:8000/api/v1/`. The OpenAPI spec is served at `http://localhost:8000/openapi.yaml`. With `docker-compose.yml`, Swagger UI runs at `http://localhost:8080` and loads that spec.

To modify any API configuration, edit the `gunicorn.conf.py` file.

### Frontend Usage

Once the Frontend service is up and running, it can be accessed at `http://localhost:3000/`.

### Docker Compose vs production

`docker-compose.yml` and `dev-docker-compose.yml` include an optional **nginx** service so you can hit everything on port 80 locally. **In production, traffic goes through [Traefik](https://traefik.io/)** (or your own proxy) directly to the **api** and **ui** containers; nginx from this repo is not part of that layout.

Both services expose **`GET /health`** (JSON `{"status":"ok"}`) for Docker’s `healthcheck` and for upstream checks (for example Traefik’s HTTP health check pointed at `/health` on each backend).

### Kubernetes

The Helm chart in `deploy/helm/chains-invent-insanity` runs the API, the UI and Swagger UI, each behind its own Ingress. Every release publishes it with the same version as the images:

```bash
helm upgrade --install chains-invent-insanity oci://ghcr.io/boxingoctopuscreative/charts/chains-invent-insanity
```

See `values.yaml` for the hosts and other settings. The API and Swagger UI addresses are built into the UI image, so changing those hosts means building your own UI image.

### Security scans

`.github/workflows/security.yml` runs on every pull request, on `main` and weekly. High and critical findings fail it, and the results are in the run summary.

- **Trivy** checks dependencies, Dockerfiles, the Helm chart, committed secrets and both built images. It skips vulnerabilities with no fix yet. To accept a finding, add its ID to `.trivyignore.yaml` with a statement saying why.
- **Semgrep** checks the code with the public `p/default` rules. Set the `SEMGREP_APP_TOKEN` repository secret to use the Semgrep dashboard's policies instead. To accept a finding, put `nosemgrep: <rule-id>` and the reason in a comment on its line.

## Releases

Every pull request merged into `main` is released. A pull request runs the API tests, the UI lint and type checks, a Helm chart lint and the security scans, and builds both images. The release workflow runs the tests again, then publishes the images, the Helm chart and a GitHub release. Releases run one at a time, in merge order.

A label on the pull request picks the version bump:

| Label | Effect |
| --- | --- |
| `release:major` | v0.1.8 becomes v1.0.0 |
| `release:minor` | v0.1.8 becomes v0.2.0 |
| `release:patch` | v0.1.8 becomes v0.1.9, and so does a pull request with no release label |
| `release:none` | Merge without publishing a release |

A check on each pull request fails when it has more than one of these labels, and says what merging it will release. To release by hand, open Actions, choose Release, and run the workflow with the bump you want.

`GITHUB_TOKEN` can't create the release tag on a commit that changes `.github/workflows/`. Either label those pull requests `release:none`, or give this repository the same release App as SquirrelBot: a `RELEASE_APP_ID` variable and a `RELEASE_APP_PRIVATE_KEY` secret.

Flux deploys each published chart to production. The HelmRelease lives in `BoxingOctopus/boc-eng-infra` under `apps/chains-invent-insanity`, and Flux polls GHCR every 10 minutes. With the `FLUX_RECEIVER_URL` and `FLUX_RECEIVER_TOKEN` secrets set, the release also tells Flux right away.
