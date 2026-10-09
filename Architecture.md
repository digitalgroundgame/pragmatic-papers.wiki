[← Table of Contents](https://github.com/digitalgroundgame/pragmatic-papers/wiki#table-of-contents)

## Overview

The Pragmatic Papers is a Next.js application with an embedded PayloadCMS instance, hosted on a Hetzner VPS managed by Coolify, and served globally via Cloudflare.

## System diagram

![pragmatic_papers_architecture](https://github.com/user-attachments/assets/64c5e5aa-b7f0-4373-9230-7589af9fec4a)

---

## Infrastructure

- **Hetzner VPS** — a virtual private server running all application services via Docker containers orchestrated by Coolify.
- **Coolify** — the self-hosted deployment platform responsible for container management, environment variables, and deploy hooks. It runs three applications: production (from `main`), staging (from `dev`) and one preview per PR (see [Environments](https://github.com/digitalgroundgame/pragmatic-papers/wiki/Environments)).
- **Cloudflare** — sits in front of the VPS, handling DNS, DDoS protection, caching, and SSL termination. All traffic passes through Cloudflare before reaching the server. Its Cache Rules are version-controlled in [`cloudflare/rulesets/`](https://github.com/digitalgroundgame/pragmatic-papers/blob/dev/cloudflare/README.md) and applied when a release reaches `main`; change them in a PR, not in the dashboard.

## Application

- **Next.js** — the core framework, responsible for rendering pages (statically where possible), routing, and serving API routes.
- **PayloadCMS** — embedded directly inside the Next.js app (not a separate service). Provides the admin panel, content collections, and REST/GraphQL APIs. Accessible at `/admin`.
- **React** — the UI rendering layer used throughout the frontend, built on Next.js's App Router.

## Data

- **PostgreSQL** — the primary database, running as a Docker container on the VPS. PayloadCMS connects directly to it for content storage.

## Frontend

- **Tailwind CSS** — utility-first CSS framework for styling.
- **shadcn/ui + Base UI** — component library providing accessible, unstyled primitives styled with Tailwind.

## Observability

- **Sentry** — error reporting from the browser, the server and the edge runtime, on production, staging and previews. Each event carries its environment, and a preview's also carries a `pr` tag.
- **Google Analytics (GA4)** — page view tracking and user analytics, loaded only when `GOOGLE_ANALYTICS_ID` is set.

---

## Request lifecycle

1. User's browser makes a request to the Pragmatic Papers domain.
2. **Cloudflare** receives the request. A public page it has cached is answered from the edge; otherwise the request is forwarded to the Hetzner VPS.
3. **Coolify / Docker** routes the request to the running Next.js container.
4. **Next.js** serves the response — either a pre-rendered static page from the build, or a dynamically server-rendered page.
5. If the request is to `/admin` or a Payload API route, **PayloadCMS** handles it, querying **PostgreSQL** as needed.
6. The browser renders the React page and loads **Google Analytics** for tracking.

---

## Key conventions

- Static rendering is preferred by default; dynamic rendering is opted into explicitly per route.
- PayloadCMS content is fetched at build time where possible to maximise static output.
- Public pages are cached at Cloudflare's edge for 10 minutes (`s-maxage=600`) and may be served stale for up to a day while they revalidate (`stale-while-revalidate=86400`, set in `next.config.ts`). When an editor saves content readers see, the save's `revalidate*` hook clears Next's cache and purges that deployment's hostname at the edge.
- All environment-specific config (database URLs, API keys) is managed through Coolify's environment variable UI — never committed to the repo.
