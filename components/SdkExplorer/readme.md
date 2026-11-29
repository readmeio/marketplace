# `<SdkExplorer/>`

## Overview

Turn a JavaScript SDK into a docs page with install snippets, its README, a typed API reference, and source. Point it at an npm package on jsDelivr or unpkg, and readers get a version picker, copy-ready install commands, and a browsable file list. With no props, it shows a built-in example SDK.

<img src="sdk-explorer.png" width="800" />

## Usage

```mdx
<SdkExplorer url="https://cdn.jsdelivr.net/npm/<your-package>/dist/index.min.js" />
```

You can also pass the npm package name instead of a URL:

```mdx
<SdkExplorer package="<your-package>" version="1.2.3" />
```

With no `url` or `package`, the component shows a built-in example package, `@acme/sdk`, for a fictional company.

## Props

| Prop          | Type   | Description                                                                                                                                  |
| ------------- | ------ | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `url`         | string | The SDK file. A jsDelivr or unpkg npm URL shows the full package view. Any other URL that allows cross-origin requests shows the file only. |
| `package`     | string | An npm package name, used instead of `url`.                                                                                                  |
| `version`     | string | The version to show. Defaults to the latest.                                                                                                 |
| `title`       | string | Replaces the package name in the header.                                                                                                     |
| `description` | string | Replaces the package description.                                                                                                            |
| `docsUrl`     | string | Adds a Documentation button that links to this URL.                                                                                          |
| `defaultTab`  | string | The tab to open first: `overview`, `api`, `source`, or `files`.                                                                              |
| `tabs`        | string | A comma-separated list of the tabs to show, such as `"overview, api"`.                                                                       |

## Features

- Install tabs for npm, yarn, pnpm, an import line, and a CDN `<script>` tag pinned with a Subresource Integrity hash
- An Overview tab that renders the package README
- An API reference built from the package's TypeScript type definitions
- A Source tab with pretty printing, find, copy, and download
- A Files tab listing everything in the package
- Follows your project's light and dark themes
- Reads the SDK in the reader's browser from jsDelivr but never runs it
