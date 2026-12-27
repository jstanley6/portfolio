# Jason Stanley — Developer Portfolio

A personal software development portfolio and showcase of web projects. The site presents selected product work, development services, technical skills, and demonstration websites for local businesses.

## Technology

- HTML, CSS, and JavaScript
- Node.js with Express
- Static demonstration pages served from `samples/`

## Run locally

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

The Express entry point passes `node --check server.js`. Dependency installation, live route smoke tests, responsive layout, accessibility, and deployment verification remain separate checks. There is currently no automated test script in the package manifest.

Before publishing updates, review public contact details, check external links and example pages, test on desktop and mobile, and avoid including credentials or proprietary project source.

## Author

Jason Stanley · Independent Software & Product Developer

[GitHub profile](https://github.com/jstanley6) · [LinkedIn](https://www.linkedin.com/in/jasonstanl3y/)
