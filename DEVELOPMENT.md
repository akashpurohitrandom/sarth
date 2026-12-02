# Development workflow

GitHub (`akashpurohitrandom/sarth`) is the source of truth. Each Mac has its own clone, Node 24 installation, dependencies, ignored environment files and Vercel login and project link. Set up each clone with `npm ci`, securely populate `.env.local` from the Development environment after verifying the Vercel project is `teamleafvillage/sarth`, and run `npm run build`. Never commit credentials or copy a service-role key into client code.

Never develop on `main`, force-push shared branches, overwrite another machine's work, or assume a local checkout is current. Inspect the worktree before switching branches or pulling. If work is uncommitted, branches diverge, or conflicts arise, preserve the work and resolve or coordinate it before proceeding; do not reset or overwrite it. Coordinate concurrent work on the same branch. Keep automatic Git deployments disabled in `vercel.json`.

## Start Development

Inspect `git status` and uncommitted diffs; fetch with `git fetch origin`; inspect remote branches, open pull requests and `HANDOVER.md` to identify active work. Check whether the relevant branch has local or remote commits, and synchronize it without overwriting either machine's work. Create a feature branch from up-to-date `origin/main`, or check out and resume the relevant remote feature branch. Flag uncommitted work or conflicts before continuing. Do not treat every historical remote branch as active.

## Save Progress

Review the diff and check for secrets. Run relevant validation, record results and unresolved failures, and update `HANDOVER.md` with the branch, completed work, pending work and known issues. Commit the current work, including the handover, even when unfinished; push the feature branch to GitHub. If validation fails, record the failure rather than claiming success. Do not deploy to production. Confirm the push succeeded before moving to the other Mac.

## Resume Development

Fetch GitHub, read the latest handover on the relevant remote branch, identify the active feature branch and inspect the local worktree. Synchronize safely, summarize completed work, pending work and known issues, and continue from the checkpoint. If the correct branch is ambiguous, resolve that ambiguity before changing work.

## Preview

Validate the current feature branch, including `npm run build` and relevant flow checks. Confirm the Vercel project and explicitly create a preview deployment; provide its URL and verification results. Do not merge into `main` or deploy to production. Preview currently shares the production-intended Supabase project: avoid destructive checks and do not assume test writes are isolated.

## Merge

Obtain explicit approval to merge the specific reviewed changes. Verify the exact reviewed commit, branch synchronization, build and relevant flow checks. If the changes have changed since review, obtain approval for the updated changes. Merge the approved feature to `main`. This approval does not authorize production deployment; stop after the merge until separate deployment approval is given.

## Publish

Obtain a separate explicit approval to deploy the specific reviewed release to production. Verify that the exact merged commit and its build and relevant flow checks match the approved release. Explicitly deploy that commit to production, verify it, and record the deployed commit and deployment URL in the handover. Production database migrations and DNS changes require separate explicit approval; destructive database operations also require explicit approval.

## Generated files

Next.js regenerates `next-env.d.ts` with different route paths for development and production builds. It is ignored and generated locally; do not commit it. Next.js may also add its agent guidance block to `AGENTS.md`; retain that block so starting the development server does not create recurring changes. Review generated changes before removing them, and never discard unrelated edits.

## Product and release context

`README.md` describes the photography-first product, infrastructure, release checks and known launch blockers. The referenced project compendium is not present in this checkout and must be recovered rather than reconstructed from assumptions. Keep `HANDOVER.md` updated at each checkpoint. Do not run `database/bootstrap.sql` against the initialized database.
