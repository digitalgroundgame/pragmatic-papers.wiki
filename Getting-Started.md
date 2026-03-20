## Requirements
```
docker
Node.js version 20.9.0+
pnpm
```

## Quick Start 

1. [Clone the repo](https://github.com/digitalgroundgame/pragmatic-papers.git) and `cd` into it.

2. Run `pnpm install`. The preinstall hook copies `apps/pragmatic-papers/.env` from `.env.example` if missing.

3. Add a **Classic GitHub Personal Access Token (PAT)**. 

   This is required to install packages from private GitHub Packages (e.g. `@digitalgroundgame/fonts`). 

   Create a __Classic Token__ at [GitHub Settings → Tokens](https://github.com/settings/tokens) with the `read:packages` scope.

   ### Mac/Linux — add to ~/.zshrc (or the environment of whatever shell you're using):

   ```
   GH_FONT_READ=ghp_your_token
   ```

   ### Windows — set a user environment variable:

   ```powershell
   [System.Environment]::SetEnvironmentVariable("GH_FONT_READ", "ghp_your_token", "User")
   ```

   > **Tip:** Sometimes you may need to restart your terminal and/or IDE after setting environment variables in order for them to take effect.

4. Start dev:

   ```bash
   pnpm dev
   ```

5. Open [http://localhost:8000](http://localhost:8000).

## Seeding the Database

In order to see some basic content and website functionality it is key to seed your development database with mock content.

1. Navigate to `http://localhost:8000/admin`
2. Create a new user. The credentials don't matter here as its local.
3. When you land on the dashboard click the `Seed your database` link.
4. Wait a few moments and now your website will have some example content when returning to browsing `http://localhost:8000`

> [!TIP]
> If your docker database ever gets into a unrecoverable state, or you are switch branches that have different database schemas, be sure to run `pnpm dev:db-nuke` to blow away your database and start fresh.

Read more about [Seeding The Database](https://github.com/digitalgroundgame/pragmatic-papers/wiki/Seeding-the-Database)

## Helpful Commands

Here are the most important scripts available in the root `package.json`:

- `pnpm dev`: Start the application in development mode.
- `pnpm dev:db`: Start the development docker container. This happens automatically when running `pnpm dev`.
- `pnpm dev:db-down`: Stop the development docker container.
- `pnpm dev:db-nuke`: Stop the container *and* remove the database volume.
- `pnpm lint`: Lint files with `eslint`.
- `pnpm format`: Format files with `prettier`.
- `pnpm check-types`: Runs typescript compiler in no emit mode to check for type errors.
- `pnpm migrate:create "name_of_migration"`: Create the necessary migrations for your Pull Request, if the underlying data has changed. This is necessary in order to deploy your Pull Request on to our staging environment.