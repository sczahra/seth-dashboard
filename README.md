# SCZAHRA Labs

A lightweight public project portfolio for Seth. No build system, dependencies, server, or API key required.

## Deploy on Cloudflare Pages

1. Open Workers & Pages, create a Pages project, and import this GitHub repository.
2. Use production branch `main`, framework preset None, build command `exit 0`, and output directory `.`.
3. Deploy. New commits to the production branch will trigger new deployments.

## Update the gallery

The page pulls public repositories from the GitHub API when opened or refreshed. If GitHub is unavailable, it shows the public repository names stored in `projects.json`. Repository homepages and configured live URLs are links, not verified uptime checks.

Edit `projects.json` in GitHub to customize individual cards. Under `overrides`, add an entry whose key exactly matches the repository name. Supported fields:

- title, description, category
- live: public app URL
- screenshot: path such as screenshots/project.png (or a public HTTPS image URL)
- completion: number from 0 to 100, or null when not reviewed
- rating: number from 1 to 11, or null when not reviewed
- hidden: true to omit a repo

Add independent public projects in `standalone`, with `public: true`, title, source (for example Cloudflare Pages), and any of the above display fields.

Upload actual screenshots to `screenshots/`. Until then, the page displays initials rather than simulated screenshots. Ratings are deliberately blank until a review occurs.

**Privacy:** everything committed here is public. Never include private repository information, API keys, private screenshots, sensitive URLs, or personal data in the catalog. Hiding a card is not authentication. Private inventory, automatic Cloudflare discovery, and automatic screenshot capture can be added in a separate authenticated service later.
