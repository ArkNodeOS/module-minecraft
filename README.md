# Minecraft Server — Ark Node Module

> One-click Minecraft Java server — deploy, start, stop, monitor

**Icon:** ⛏️  
**Version:** 1.0.0  
**Author:** ArkNodeOS

## Installation

Install via the Ark Node dashboard or CLI:

```bash
ark install minecraft
```

Or from the registry directly:

```bash
ark install https://github.com/ArkNodeOS/module-minecraft
```

## What it does

One-click Minecraft Java server — deploy, start, stop, monitor.

This module integrates with the Ark Node platform to provide a self-hosted `minecraft` service on your personal server.

## Permissions Required

```json
["docker", "storage", "network"]
```

## API Routes

See `src/index.ts` for all available routes. All routes are served under `/modules/minecraft/`.

## Development

```bash
# Clone ark-node-core for local dev
git clone https://github.com/ArkNodeOS/ark-node-core
cd ark-node-core
npm install

# Run tests for this module
node --experimental-strip-types --test tests/apps/minecraft.test.ts
```

## Contributing

Open issues or PRs at [ArkNodeOS/module-minecraft](https://github.com/ArkNodeOS/module-minecraft).  
For platform issues, visit [ArkNodeOS/ark-node-core](https://github.com/ArkNodeOS/ark-node-core).

## License

MIT © ArkNodeOS
