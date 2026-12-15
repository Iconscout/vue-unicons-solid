# Vue Unicons Solid

<a href="https://www.npmjs.com/package/@iconscout/vue-unicons-solid"><img src="https://img.shields.io/npm/v/@iconscout/vue-unicons-solid?style=flat-square&color=1a66f0" alt="npm version"></a>
<a href="https://www.npmjs.com/package/@iconscout/vue-unicons-solid"><img src="https://img.shields.io/npm/dm/@iconscout/vue-unicons-solid?style=flat-square" alt="npm downloads per month"></a>

180+ [Unicons](https://iconscout.com/unicons/solid-icons?utm_source=github&utm_medium=readme&utm_campaign=vue-unicons-solid) Solid icons as Vue 2 components, designed by [IconScout](https://iconscout.com/unicons?utm_source=github&utm_medium=readme&utm_campaign=vue-unicons-solid). Each icon is a separate file, so you can import only the ones you use.

> This package is for **Vue 2** (2.6 or later). On Vue 3, use `UniIcon` from [`@iconscout/unicons/vue`](https://github.com/Iconscout/unicons#vue), which covers every Unicons style.

Browse and search the icons on [iconscout.com/unicons](https://iconscout.com/unicons/solid-icons?utm_source=github&utm_medium=readme&utm_campaign=vue-unicons-solid).

## Install

```bash
npm install @iconscout/vue-unicons-solid
# or
yarn add @iconscout/vue-unicons-solid
# or
pnpm add @iconscout/vue-unicons-solid
```

## Usage

```vue
<template>
  <uis-star size="32px" class="icon" />
</template>

<script>
import { UisStar } from '@iconscout/vue-unicons-solid'

export default {
  components: { UisStar }
}
</script>
```

To import a single file instead, use `import UisStar from '@iconscout/vue-unicons-solid/icons/uis-star.vue'`.

### Props

| Prop | Default | |
|---|---|---|
| `size` | `'1em'` | Width and height, as a CSS length |

The icon fills with `currentColor`, so set its colour with CSS `color` on the icon or a parent. Other attributes, such as `class` or `aria-label`, are passed to the `<svg>`. Each icon imports a small CSS file, so your bundler needs to handle CSS imports (Vue CLI and Vite do).

## Unicons Pro

[Unicons Pro](https://iconscout.com/unicons?utm_source=github&utm_medium=readme&utm_campaign=vue-unicons-solid) subscribers can install the Pro build of this package, with every Pro icon, from IconScout's private npm registry on Gemfury. It has the same package name, so your imports don't change.

1. **Get a token.** [Email us](mailto:support@iconscout.com?subject=Unicons%20Pro%20NPM%20token) from the email address on your IconScout account. Ask for a **Unicons Pro NPM token**: we generate a private Gemfury token for you. Treat it like a password.
2. **Point the `@iconscout` scope at the registry.** Add a `.npmrc` to your project:

   ```ini
   @iconscout:registry=https://npm-proxy.fury.io/iconscout/
   //npm-proxy.fury.io/iconscout/:_authToken=${ICONSCOUT_FURY_TOKEN}
   ```

   and set `ICONSCOUT_FURY_TOKEN` in your shell and CI. npm reads it from the environment, so the token never goes in the file. Don't commit a token.

3. **Install.** `npm install @iconscout/vue-unicons-solid` (or `yarn add` / `pnpm add`) now gets the Pro build.

Every `@iconscout` package then installs through this registry: `@iconscout/unicons` comes as its Pro build too, and packages with no Pro build install as usual.

## Other Unicons packages

| Package | For |
|---|---|
| [`@iconscout/unicons`](https://github.com/Iconscout/unicons) | Every style: web font, SVG modules, React and Vue 3 `UniIcon`, TypeScript types |
| [`@iconscout/react-unicons`](https://github.com/Iconscout/react-unicons) | React, Line |
| [`@iconscout/react-unicons-solid`](https://github.com/Iconscout/react-unicons-solid) | React, Solid |
| [`@iconscout/react-unicons-thinline`](https://github.com/Iconscout/react-unicons-thinline) | React, Thin Line |
| [`@iconscout/react-unicons-monochrome`](https://github.com/Iconscout/react-unicons-monochrome) | React, Monochrome |
| [`@iconscout/vue-unicons`](https://github.com/Iconscout/vue-unicons) | Vue 2, Line |
| [`@iconscout/vue-unicons-thinline`](https://github.com/Iconscout/vue-unicons-thinline) | Vue 2, Thin Line |
| [`@iconscout/react-native-unicons`](https://github.com/Iconscout/react-native-unicons) | React Native, Line |

There is also the [Unicons Figma plugin](https://www.figma.com/community/plugin/1334018023334266887), and the [IconScout MCP server](https://iconscout.com/mcp?utm_source=github&utm_medium=readme&utm_campaign=vue-unicons-solid) for AI assistants.

## Request an icon

Missing an icon? [Open an issue in the Unicons repo](https://github.com/Iconscout/unicons/issues/new?title=Icon%20request%3A%20) with its name and what it should show.

## License

Unicons are free for personal and commercial use under the [IconScout Simple License](LICENSE). Attribution is appreciated but not required.
