# nawacraft_site

Nawacraft official website and portfolio. Built with Next.js (App Router), TypeScript, and Tailwind CSS.

## Getting Started

First, install dependencies:

```bash
pnpm install
```

Then, run the development server:

```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Build

To create a production build:

```bash
pnpm build
```

## Deploy to Cloudflare Workers

The `Deploy to Cloudflare Workers` GitHub Actions flow builds and deploys each push
to `main`. You can also run it from the repo's Actions tab on `main`.
The CapRover flow in `deploy.yml` also still runs on pushes to `main`.

One-time setup:

1. In Cloudflare, create an API token with the **Edit Cloudflare Workers** template.
   Limit it to the account that will host this site.
2. In GitHub, go to **Settings > Secrets and variables > Actions**. Add these repo secrets:
   - `CLOUDFLARE_API_TOKEN`: the token from step 1.
   - `CLOUDFLARE_ACCOUNT_ID`: your Cloudflare account ID.
3. Check the `name` field in `wrangler.jsonc`. The first deploy
   creates it if it does not exist. Use an existing Worker's name to update it.
4. Push to `main` or run the flow from the Actions tab.

The site uses OpenNext to adapt the Next.js build for Workers. This keeps the
same Next.js build used by Docker. The static page cache uses Workers assets;
it needs no R2 bucket. Changes go live with each deploy. If you add runtime
cache updates (ISR), set up a writable cache first.

The `IMAGES` binding serves `next/image` requests through Cloudflare Images.
Check that Images transformations are enabled for your account.

To test the Workers build on your machine (Node.js 22.12 or newer):

```bash
pnpm preview:cloudflare
```

To deploy from your machine:

```bash
pnpm exec wrangler login
pnpm build:cloudflare
pnpm deploy:cloudflare
```

Run `pnpm cf-typegen` after you change bindings in `wrangler.jsonc`.

The flow deploys to a `workers.dev` URL. To serve `nawacraft.com`, add a custom
domain to the Worker in Cloudflare after you check the first deploy.

See [Cloudflare's GitHub Actions guide](https://developers.cloudflare.com/workers/ci-cd/external-cicd/github-actions/)
and [OpenNext setup](https://opennext.js.org/cloudflare/get-started).
