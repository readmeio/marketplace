# `<SdkExplorer/>`

## Overview

Turn your SDKs into a docs page with install snippets, the package README, a typed API reference, and source. It reads public packages from npm, PyPI, NuGet, RubyGems, and the Go module proxy, and can show one SDK per language behind a switcher. With no props, it shows a built-in example SDK.

<img src="sdk-explorer.png" width="800" />

## Usage

An npm package:

```mdx
<SdkExplorer package="<your-package>" />
```

One SDK per language, with a language switcher:

```mdx
<SdkExplorer packages="npm:<your-package>, pypi:<your-package>, nuget:<Your.Package>, gem:<your-gem>, go:<github.com/you/your-module>" />
```

A specific file, from jsDelivr, unpkg, or any server that allows cross-origin requests:

```mdx
<SdkExplorer url="https://cdn.jsdelivr.net/npm/<your-package>/dist/index.min.js" />
```

With no `url`, `package`, or `packages`, the component shows a built-in example package, `@acme/sdk`, for a fictional company.

## Props

| Prop          | Type   | Description                                                                                                                                                                 |
| ------------- | ------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `package`     | string | The package to show. npm by default; prefix another registry with `pypi:`, `nuget:`, `gem:`, or `go:`. Add `@1.2.3` for a version.                                          |
| `packages`    | string | A comma-separated list of packages, one per language, shown behind a language switcher. Labels default to the language; set your own with `Label=`, such as `Node.js=npm:acme`. |
| `url`         | string | A specific SDK file. A jsDelivr or unpkg npm URL also shows the package details.                                                                                            |
| `version`     | string | The version to show. Defaults to the latest.                                                                                                                                |
| `title`       | string | Replaces the package name in the header.                                                                                                                                    |
| `description` | string | Replaces the package description.                                                                                                                                           |
| `docsUrl`     | string | Adds a Documentation button that links to this URL.                                                                                                                         |
| `install`     | string | Replaces the install tabs with your own command, for example one that uses a private registry.                                                                              |
| `defaultTab`  | string | The tab to open first: `overview`, `api`, `source`, or `files`.                                                                                                             |
| `tabs`        | string | A comma-separated list of the tabs to show, such as `"overview, api"`.                                                                                                      |
| `compact`     | string | Set to `"true"` to hide the size and format details.                                                                                                                        |
| `cdn`         | string | Set to `"unpkg"` to load npm files from unpkg instead of jsDelivr.                                                                                                          |

## What each registry shows

| Registry          | Overview | Versions | Install tabs                         | API reference | Source |
| ----------------- | -------- | -------- | ------------------------------------ | ------------- | ------ |
| npm               | README   | Yes      | npm, yarn, pnpm, import, CDN with SRI | Yes, from the package's types or `@types` | Yes |
| PyPI              | README   | Yes      | pip, uv, Poetry                      | No            | No     |
| NuGet             | README   | Yes      | .NET CLI, PackageReference, Package Manager | No     | No     |
| RubyGems          | Summary  | Latest only | Bundler, Gemfile, gem             | No            | No     |
| Go module proxy   | `go.mod` | Yes      | go get, import                       | No            | No     |

crates.io, Packagist, and Maven Central don't allow requests from a browser, so Rust, PHP, and Java packages can't be shown.

## Features

- Follows your project's light and dark themes, and uses its fonts and colors
- Reads packages in the reader's browser but never runs them
- Treats READMEs and type files as untrusted: no raw HTML is injected, and links are checked before they render
- Keyboard-accessible tabs
- Only public packages can be shown
