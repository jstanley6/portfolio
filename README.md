# Jason Stanley — Developer Portfolio

A deployed software development portfolio showcasing web projects, technical skills, and demonstration websites for local businesses.

## Live portfolio and project previews

**[View the live developer portfolio](https://dev.stanleyresearchgroup.com/)** (Railway-hosted)

- [Plumbing and heating sample](https://dev.stanleyresearchgroup.com/samples/plumbing.html)
- [Restaurant sample](https://dev.stanleyresearchgroup.com/samples/restaurant.html)
- [Salon sample](https://dev.stanleyresearchgroup.com/samples/salon.html)

These are demonstration sites, not claims of commissioned client work. The production homepage and all three preview routes returned HTTP 200 in a direct check on December 27, 2026.

## Technology

- HTML, CSS, and JavaScript
- Node.js with Express
- Static demonstration pages served from `samples/`

## Run locally (optional developer setup)

Install Node.js and npm, then run:

```bash
git clone https://github.com/jstanley6/portfolio.git
cd portfolio
npm ci
npm start
```

The server listens on port 3000 by default. Open [http://localhost:3000](http://localhost:3000). Set the `PORT` environment variable if you need another port.

## Repository structure

| Path | Purpose |
| --- | --- |
| `index.html` | Main portfolio page |
| `server.js` | Express application and static sample routing |
| `samples/plumbing.html` | Plumbing business demonstration |
| `samples/restaurant.html` | Restaurant demonstration |
| `samples/salon.html` | Salon demonstration |
| `samples/sample.css` | Shared demonstration styles |
| `package.json`, `package-lock.json` | Application dependencies and start command |

The sample sites are demonstrations, not claims of commissioned client work.

## Validation and maintenance

The Express entry point passes `node --check server.js`. Local HTTP smoke tests passed for the homepage and three demonstration pages. The Railway deployment was verified successful and the live routes returned HTTP 200 on December 27, 2026. The production dependency audit reported zero vulnerabilities after compatible lockfile updates. Responsive layout and accessibility require separate browser testing. There is currently no automated test script in the package manifest.

Before publishing updates, review public contact details, check external links and example pages, test on desktop and mobile, and avoid including credentials or proprietary project source.

## Author

Jason Stanley · Independent Software & Product Developer

[GitHub profile](https://github.com/jstanley6) · [LinkedIn](https://www.linkedin.com/in/jasonstanl3y/)
