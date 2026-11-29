# Aamul Footwear

Aamul Footwear is a React storefront for Aamul's handcrafted Mojdi and traditional Indian footwear business in Anand, Gujarat. It includes a product catalogue, product detail pages, an in-browser shopping bag, contact and newsletter sections, SEO metadata, and structured local-business data.

Live site: https://aamul.vercel.app  
Production domain: https://aamulfootwear.com

## Technology stack

- React 19 and TypeScript
- Vite 7
- Tailwind CSS 4
- Wouter for routing
- TanStack React Query
- Radix UI and shadcn-style components
- Framer Motion
- Firebase client SDK
- pnpm workspaces

The repository is also organized as a monorepo with shared libraries and generated API packages, although the active storefront is `artifacts/aamul-footwear`.

## Repository layout

```text
artifacts/aamul-footwear/  Main React/Vite storefront
artifacts/api-server/      Express API server, if used by the workspace
lib/api-spec/              OpenAPI specification and code generation
lib/api-client-react/      Generated React Query API client
lib/api-zod/               Generated Zod validation schemas
lib/db/                    Drizzle database models and connection
scripts/                   TypeScript workspace utilities
attached_assets/           Shared static assets
```

## Prerequisites

- Node.js 24 (recommended)
- pnpm 10 or newer
- Git

Enable pnpm if needed:

```bash
corepack enable
corepack prepare pnpm@latest --activate
```

## Local setup

```bash
git clone https://github.com/Yas-esh99/aamul_web.git
cd aamul_web
pnpm install
pnnpm --filter @workspace/aamul-footwear run dev
```

Open the local address printed by Vite, normally `http://localhost:5173`.

### Environment variables

The storefront currently reads Firebase configuration through Vite variables. Create a local environment file if Firebase-backed features are needed:

```dotenv
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=
```

Place environment-specific values in `artifacts/aamul-footwear/.env.local` for local development. Never commit private credentials or service-account keys. Vite variables prefixed with `VITE_` are included in browser bundles and must not contain secrets.

`PORT` and `BASE_PATH` are optional Vite configuration variables:

- `PORT`: development server port; defaults to `5173`
- `BASE_PATH`: deployment base path; defaults to `/`

## Available commands

From the repository root:

| Command | Purpose |
|---|---|
| `pnpm install` | Install workspace dependencies |
| `pnpm run typecheck` | Type-check the project references and artifacts |
| `pnpm run build` | Type-check and build all workspace packages |
| `pnpm --filter @workspace/aamul-footwear run dev` | Start the storefront development server |
| `pnpm --filter @workspace/aamul-footwear run build` | Build the storefront for production |
| `pnpm --filter @workspace/aamul-footwear run serve` | Preview the production storefront |

## Production build

```bash
pnpm --filter @workspace/aamul-footwear run build
```

The Vite build writes to `artifacts/aamul-footwear/dist` when running on Vercel. The package is configured with SPA rewrites so client-side routes resolve to `index.html`.

## Vercel deployment

The repository includes `vercel.json` and `artifacts/aamul-footwear/vercel.json`. A Vercel project can use:

- Build command: `pnpm --filter @workspace/aamul-footwear run build`
- Output directory: `artifacts/aamul-footwear/dist`
- Framework: Vite

Configure the environment variables listed above in Vercel before deployment. Re-run the build after changing public Firebase configuration.

## Development notes

- Pages are lazy-loaded from `artifacts/aamul-footwear/src/pages/`.
- Shared UI components live in `src/components/ui/`.
- Layout components live in `src/components/layout/`.
- Application route definitions are in `src/App.tsx`.
- Static public assets live in `artifacts/aamul-footwear/public/`.
- The Vite `@` alias resolves to `src/`, and `@assets` resolves to the repository's `attached_assets/` directory.

## Contributing

1. Create a focused feature or fix branch.
2. Keep changes typed and consistent with the existing workspace style.
3. Run `pnpm run typecheck` and `pnpm --filter @workspace/aamul-footwear run build` before opening a pull request.
4. Do not commit generated build output or local environment files.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
