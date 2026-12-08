# Infisical (dev environment variables)

The user's personal setup for development variables. The team still uses `.env`; this setup MUST NOT change anything they run.

## Layout

- Account: Infisical Cloud **US** (`app.infisical.com`), the CLI's default domain. Project `cursopratico`, id `ff58af26-0646-4d0f-84eb-6f193ea76f1c`.
- Only the `dev` environment is used.
- One folder per repo: `/api`, `/worker`, `/web`, `/adm-web`, `/student-web`. There is no `/cms`; the user does not run it locally.
- Values shared between repos live under `/shared/<category>` and reach a repo folder through a **secret import**:

  | Folder | Imported by |
  | --- | --- |
  | `/shared/r2` | `/api`, `/worker` |
  | `/shared/webhooks` | `/api`, `/worker` |
  | `/shared/redis` | `/api`, `/worker` |
  | `/shared/firebase-web` | `/adm-web`, `/student-web` |

- A value set in the repo folder overrides an imported one. Keep a shared value only in `/shared`, never duplicated in a repo folder.

## How the repos use it

- `paseo.json` scripts run `infisical run --silent --env=dev --path=/<repo> -- env <command>`. Infisical values override `.env`; anything missing in Infisical still comes from `.env`.
- The `env` after `--` is required: it keeps assignments such as `PORT=$PASEO_PORT` working.
- The project id is **not** in the repos. Each main checkout has a local `.infisical.json` (`workspaceId`, `defaultEnvironment: dev`), excluded through `.git/info/exclude`. The `paseo.json` `setup` symlinks it into each new worktree, as it does for `.env`.
- Only Paseo reads `paseo.json`, so `npm run`, CI, and deploys are unaffected.

## Machines

- Mac and homelab (`gabriel@100.116.159.90`) both have the CLI and a `.infisical.json` in each curso-pratico main checkout.
- On the homelab the CLI is in `~/.local/bin` (installed from the GitHub release without sudo).
- A worktree created before this setup has no symlink: create it with `ln -sfn <main checkout>/.infisical.json <worktree>/.infisical.json`.
- When a script fails with a login error, the session expired: ask the user to run `infisical login`. On the homelab the browser cannot reach the CLI callback, so the user pastes the token the browser shows.

## Working with it

- MUST NOT print secret values. List names only, e.g. `infisical export --path /api --format dotenv | cut -d= -f1`.
- Set: `infisical secrets set --projectId <id> --env dev --path /api KEY=value`.
- Delete: `infisical secrets-manager secrets delete KEY --type shared --yes --projectId <id> --env dev --path /api`. Without `--type shared` it looks for a personal secret and fails with 404.
- The CLI rejects empty values. Leave such variables out and let the user fill them in.
- The CLI cannot manage imports. Use the API: `POST https://app.infisical.com/api/v1/secret-imports` with `workspaceId`, `environment`, `path`, and `import: {environment, path}`, authenticated with the token from `infisical user get token` (never print it).
- A Bash hook blocks commands containing `secrets/` or `.env.` (for example `/api/v4/secrets/batch`). Do not work around it; tell the user what is blocked.
- Adding a new repo: create its folder, add `infisical run` to its `paseo.json` scripts and the symlink to its `setup`, and create its `.infisical.json` and exclude entry on both machines.
