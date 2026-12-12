# frontend

The React app of Expandly ERP (React 19, Vite, Tailwind CSS 4, JavaScript). It is still the default Vite starter page.

## Commands

Run these from this folder:

```bash
yarn install --frozen-lockfile   # install dependencies
yarn build                       # build into ../public
yarn lint                        # run ESLint
yarn dev                         # Vite dev server (not connected to the Frappe backend yet)
```

After `yarn build`, run `bench --site development.localhost clear-cache`.

## How it is served

The build writes `js/expandly_frontend.js` and `css/expandly_frontend.css` into `expandly_erp/public`. The pages `/dashboard` and `/onboarding` (in `expandly_erp/www`) load these two files. Build output is not committed.

## Structure

| Folder | Contents |
|---|---|
| `src/app` | Router, providers, layout |
| `src/features/<module>` | Pages and components of one module |
| `src/components` | Shared UI components |
| `src/hooks` | Shared React hooks |
| `src/lib` | Frappe client, API helpers, utils |
| `src/types` | Shared type definitions |
