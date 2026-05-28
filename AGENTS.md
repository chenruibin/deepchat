# AGENTS.md

## Cursor Cloud specific instructions

### Overview

DeepChat is a cross-platform Electron desktop AI chat client built with Vue 3 + TypeScript. It is a single-package project (not a monorepo) with no external database or backend services—SQLite is embedded in-process.

### Key Commands

| Task | Command |
|------|---------|
| Install deps | `npm install` |
| Install sharp (Linux x64) | `npm install --cpu=x64 --os=linux sharp` |
| Install MCP runtime | `npm run installRuntime:linux:x64` |
| Dev (Linux) | `npm run dev:linux` |
| Build (Vite only) | `npx electron-vite build` |
| Lint | `npm run lint` |
| Typecheck (node) | `npm run typecheck:node` |
| Typecheck (web) | `npm run typecheck:web` |
| Format | `npm run format` |

### Non-obvious caveats

- **Typecheck OOMs in constrained environments**: `npm run typecheck` (which runs both `typecheck:node` and `typecheck:web`) requires substantial memory (>12 GB heap). In Cloud Agent VMs with 16 GB RAM, it will OOM. Use `npx electron-vite build` as a practical compilation check instead—it successfully compiles the full app.
- **Electron rendering on virtual displays**: When running via `DISPLAY=:1` (Xvfb), the app launches and the main process works correctly, but WebContentsView compositing may render as a blank white area. This is a known Xvfb limitation with GPU-accelerated compositing—it does not indicate a code bug.
- **`npm run dev:linux`** uses `--noSandbox` flag required for running Electron without root/suid sandbox on Linux.
- **No lockfile committed**: The repository has no `package-lock.json`, `yarn.lock`, or `pnpm-lock.yaml`. Use `npm install` (the README and package.json scripts reference npm).
- **`postinstall` script**: Runs `electron-builder install-app-deps` which rebuilds native modules (better-sqlite3, sharp) for the Electron version. This happens automatically during `npm install`.
- **Lint has pre-existing issues**: The codebase currently has ~875 lint issues (mostly `@typescript-eslint/explicit-function-return-type`). These are pre-existing, not introduced by agent changes.
- **Multi-window architecture**: The app uses a "shell" window (tab bar) plus child `WebContentsView` instances for content. Entry points are `src/renderer/shell/index.html` (shell) and `src/renderer/index.html` (content views).
