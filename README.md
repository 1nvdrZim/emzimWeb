# emzimWeb

The source for [emzim.com](https://emzim.com), Eric Zimmerman's personal website.
It's a static site built with [Astro](https://astro.build) and designed to meet WCAG 2.2 AA.

## Run it locally

You need [Node.js](https://nodejs.org) 22.23.4 or newer, and Git.

1. Clone the repo and open the folder in VS Code. Accept the recommended extensions.
2. In the VS Code terminal, install the dependencies: `npm install`
3. Start the site: `npm run dev`
4. Open <http://localhost:4321>. The page updates as you save.

## Checks

CI runs these on every pull request. Run `npm run build` before any check that reads the built site.

| Command                    | What it checks                                           | Needs a build |
| -------------------------- | -------------------------------------------------------- | ------------- |
| `npm run check:format`     | Formatting (`npm run format` fixes it)                   | No            |
| `npm run check:types`      | Types in Astro and TypeScript files                      | No            |
| `npm run check:html`       | Valid HTML                                               | Yes           |
| `npm run check:links`      | Broken internal links                                    | Yes           |
| `npm run check:a11y`       | axe accessibility rules, skip link, and layout at 320 px | Yes           |
| `npm run check:lighthouse` | Lighthouse mobile scores of 90 or more in every category | Yes           |

The accessibility check needs a browser the first time: `npx playwright install chromium`.
Lighthouse needs Chrome installed.

## Deploy

Deployment isn't connected yet. Merging to `main` doesn't change the live site.

## Working on it

- Name branches after the Jira issue, for example `feature/EMZ-12-contact-page`.
- Start commit messages with the issue key, for example `EMZ-12: add contact page`.
- Decisions are recorded in [docs/decisions.md](docs/decisions.md).

## License

Code is [MIT](LICENSE). Written content and photos are [all rights reserved](CONTENT-LICENSE.md).
