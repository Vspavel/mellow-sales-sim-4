# Sales Sim v4 — Deployment Guide

## Repository & Isolation

- **v4 Repository**: https://github.com/Vspavel/mellow-sales-sim-4 (separate from v3)
- **v4 Vercel Project**: mellow-sales-sim-v4 (separate from v3 project)
- **v3 Repository**: https://github.com/Vspavel/mellow-sales-sim-3 (immutable baseline)
- **v3 Vercel Project**: mellow-sales-sim-3 (original production)

## Hard Isolation

v4 is **NOT** a subdirectory of v3. It is a completely separate repository and Vercel project to ensure:
- Independent deployment pipelines
- Separate environment variables and secrets
- Clear comparison testing with v3 baseline
- No accidental v3/v4 mixing

## Local Development

```bash
cd /path/to/mellow-sales-sim-4
npm install
npm start  # Runs on port 3211
```

## Deployment to Vercel

### Option 1: CLI (Interactive)

```bash
vercel link  # Link to Vercel project (one-time setup)
vercel deploy --prod  # Deploy to production
```

### Option 2: GitHub Integration

1. Go to https://vercel.com/new
2. Import repository: `Vspavel/mellow-sales-sim-4`
3. Configure environment variables (copy from `.env.example`)
4. Deploy

### Option 3: One-Command Deploy

```bash
vercel --prod
```

## Environment Variables

Set these in Vercel project settings or `.env`:
- `PORT=3211` (v4 specific port)
- `STORAGE_DRIVER=file` (default)
- Other vars as needed (see `.env.example`)

## Verification

After deployment:
1. Check Vercel project dashboard: https://vercel.com/dashboard
2. Test v4 URL: `https://mellow-sales-sim-v4.vercel.app/` (or your custom domain)
3. Compare with v3: Run `npm run compare:10x10` locally with both servers running

## QA Comparison Testing

**v3 baseline** (immutable):
- Repository: https://github.com/Vspavel/mellow-sales-sim-3
- Deploy: `npm start` from root (port 3210)
- Vercel URL: https://mellow-sales-sim-3.vercel.app/

**v4 build** (new version):
- Repository: https://github.com/Vspavel/mellow-sales-sim-4
- Deploy: `npm start` (port 3211)
- Vercel URL: https://mellow-sales-sim-v4.vercel.app/

To compare locally:
```bash
# Terminal 1: v3
cd /path/to/mellow-sales-sim-3
npm start

# Terminal 2: v4
cd /path/to/mellow-sales-sim-4
npm start

# Terminal 3: Run comparison
cd /path/to/mellow-sales-sim-3
npm run compare:10x10
```

Results show side-by-side metrics for v3 vs v4.
