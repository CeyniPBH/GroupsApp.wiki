# Root files.
 - `Dockerfile`— Container build instructions.
 - `docer-compose.yml`— Local container orchestration setup.
 - `entrypoint.sh` — Startup script for the container.
 - `package.json` — Frontend dependencies and npm scripts.
 - `tsconfig.json`, `tsconfig.app.json`, `tsconfig.node.json` — TypeScript configuration.
 - `vite.config.ts` — Vite build and dev server configuration.
 - `eslint.config.js` — ESLint rules.
 - `index.html` — Root HTML page.
 - `nginx.conf` — NGINX configuration for production or container hosting.

## Main Files.
1. `public` — Static assest served by Vite at runtime.
2. `src` — Main frontend application source code.
3. `App.tsx` — Main app component and route definitions.
4. `main.tsx` — Application entry point that bootstraps React.
5. `vite-env.d.ts` — TypeScript defintions for Vite-specific imports.
6. `services` — API and socket integration layer.
  - `api.ts` — Configuration of API client and HTTP request.
  - `socket.ts` — Socket.IO client setup for realtime messaging.
7. `pages` — Hogher-level page views (`Home.tsx`, `login.tsx`, `Register.tsx`).
8. `components` — Reusable UI components organized by function.
9. `auth/` — Authentication pages and forms (`login.tsx`, `Register.tsx`).
10. `layout` — Layout compnents and shred UI wrappers.
  - `MenuDrawer/MenuDrawer.tsx`
  - `MenuDrawer/MenuDrawer.css`
  - ``MenuDrawer/OrganicBackground.css`

