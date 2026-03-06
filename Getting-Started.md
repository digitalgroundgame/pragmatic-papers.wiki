## Requirements
```
docker
Node.js version 20.9.0+
pnpm
```

### Quick Start 

1. First [clone the repo](https://github.com/dggpoliticalaction/org-repo.git) and navigate to the `pragmatic-papers` app.
```
git clone https://github.com/dggpoliticalaction/org-repo.git
cd org-repo/apps/pragmatic-papers
```
2. This repository uses `pnpm` as a package manager. install the dependencies:
```
pnpm install
```
3. copy the example .env files 
```
cp apps/pragmatic-papers/.env.example apps/pragmatic-papers/.env
```
4. Start dev environment 
```
pnpm dev
```
5. Use a browser to view the applications,

  - View Pragmatic Papers Development: `http://localhost:8000`

### Seeding the Database

In order to see some basic content and website functionality it is key to seed your development database with mock content.

1. Navigate to `http://localhost:8000/admin`
2. Create a new user. The credentials don't matter here as its local.
3. When you land on the dashboard click the `Seed your database` link.
4. Wait a few moments and now your website will have some example content when returning to browsing `http://localhost:8000`

> [!TIP]
> If your docker database ever gets into a unrecoverable state, or you are switch branches that have different database schemas, be sure to run `pnpm dev:db-nuke` to blow away your database and start fresh.

## Helpful Commands

Here are the most important scripts available in the root `package.json`:

- `pnpm build`: Build applications.
- `pnpm dev`: Startapplication in development mode.
- `pnpm dev:db`: Start the development docker container. This happens automatically when running `pnpm dev`.
- `pnpm dev:db-down`: Stop the development docker container.
- `pnpm dev:db-nuke`: Stop the container and remove the database volume.
- `pnpm lint`: Lint all applications.
- `pnpm format`: Format all applications.
- `pnpm check-types`: Run typescript to check for type errors.
- `pnpm ci`: A script for running in a CI environment.
- `pnpm migrate:create "name_of_migration"`: Create the necessary migrations for your Pull Request, if the underlying data has changed.