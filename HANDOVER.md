# Development handover

Last updated: 2026-12-02, Mac mini.

## Current project status

Sārth is a photography-first single-photo gallery with administration tools. See `README.md` for the documented product and infrastructure. GitHub `main` was at `b456e39` when this setup branch was started. Automatic Git deployments are disabled in `vercel.json`.

## Active feature branches

- `setup/two-machine-workflow`: establishing the two-Mac workflow; awaiting review, not approved for merge or deployment.
- Other remote feature branches exist. Their names alone do not establish whether they remain active; inspect current pull requests and coordinate before resuming them.

## Last completed work

- Verified the Mac mini's Node 24, dependencies, Vercel link and development credentials. The local production build and read-only smoke checks passed on 2026-12-02.
- Documented the workflow and handled generated local files on this setup branch.

## Pending tasks

- Review this branch; merge and production deployment each require separate explicit approval for the specific changes or release.
- Set up and verify the second Mac independently.
- Recover the referenced project compendium. The repository currently contains `README.md` and `AGENTS.md` as its existing Markdown documentation; do not invent missing product decisions.
- Complete the launch checks in `README.md`, including authenticated upload, logo upload and deletion checks in a suitable preview, disabling public signups and explicit release and domain approval.

## Known issues

- Preview shares the production-intended Supabase project; test writes are not isolated. A separate staging project remains a possible improvement.
- Next.js 16 warns that React 18 support is deprecated and will be removed in Next.js 17.
- The README states the photograph schema migration has not been applied to production; verify current state before planning a separately approved migration.

## Latest verified deployment information

On 2026-12-02, Vercel reported production deployment `sarth-1g5duur9q-teamleafvillage.vercel.app` as Ready, created 2026-11-27 at 16:02 IST. The deployment inspection did not identify its source commit; the deployed commit and live application behavior were not independently verified. No deployment was made during this setup.
