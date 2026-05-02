# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

```bash
pnpm install       # Install dependencies
pnpm dev           # Start dev server on port 3000
pnpm build         # Build for production
pnpm test          # Run tests with Vitest
pnpm lint          # Lint with ESLint
pnpm format        # Format with Prettier + fix lint issues
pnpm check         # Check formatting without fixing

# Database (Drizzle + MySQL)
pnpm db:generate    # Generate migrations
pnpm db:migrate     # Run migrations
pnpm db:push        # Push schema to database
pnpm db:studio      # Open Drizzle Studio
```

## Architecture

### Stack
- **TanStack Start** - SSR framework with file-based routing
- **TanStack Router** - Routing with built-in loaders and SSR query integration
- **TanStack Query** - Data fetching and caching
- **Better Auth** - Authentication (email/password, cookies)
- **Drizzle ORM + MySQL** - Database with type-safe schema
- **ORPC** - RPC layer (type-safe API similar to tRPC)
- **MCP (Model Context Protocol)** - AI tool integration via `/mcp` endpoint
- **Paraglide** - Internationalization (i18n) with localized URLs
- **Tailwind CSS + shadcn/ui** - Styling with Radix primitives

### Routing Structure
- Routes live in `src/routes/` using file-based routing
- `__root.tsx` defines the root layout (shell with devtools)
- Route handlers for API endpoints use the `server.handlers` pattern
- Loader data is fetched via `Route.useLoaderData()` in components

### RPC (ORPC)
- Router defined in `src/orpc/router/` with procedures in `src/orpc/router/todos.ts`
- Client created in `src/orpc/client.ts`
- Exposed at `/api.rpc.$` route pattern

### MCP Server
- Server instance in `src/routes/mcp.ts` registers tools and resources
- Handler uses in-memory transport for request/response cycle
- Tools defined directly in the route file (e.g., `addTodo`)

### Database Schema
- Schema in `src/db/schema.ts` using Drizzle table definitions
- Connection in `src/db/index.ts`
- `BETTER_AUTH_SECRET` env var required for auth

### Authentication
- Better Auth configured in `src/lib/auth.ts`
- Uses TanStack Start cookies plugin for SSR compatibility
- Protected routes can check `await auth().getSession()` in loaders

### i18n
- Messages in `project.inlang/messages/`
- Paraglide generates output to `src/paraglide/`
- `getLocale()` from `#/paraglide/runtime` for current locale

### Component Libraries
- shadcn/ui components in `src/components/ui/`
- Add new components: `pnpm dlx shadcn@latest add <component>`
- UI utilities in `src/lib/utils.ts` (cn helper, etc.)

### Environment Variables
- Add to `src/env.ts` using `@t3-oss/env-core` for type safety
- Required: `DATABASE_URL`, `BETTER_AUTH_SECRET`
- API keys (e.g., `ANTHROPIC_API_KEY`) for AI features