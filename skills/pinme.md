---
name: pinme
source: https://github.com/glitternetwork/pinme
stars: 3171
description: Deploy your frontend in a single command. Zero-config frontend deployment tool — no servers, no accounts, no setup. Build a static site, generate a page with AI, or export your frontend, then deploy instantly.
---

# PinMe — Zero-Config Frontend Deployment

Deploy your site in one command. No servers. No accounts. No setup.

## Quick Start

```bash
npm install -g pinme
npm run build
pinme upload dist
```

You'll get a preview URL like `https://pinme.eth.limo/#/preview/*`

## Commands

| Command | Description |
|---------|-------------|
| `pinme upload <path>` | Upload file/directory to IPFS |
| `pinme upload <path> --domain <name>` | Upload and bind to domain (VIP) |
| `pinme import <car-file>` | Import CAR file |
| `pinme export <CID>` | Export IPFS content as CAR file |
| `pinme list` / `pinme ls` | View upload history |
| `pinme rm <hash>` | Remove file from IPFS |
| `pinme set-appkey` | Set API key for auth |
| `pinme show-appkey` | View current API key |
| `pinme my-domains` | List your domains |

## AI Execution Protocol

1. Check Node.js version (requires 16.13.0+)
2. Install PinMe CLI if not installed
3. Identify static file directory (priority: `dist/` → `build/` → `out/` → `public/`)
4. Validate: folder exists, contains `index.html`
5. **Router mode check**: Ensure hash mode (`/#/about`), not history mode (`/about`)
6. Execute `pinme upload <folder>`
7. Return preview URL

## Static Directory Detection

| Directory | Framework |
|-----------|-----------|
| `dist/` | Vite, Vue CLI, Angular |
| `build/` | Create React App |
| `out/` | Next.js static export |
| `public/` | Pure static sites |

## Important Rules

- Do NOT upload: `node_modules`, `.env`, `.git`, `src/`, config files
- Ensure router uses **hash mode** for IPFS compatibility
- Upload limits: single file 200MB, total directory 1GB
- For Vite projects, set `base: './'` in vite.config.js

## GitHub Actions Integration

```yaml
name: Deploy to PinMe
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '18'
      - run: npm ci && npm run build
      - run: npm install -g pinme
      - run: pinme set-appkey "${{ secrets.PINME_APPKEY }}"
      - run: pinme upload dist --domain "${{ secrets.PINME_DOMAIN }}"
```
