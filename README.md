# sanity-plugin-plausible-analytics

[![npm version](https://img.shields.io/npm/v/sanity-plugin-plausible-analytics.svg)](https://www.npmjs.com/package/sanity-plugin-plausible-analytics)

> Inspired by https://www.sanity.io/plugins/plausible-iframe for v2.

![Example image](image.png)

## Compatibility

| `sanity-plugin-plausible-analytics` | Sanity                | React          |
| ----------------------------------- | --------------------- | -------------- |
| `^3.0.0`                            | `^6.27.0 \|\| ^7.0.0` | `^19.2.2`      |
| `^2.0.0`                            | `^5.0.0 \|\| ^6.0.0`  | `^19.2`        |
| `^1.0.0`                            | `^3.0.0 \|\| ^4.0.0`  | `^18 \|\| ^19` |

See the [changelog](CHANGELOG.md) for details on what changed in each major.

## Plausible configuration

- Create a shared link without password protection.
- Add the shared link to the plugin configuration.

## Installation

```sh
pnpm install sanity-plugin-plausible-analytics
```

## Usage

Add it as a plugin inside the dashboardTool in `sanity.config.ts` (or .js):

```ts
import {dashboardTool} from '@sanity/dashboard'
import {defineConfig} from 'sanity'
import {plausibleWidget} from 'sanity-plugin-plausible-analytics'

export default defineConfig({
  //...

  plugins: [
    dashboardTool({
      widgets: [
        plausibleWidget({
          url: 'https://plausible.io/share/your-project?auth=xxxx',
        }),
      ],
    }),
  ],
})
```

### Options

- `url` - Required - the shared link from plausible
- `title` - Optional - defaults to 'Plausible Analytics'
- `height` - Optional - defaults to 'calc(100vh - 143px)'

## License

[MIT](LICENSE) © Stijn

## Develop & test

This plugin uses [@sanity/plugin-kit](https://github.com/sanity-io/plugin-kit)
with default configuration for build & watch scripts.

See [Testing a plugin in Sanity Studio](https://github.com/sanity-io/plugin-kit#testing-a-plugin-in-sanity-studio)
on how to run this plugin with hotreload in the studio.
