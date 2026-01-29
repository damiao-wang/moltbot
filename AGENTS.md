# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

**Moltbot** is a personal AI assistant that runs on user devices and integrates with messaging channels (WhatsApp, Telegram, Slack, Discord, Signal, iMessage, etc.). It combines a CLI gateway, multi-channel messaging system, agent framework, and native mobile/desktop apps.

- Repo: https://github.com/moltbot/moltbot
- Docs: https://docs.molt.bot (Mintlify)
- Runtime: Node 22+ (Bun optional for dev)
- Package manager: pnpm

## Build & Development Commands

```bash
# Install dependencies
pnpm install

# Build (TypeScript compile + bundle assets)
pnpm build

# Run CLI in dev mode
pnpm moltbot <command>
# or: pnpm dev

# Dev loop with auto-reload
pnpm gateway:watch

# Type-check only
tsc --noEmit

# Lint (oxlint) / Format (oxfmt)
pnpm lint
pnpm format
pnpm lint:fix    # auto-fix lint + format issues
```

## Testing

```bash
# Run all unit/integration tests
pnpm test

# Run with coverage
pnpm test:coverage

# Run a single test file
pnpm test src/path/to/file.test.ts

# Watch mode
pnpm test:watch

# E2E tests
pnpm test:e2e

# Live tests (requires real API keys)
CLAWDBOT_LIVE_TEST=1 pnpm test:live
# or: LIVE=1 pnpm test:live (includes provider live tests)

# Docker-based tests
pnpm test:docker:live-models
pnpm test:docker:onboard
```

- Framework: Vitest with V8 coverage (70% threshold)
- Tests colocated as `*.test.ts`; e2e as `*.e2e.test.ts`
- Full testing guide: `docs/testing.md`

## Architecture Overview

```
src/
├── cli/              # CLI entry points & command wiring
├── commands/         # Command implementations (agent, config, channels, etc.)
├── gateway/          # WebSocket control plane (server, RPC methods, protocol)
├── agents/           # LLM agent orchestration (Pi runtime, tools, auth)
├── channels/         # Shared channel logic (registry, routing, allowlists)
├── telegram/         # Telegram channel (grammY)
├── discord/          # Discord channel
├── slack/            # Slack channel (Bolt)
├── signal/           # Signal channel
├── imessage/         # iMessage channel
├── web/              # WhatsApp Web (Baileys)
├── line/             # LINE channel
├── config/           # Configuration management (Zod schemas, session store)
├── memory/           # Vector embeddings & hybrid search
├── infra/            # Infrastructure utilities (ports, env, errors)
├── plugins/          # Plugin system (loader, validation)
├── plugin-sdk/       # Public API for extension developers
├── media/            # Media processing pipeline
├── routing/          # Message routing between channels/agents
├── tui/              # Terminal UI
├── wizard/           # Onboarding wizard
└── terminal/         # Terminal utilities (palette, tables)

extensions/           # Plugin packages (29+: matrix, msteams, zalo, etc.)
apps/
├── macos/            # SwiftUI macOS menu bar app
├── ios/              # Swift iOS app
├── android/          # Kotlin Android app
└── shared/           # Shared mobile code (MoltbotKit)

ui/                   # Web UI (separate workspace)
docs/                 # Mintlify documentation
skills/               # Bundled AI skills
```

### Key Patterns

- **Dependency Injection**: CLI commands use `createDefaultDeps()` from `src/cli/deps.ts`
- **Channel Registry**: `src/channels/registry.ts` + extensions auto-register via plugin system
- **Gateway Protocol**: WebSocket RPC in `src/gateway/protocol/` with typed schemas
- **Config Validation**: Zod schemas in `src/config/`
- **Session Storage**: Encrypted JSON in `~/.clawdbot/sessions/`

## Project Structure

- **Source code**: `src/` (CLI in `src/cli`, commands in `src/commands`)
- **Tests**: colocated `*.test.ts`
- **Plugins**: `extensions/*` (workspace packages with isolated deps)
- **Docs**: `docs/` (Mintlify at docs.molt.bot)
- **Built output**: `dist/`

### Plugin Dependencies

- Keep plugin-only deps in the extension `package.json`, not root
- Avoid `workspace:*` in `dependencies` (breaks npm install)
- Put `moltbot` in `devDependencies` or `peerDependencies`

### Messaging Channels

When refactoring shared logic (routing, allowlists, pairing), consider **all** channels:
- Core: `src/telegram`, `src/discord`, `src/slack`, `src/signal`, `src/imessage`, `src/web`, `src/line`
- Extensions: `extensions/*` (msteams, matrix, zalo, etc.)
- Update `.github/labeler.yml` when adding channels/extensions

## Coding Style

- **TypeScript ESM** with strict typing; avoid `any`
- **Linting**: oxlint (run `pnpm lint` before commits)
- **Formatting**: oxfmt
- **Comments**: Brief comments for tricky/non-obvious logic
- **File size**: Aim for ~500-700 LOC; split when it improves clarity
- **Naming**: "Moltbot" for product/docs; `moltbot` for CLI/paths/config
- Use existing patterns from `createDefaultDeps` for CLI options

## Commit & PR Guidelines

- **Commits**: Use `scripts/committer "<msg>" <file...>` for scoped staging
- **Messages**: Concise, action-oriented (e.g., `CLI: add verbose flag to send`)
- **Changelog**: Keep latest released version at top; add entry with PR # and thanks
- **PR review**: Use `gh pr view`/`gh pr diff`; do not switch branches
- **Merge**: Prefer rebase when commits are clean; squash when messy

### PR Merge Flow

1. Create temp branch from `main`
2. Merge PR (prefer rebase/squash)
3. Apply fixes, add changelog entry
4. Run full gate: `pnpm lint && pnpm build && pnpm test`
5. Commit, merge back to `main`
6. If new contributor: `bun scripts/update-clawtributors.ts`

## Docs Linking (Mintlify)

- Internal links: root-relative, no `.md` (e.g., `[Config](/configuration)`)
- Anchors: `[Hooks](/configuration#hooks)`
- Avoid em dashes/apostrophes in headings (breaks anchors)
- README: use full `https://docs.molt.bot/...` URLs
- Keep content generic; no personal device names/paths

## Release Channels

- **stable**: tagged releases (`vYYYY.M.D`), npm dist-tag `latest`
- **beta**: prerelease (`vYYYY.M.D-beta.N`), npm dist-tag `beta`
- **dev**: moving head on `main`

## Version Locations

- CLI: `package.json`
- iOS: `apps/ios/Sources/Info.plist` (CFBundleShortVersionString/CFBundleVersion)
- Android: `apps/android/app/build.gradle.kts` (versionName/versionCode)
- macOS: `apps/macos/Sources/Moltbot/Resources/Info.plist`

## Native Apps

### SwiftUI (macOS/iOS)

- Prefer `Observation` framework (`@Observable`, `@Bindable`) over `ObservableObject`
- Gateway runs as menubar app; restart via app or `scripts/restart-mac.sh`
- macOS logs: `./scripts/clawlog.sh`
- Do not rebuild macOS app over SSH

### Mobile Testing

- Check for connected real devices before using simulators
- "Restart apps" means rebuild and relaunch, not just kill/launch

## CLI Progress & Terminal

- Progress UI: use `src/cli/progress.ts` (osc-progress + @clack/prompts)
- Colors: use `src/terminal/palette.ts` (no hardcoded colors)
- Tables: use `src/terminal/table.ts` for ANSI-safe wrapping

## Tool Schema Guardrails

- Avoid `Type.Union` in tool input schemas; no `anyOf`/`oneOf`/`allOf`
- Use `stringEnum`/`optionalStringEnum` for string lists
- Use `Type.Optional(...)` instead of `... | null`
- Keep top-level schema as `type: "object"` with `properties`
- Avoid raw `format` property names (reserved keyword in some validators)

## Multi-Agent Safety

- Do **not** create/apply/drop `git stash` unless explicitly requested
- Do **not** switch branches unless explicitly requested
- When user says "commit", scope to your changes only
- When user says "push", may `git pull --rebase` but never discard others' work
- When you see unrecognized files, continue; commit only your changes

## Security & Configuration

- Credentials: `~/.clawdbot/credentials/`
- Sessions: `~/.clawdbot/sessions/`
- Config: `~/.clawdbot/config.json`
- Never commit real phone numbers, videos, or live config values
- Treat inbound DMs as untrusted input

## Dependency Management

- Patched deps must use exact versions (no `^`/`~`)
- Never edit `node_modules`
- Patching requires explicit approval
- Never update the Carbon dependency

## Troubleshooting

- Run `moltbot doctor` for migration issues or legacy config warnings
- Session logs: `~/.clawdbot/agents/<agentId>/sessions/*.jsonl`

## GitHub Issues/Comments

Use literal multiline strings or `-F - <<'EOF'` for real newlines; never embed `\\n`.

## VM Operations (exe.dev)

```bash
# Access
ssh exe.dev && ssh vm-name

# Update
sudo npm i -g moltbot@latest

# Restart gateway
pkill -9 -f moltbot-gateway || true
nohup moltbot gateway run --bind loopback --port 18789 --force > /tmp/moltbot-gateway.log 2>&1 &

# Verify
moltbot channels status --probe
ss -ltnp | rg 18789
```

## NPM Publish (1Password)

```bash
# In fresh tmux session
eval "$(op signin --account my.1password.com)"
op read 'op://Private/Npmjs/one-time password?attribute=otp'
npm publish --access public --otp="<otp>"
```

Release guardrails: do not change versions or run publish steps without explicit consent.
