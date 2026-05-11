# Mellow Sales Simulator v4

**Status**: v4 build structure initialized, awaiting CTO Spec Ready Packet for implementation.

## What is v4?

v4 is a separate build of Sales Sim designed to test and validate improved seller hint and buyer reply generation quality. v3 remains the stable production baseline.

## Build Structure

This `v4/` directory contains:
- `server.js` — v4 entry point (will diverge from v3 based on spec)
- `public/` — v4 UI (initially shared with v3, will customize per spec)
- `data/` — v4 configuration and personas (copy of v3, to be modified per spec)
- `package.json` — v4-specific dependencies and scripts

## Running v4

**Start v4 server (port 3211):**
```bash
cd v4
npm install
npm start
```

**Development mode with inspector:**
```bash
npm run start:dev
```

## v3 vs v4 Separation

- **v3 path**: Run v3 server normally from root (`npm start` → port 3210)
- **v4 path**: Run v4 server from `v4/` directory (port 3211)
- **Comparison**: Run both simultaneously via `npm run compare:10x10` (see root-level script)

## Implementation Scope (per spec)

v4 will implement:
- Telemetry enhancements for hint generation
- Repeated-hint bug fix
- Model configuration split (buyer/seller/judge models)
- Compact context packet optimization
- Semantic judge integration path
- Buyer agenda support
- Fallback policy refinements

## Spec Status

**Awaiting**: CTO Spec Ready Packet with architecture details, telemetry schema, model configuration, and success criteria.

**Checkpoint**: Once spec is posted, a detailed implementation plan with milestones and file changes will be created for approval.

## Preserving v3

All changes to v4 are isolated to this directory. v3 in the root remains unchanged and fully functional as the production baseline for comparison testing.
