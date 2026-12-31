# WithMarfa website

The source of the public site at `withmarfa.com`: Astro, built to static files and served as a Cloudflare Worker. The Worker's code (`worker/index.ts`) runs only for `/api/*`, which today is the sign-up form.

## Conventions

- pnpm with the committed lockfile, on Node 26 or later (`.node-version`).
- American English in code, comments and commits. Words on the page follow the Writing section of Apple's Human Interface Guidelines; the README follows the Google developer documentation style guide.
- Conventional Commits with a scope, such as `feat(home):` or `fix(analytics):`. Work reaches `main` only through a pull request, one logical change each, squash merged.
- Make worktrees in `.claude/worktrees/` (`git worktree add .claude/worktrees/<name> -b <branch> origin/main`). Once merged, remove the worktree and its local branch, and run `git pull --ff-only` on `main`.
- **This repository is public.** Commit no key, token, account ID, internal hostname or personal path.
- A comment says only what the code cannot: the reason, the constraint or the trade-off.
- `CLAUDE.md` is a symlink to this file. Edit this file.

## Pages

- A new page is listed in `sitemap.xml` unless its name is in the `UNLISTED` set in `src/pages/sitemap.xml.ts`.
- The color tokens in `src/styles/global.css` match the docs site's canvas and text colors. Light and dark follow the system; there is no toggle.
- **The Content Security Policy in `public/_headers` allows no inline script or style and no new third-party origin.** `vite.build.assetsInlineLimit: 0` and `build.inlineStylesheets: 'never'` in `astro.config.mjs` keep Astro from inlining them, so leave both.
- `public/og.png`, the link preview image, is rendered from `scripts/og-image.html`.

## Commands

```bash
pnpm install
pnpm dev        # http://localhost:4321, without the Worker
pnpm check      # type checks for the site and the Worker
pnpm types      # regenerate the Worker's binding types
pnpm build      # static files in dist/
pnpm preview    # build, then serve dist/ and the Worker with Wrangler as Cloudflare will
```

- Before a push, run `pnpm check` and `pnpm build`, as CI does. There are no tests.
- To try the sign-up form in `pnpm preview`, create its local database once with `pnpm exec wrangler d1 migrations apply withmarfa-website --local`.
- After a change to the bindings in `wrangler.jsonc`, run `pnpm types`, or `pnpm check` fails.

## Deploying

- **Merging to `main` deploys.** The deploy job deploys the files that `Build and check` built, then fails unless withmarfa.com serves them.
- **`Build and check` is the required check.** Renaming the job drops the gate.
- **The live check looks for the words "Introducing Marfa" on the home page.** If you change that heading, change `ci.yml` in the same pull request, or the deploy job fails after deploying.
- **A run that Dependabot starts on a pull request is held:** the build is skipped, so the required check blocks the merge. To run it, use `gh pr ready --undo <n> && gh pr ready <n>`, or push to the branch. A rerun stays held, and closing the pull request drops the update. A new job that a pull request can start needs the same condition.
- **CodeQL runs on ready pull requests and is not a required check:** wait for it to finish green before merging a code change.
- The workflow uses the `CLOUDFLARE_API_TOKEN` secret, a token that can only deploy Workers in the WithMarfa account and manage Worker routes on withmarfa.com, and the `CLOUDFLARE_ACCOUNT_ID` and `POSTHOG_PROJECT_KEY_SITES` variables. Never commit any of them.
- Redirects from `www.withmarfa.com`, `marfa.so` and `www.marfa.so` are zone redirect rules in Cloudflare, not in this repository, because `_redirects` cannot change the host.
- When the workflow can't deploy, run `pnpm run build && pnpm exec wrangler deploy` from a shell authenticated to the WithMarfa account.

## Sign-ups

- **The form never reveals who is on the list.** A repeat address changes nothing and gets the same reply as a new one, and a bot that fills the hidden `website` field is told it worked.
- The form works without JavaScript: the Worker then redirects to `/subscribed` or `/subscribe-failed`.
- **Nothing logs an address.** Invocation logs and traces stay off in `wrangler.jsonc`, because they would keep each visitor's location and browser beside the time of their sign-up.
- The list is the `signups` table of the D1 database `withmarfa-website`, in the EU jurisdiction. To read it, from a shell authenticated to the WithMarfa account:

  ```bash
  pnpm exec wrangler d1 execute withmarfa-website --remote --command "SELECT email, created_at FROM signups ORDER BY created_at"
  ```

  To remove someone, run `DELETE FROM signups WHERE email = '…'` the same way. Addresses are stored in lowercase.
- **The deploy does not apply migrations.** A schema change is a new file in `migrations/`, applied with `pnpm exec wrangler d1 migrations apply withmarfa-website --remote` before the code that needs it is merged.
- **`src/pages/privacy.astro` says what is kept and why.** Change it in the same pull request as anything that changes what the site collects.

## Analytics

- **Only page views, page leaves and unhandled errors are sent,** to the PostHog project the docs and status sites use, with `site: 'website'` on every event.
- **No cookies, no local or session storage and no person profiles,** so the site needs no consent banner. Cookieless mode must stay on in the PostHog project, or events are dropped.
- The SDK loads by dynamic import after the page has loaded, in its own chunk. A build without `PUBLIC_POSTHOG_KEY` sends nothing, which is what a fork or a local build gets.

## Code Review Rules

Report only a problem you can show: name the page, input or step, and what goes wrong.

- **Untrue about Marfa.** Flag a claim about what Marfa does, where it runs or what it costs that withmarfa/marfa or docs.marfa.so contradicts. Never say Marfa Cloud is free.
- **Deploy weakened.** Flag a `paths` filter on `ci.yml`, a renamed `Build and check` job, or a deploy that no longer checks the live site.
- **Analytics grown.** Flag an option in `src/lib/analytics.ts` that turns on autocapture, replay, surveys, flags, cookies or storage, or a static import of `posthog-js`.
- **Policy broken.** Flag an inline script or style, or a new third-party origin, that `public/_headers` does not allow. `vite.build.assetsInlineLimit: 0` in `astro.config.mjs` keeps Astro from inlining small scripts.
- **Sign-ups exposed.** Flag code that logs an email address, returns one, tells a visitor whether an address is already on the list, or adds a route that reads the list.
- **Privacy page untrue.** Flag a change to what the site collects or where it keeps it that leaves `privacy.astro` unchanged.
- **Private detail committed.** Flag a token, key, account ID, internal hostname or personal path in a tracked file.
- **Stale instructions.** Flag a change that leaves this file, the README or a comment untrue, and fix it in the same pull request.
