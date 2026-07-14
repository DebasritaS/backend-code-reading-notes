# Day 2

## Repository

solana-devnet-faucet-backend

## What I learned

- An HTTP request enters app.js.
- Requests to /api first pass through validateGoogleToken.
- After authentication, Express calls createRoutes().
- createRoutes() imports three route modules.

## Questions I still have

- Where are router.post() and router.get() actually defined?
- What exactly is a controller?
- How does the request finally send SOL?

## New VS Code Skills

- Go to Definition
- Find All References