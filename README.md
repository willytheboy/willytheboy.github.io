# willytheboy.github.io

Personal landing page indexing every public and private repo I work on, grouped
by theme so I can find things fast and so collaborators have a single URL to
share.

**Live site:** <https://willytheboy.github.io>

## What's here

A single self-contained `index.html` (no build step, no dependencies, no
framework). The repo list is embedded as JSON inline; rendering and live search
happen with vanilla JavaScript on page load.

- **Search bar** — filters cards by name, description, and language as you type.
- **Public / Private / All** pill filter on the right.
- **Theme toggle** in the top-right corner (dark by default, persisted in
  `localStorage`).
- **Category sections** — manually curated in `CATEGORIES` near the top of the
  embedded `<script>` block. Edit there to recategorize, add new groupings, or
  reorder.

Private-repo links work for me (logged in to GitHub as `willytheboy`) and 404
for non-collaborators. That's intentional — the index is for personal navigation
as much as for public showcase.

## Updating

When you push a new public or private repo to your account, the landing page
won't auto-update. Two ways to refresh it:

1. **Manual edit:** open `index.html` and add the repo metadata to the inline
   JSON block (`<script id="repos-data">`), then add the repo's name to the
   appropriate `CATEGORIES` entry.
2. **Regenerate from the GitHub API:**
   ```powershell
   gh repo list willytheboy --limit 100 --json name,description,visibility,isArchived,isFork,primaryLanguage,pushedAt,url,homepageUrl,stargazerCount > repos.json
   ```
   Then paste the contents of `repos.json` into the `<script id="repos-data">`
   block in `index.html`. The categorization map below stays as-is; any repo
   not in any category falls into "Other / Uncategorized" automatically.

Once committed and pushed to `main`, GitHub Pages will redeploy the site
within a minute or two.

## License

No license file — these are personal landing-page assets. Re-use the template
freely, just swap the data and credit if you ship a derivative.
