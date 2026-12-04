# elean docs

Source for [docs.elean.app](https://docs.elean.app), built with [Mintlify](https://mintlify.com). Pages are MDX with YAML frontmatter; navigation lives in `docs.json`.

## Preview locally

```bash
npm i -g mint
mint dev
```

Open `http://localhost:3000`. Run `mint broken-links` before opening a pull request.

## Publishing

Merging to `main` deploys to production.
