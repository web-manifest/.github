<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/web-manifest/webmanifest/main/assets/logo-dark.svg">
  <img src="https://raw.githubusercontent.com/web-manifest/webmanifest/main/assets/logo.svg" alt="webmanifest logo" width="88" height="88">
</picture>

## webmanifest

**Check, validate and generate web app manifests**

See if any website is installable, find mistakes in `manifest.json` and `site.webmanifest` files,<br>
and make every icon your app needs from one PNG. One tiny package, no dependencies.

**check** · **validate** · **icons** · **generate** · **installable** · **CLI** · **no dependencies**

[GitHub](https://github.com/web-manifest/webmanifest) · [npm](https://www.npmjs.com/package/webmanifest) · 🌐 [aibotsdb.com](https://aibotsdb.com)

</div>

### 🧰 Projects

**[webmanifest](https://github.com/web-manifest/webmanifest)**<br>
The web app manifest toolkit: check whether any site is installable (it loads every icon and runs Chrome's install checklist), validate manifests against the W3C spec with clear messages, generate new ones, and make 192, 512, maskable, Apple and favicon icons from one PNG with no native dependencies.

**[robots-dot-txt](https://github.com/robots-dot-txt/robots.txt)**<br>
Check, test and generate robots.txt files, and see which AI bots a site blocks.

**[llms-dot-txt](https://github.com/llms-dot-txt/llms-txt)**<br>
Generate, validate and parse llms.txt files: tell AI assistants what to read.

**[ai-bots-db](https://github.com/ai-bots-db/ai-bots-db)**<br>
The open database of AI crawlers & bots: who runs each one, its official IP ranges, and how to block it.

**[user-agents.txt](https://github.com/user-agents-txt/user-agents.txt)**<br>
Plain-text lists of bot user-agents by purpose: AI bots, search engines, SEO tools, monitoring and more.

### 🚀 Use it in one minute

| You want | Run |
|---|---|
| See if a website is installable | `npx webmanifest check example.com` |
| Find mistakes in your manifest | `npx webmanifest validate public/site.webmanifest` |
| Make every icon from one PNG | `npx webmanifest icons logo.png -o public/icons` |
| Write a manifest | `npx webmanifest generate --name "My App" -o public/site.webmanifest` |
| A ready-made sample to edit | [`site.webmanifest`](https://github.com/web-manifest/webmanifest/blob/main/examples/site.webmanifest) · [`manifest.json`](https://github.com/web-manifest/webmanifest/blob/main/examples/manifest.json) |
| Use it in JavaScript / TypeScript | `npm install webmanifest` |

### 🤝 Contribute

Found a manifest that gets a wrong result, or a PNG that doesn't convert well? [Report it](https://github.com/web-manifest/webmanifest/issues/new?template=bug.yml) with the URL or file. Framework integrations (Next.js, Astro, Vite…) are welcome too, see [CONTRIBUTING.md](https://github.com/web-manifest/webmanifest/blob/main/CONTRIBUTING.md).

### 💖 Support

webmanifest is free and always will be. ⭐ [Star the repo](https://github.com/web-manifest/webmanifest) to follow updates, or [become a sponsor](https://aibotsdb.com/sponsors) to support the whole AI Bots DB family.

<sub>Code: MIT · An independent implementation of the W3C Web App Manifest specification.</sub>
