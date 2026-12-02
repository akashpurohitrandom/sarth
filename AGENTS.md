# Sārth working agreement

- GitHub is the source of truth. Work on branches and provide a reviewable preview.
- Production deployment, production database migrations, and domain/DNS cutover require the user's explicit approval for the concrete release.
- Keep automatic Git deployments disabled in vercel.json. Never treat a push or merge as production-release approval.
- Never commit .env files or credentials. Keep service-role credentials server-side.
- Preserve the photography-first vision in README.md and the project compendium: The World and Stories, no cover images or camera metadata.
- Verify changes with a production build and relevant flow checks before proposing a release.

## Two-Mac development protocol

- GitHub repository `akashpurohitrandom/sarth` is the single source of truth. The two Macs use independent clones, dependencies, environment variables and Vercel authentication.
- Never develop directly on `main`, force-push shared branches, overwrite another machine's work, or assume the local checkout is current. Keep automatic production deployments disabled. Never commit secrets. Destructive database operations require explicit approval.
- **Start Development:** inspect the working tree, fetch GitHub, identify active feature branches, synchronize the relevant branch, and create or resume a feature branch. Flag conflicts and uncommitted work before proceeding.
- **Save Progress:** review changes, run relevant validation, update `HANDOVER.md`, commit current work even if unfinished, and push the feature branch. Do not deploy to production.
- **Resume Development:** fetch GitHub, read `HANDOVER.md`, identify the active branch, synchronize the checkout, summarize completed and pending work and known issues, then continue from the checkpoint.
- **Preview:** validate the feature branch, explicitly deploy a Vercel preview and provide its URL. Do not merge or deploy to production.
- **Merge:** require explicit approval to merge the specific reviewed changes. Verify branch synchronization and build status before merging into `main`. A merge approval does not authorize deployment.
- **Publish:** require a separate explicit approval to deploy the specific reviewed release to production. Verify the exact merged commit and build status, explicitly deploy it, verify the deployment, and record the deployed commit. Production database migrations and DNS changes require separate explicit approval.
- Follow `DEVELOPMENT.md` for operational details and keep `HANDOVER.md` current.

<!-- BEGIN:nextjs-agent-rules -->

## This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` (resolved from this file's directory; in monorepos the `next` package may not be visible from the repo root) before writing any code. Heed deprecation notices.

This block is written and re-added by `next dev` — verify at `node_modules/next/dist/server/lib/generate-agent-files.js`. Removing it from a diff only re-creates the uncommitted change; committing it with your work keeps the tree clean.

<!-- END:nextjs-agent-rules -->
