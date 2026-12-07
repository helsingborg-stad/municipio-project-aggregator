# municipio-project-aggregator

Aggregates GitHub-native Municipio planning data into static JSON and renders a fast operational UI for backlog management, sprint planning, issue decomposition, and release tracking.

Issue and pull request aggregation uses GitHub repository-topic discovery plus paginated GraphQL item queries per matched repository, which reduces the number of follow-up API calls compared with expanding every item through multiple REST endpoints.

## Architecture

- `backend/` contains the PHP aggregation layer. It follows a small SOLID-oriented structure with explicit contracts, immutable data objects, and source-specific services.
- `api/` contains minimal Vercel serverless functions for GitHub OAuth with PKCE and an authenticated GraphQL proxy.
- `public/data/` contains generated JSON files such as `issues.json` and `pull-requests.json`.
- `src/` contains the React UI built with Vite, Tailwind CSS, and shadcn-style components.
- `dist/` contains the production build published by GitHub Pages.
- Repository selection is based on GitHub repository topics across all of GitHub, currently `municipio-se` and `getmunicipio`.
- Sprint and backlog planning remain GitHub-first: GitHub Projects v2, issues, labels, iterations, milestones, pull requests, and sub-issues remain the canonical state.

Detailed planning architecture, OAuth setup, and deployment guidance live in [`docs/github-first-planning.md`](./docs/github-first-planning.md).

## Run locally

The public planning workspace uses generated JSON data. Authenticated editing uses the Vercel `api/` functions to write directly back to GitHub.

1. Create a personal access token if you need higher GitHub API limits.
2. Provide the token in one of these ways:

```bash
export GITHUB_TOKEN=your-token
export ITEM_LOOKBACK_DAYS=365
npm run build:data
```

```bash
printf 'GITHUB_TOKEN=your-token\nITEM_LOOKBACK_DAYS=365\n' > .env.local
npm run build:data
```

The PHP backend reads `.env` and `.env.local` from the project root for local debugging.
`ITEM_LOOKBACK_DAYS` is optional and defaults to `365`, which limits gathered issues and pull requests to the last year.

Copy the runtime variables from `.env.example` when you want GitHub OAuth editing locally or on Vercel.

## Commands

```bash
composer install
npm install
```

## Dev Container

The repository includes a `.devcontainer/devcontainer.json` setup for VS Code Dev Containers or GitHub Codespaces.
It provisions Node.js, PHP 8.2, and Composer, then runs `npm install && composer install` after the container is created.

After opening the project in the container, use the same project commands as usual:

```bash
npm run dev
npm run build:data
composer test
```

```bash
npm run build:data
```

Generates `public/data/issues.json`, `public/data/pull-requests.json`, and release pages from repositories across GitHub tagged with the tracked topics.
It also generates `public/data/sprints.json`, which now includes backlog, completed sprint, current sprint, next sprint, status field metadata, and iteration metadata for the GitHub-first planning UI.

Use `BUILD_TARGETS` to refresh only the datasets you need:

```bash
BUILD_TARGETS=issues php backend/bin/build.php
BUILD_TARGETS=pull-requests,releases php backend/bin/build.php
BUILD_TARGETS=sprints php backend/bin/build.php
```

Sprint refreshes query GitHub Project v2 data and require a token with project read access, including the `read:project` scope.
The scheduled GitHub Actions workflow uses a separate `GITHUB_PROJECT_TOKEN` repository secret for this access; configure it with permission to read the organization project. If unset, local builds fall back to `GITHUB_TOKEN`.

You can also override the tracked project and repository settings:

```bash
GITHUB_TOPICS=municipio-se,getmunicipio
GITHUB_PROJECT_OWNER=helsingborg-stad
GITHUB_PROJECT_NUMBER=7
GITHUB_RELEASE_REPOSITORY=municipio-se/municipio-deployment
```

```bash
npm run dev
```

Starts the React UI locally. The UI reads the generated JSON files from `public/data/`.

For authenticated editing through the Vercel serverless routes, run the app with:

```bash
npx vercel dev
```

For local demos without live GitHub data, start the UI and open:

```bash
http://127.0.0.1:5173/?mock=1
```

Mock mode loads bundled planning payloads for screenshots and review while keeping the workspace in public-browsing mode.
The demo data includes multiple future sprints, issue descriptions, and color-coded planning statuses so the list/card sprint views can be reviewed without live GitHub access.

```bash
npm run build
```

Runs the PHP aggregation step first and then builds the production UI into `dist/`.

The GitHub Actions deployment is split so pushes rebuild only the UI bundle, while scheduled jobs refresh deployed data files directly once per hour in staggered slices:

- minute `5`: issues
- minute `25`: pull requests
- minute `45`: releases
- minute `55`: sprints

That keeps the published app shell stable and lowers the peak GitHub API usage per run.

```bash
npm run preview:caddy
```

Serves the built site from `dist/` through Caddy at `http://127.0.0.1:5400`. Run `npm run build` first so the latest UI and JSON files are available.

## Testing

```bash
composer test
npm test
```

## GitHub OAuth and Vercel setup

Create a GitHub OAuth App and configure:

- Homepage URL: your frontend origin
- Authorization callback URL: `https://your-domain.tld/api/auth/callback`

Set these environment variables in Vercel:

- `GITHUB_APP_URL`
- `GITHUB_OAUTH_CLIENT_ID`
- `GITHUB_OAUTH_CLIENT_SECRET`
- `GITHUB_SESSION_SECRET`
- `GITHUB_OAUTH_SCOPES`

The serverless auth layer is intentionally minimal:

- public users browse generated static data
- authenticated users edit through GitHub GraphQL
- GitHub remains the source of truth
