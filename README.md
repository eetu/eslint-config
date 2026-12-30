# @anarkisti/eslint-config

Shared ESLint flat configs for Node, React, Svelte and plain web projects in TypeScript.
They sort imports, remove unused ones and leave formatting to Prettier.

For a new project, or one on TypeScript 7, use
[`@anarkisti/biome-config`](https://github.com/eetu/biome-config), which formats and lints
in one tool. This package is for projects that still run ESLint, and they need to stay on
TypeScript 6 because typescript-eslint doesn't support 7.

## Install

```bash
yarn add -D @anarkisti/eslint-config eslint typescript@6
```

## Use it

Create `eslint.config.js` with the config for the project:

```javascript
import config from "@anarkisti/eslint-config/react";

export default config;
```

| Config                                  | Adds                                                            |
| --------------------------------------- | --------------------------------------------------------------- |
| `@anarkisti/eslint-config` (or `/node`) | ESLint and typescript-eslint recommended rules, import sorting  |
| `@anarkisti/eslint-config/react`        | the Node config, `@eslint-react` rules and a fast-refresh check |
| `@anarkisti/eslint-config/web`          | the Node config and browser globals                             |
| `@anarkisti/eslint-config/svelte`       | the Node config, Svelte and SvelteKit rules, browser globals    |

The Svelte config is a function that takes the project's `svelte.config.js`, because some
rules need to know how SvelteKit is set up:

```javascript
import svelte from "@anarkisti/eslint-config/svelte";

import svelteConfig from "./svelte.config.js";

export default svelte(svelteConfig);
```

To change a rule, spread the config and add to it:

```javascript
import config from "@anarkisti/eslint-config";

export default [
  ...config,
  {
    rules: {
      "no-console": "error",
    },
  },
];
```

Formatting needs `prettier`, and `prettier-plugin-svelte` in a Svelte project.
