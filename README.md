# sv

Everything you need to build a Svelte project, powered by [`sv`](https://github.com/sveltejs/cli).

## Creating a project

If you're seeing this, you've probably already done this step. Congrats!

```sh
# create a new project
npx sv create my-app
```

To recreate this project with the same configuration:

```sh
# recreate this project
npx sv create --template minimal --types ts --add vitest="usages:unit,component" --install npm first_sv_app
```

## Developing

Once you've created a project and installed dependencies with `npm install` (or `pnpm install` or `yarn`), start a development server:

```sh
npm run dev

# or start the server and open the app in a new browser tab
npm run dev -- --open
```

## Local mock authentication

Set `PUBLIC_APP_URL=http://127.0.0.1:3001` in `.env`, then run `npm run mock:auth` and `npm run dev` in separate terminals. Open `/auth/register` and enter a username and terminal ID. Continue to login and enter a username and password. Both endpoints return fixed demo responses for any nonempty inputs.

## Building

To create a production version of your app:

```sh
npm run build
```

You can preview the production build with `npm run preview`.

> To deploy your app, you may need to install an [adapter](https://svelte.dev/docs/kit/adapters) for your target environment.
# chocs_v2
# chocs_v2
