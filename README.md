# Longwood

The website for Longwood, a wedding and conference venue in the Wairarapa.

Live site: https://longwood.nz/

## How the site works

The site is one static HTML page. A Node build script creates the page from content and templates.

- `content/site.yaml` holds all the text and settings for the page.
- `templates/page.hbs` is the Handlebars page template.
- `templates/partials/` holds the smaller template pieces.
- `assets/` holds the stylesheet, icons, logos, videos and built gallery images.
- `assets-src/` holds the original full-size gallery photos.
- `scripts/` holds the build and rollback scripts.
- `dist/` is the build output. Git ignores this folder.

## Setup

You need Node 24. The exact version is in `.tool-versions`.

```sh
npm ci
```

## Local development

Build the site once:

```sh
npm run build
```

Then open `dist/index.html` in a browser.

Rebuild the page each time content, templates or scripts change:

```sh
npm run watch
```

`npm run watch` does not rebuild the gallery images. Run `npm run build` after a change to `assets-src/`.

## Changing content

- Edit text in `content/site.yaml`.
- Edit layout in `templates/page.hbs` or `templates/partials/`.
- Edit styles in `assets/styles.css`.

## Adding gallery photos

- Add the original `.jpg`, `.jpeg` or `.png` file to `assets-src/`.
- Run `npm run build`.
- The build writes a `-thumb.jpg` and a `-full.jpg` version to `assets/gallery/`.
- Commit the original file and both built files.

## Deploying

A push to `main` deploys the site. Nothing else is needed.

```sh
git push origin main
```

A merged pull request into `main` deploys the site in the same way.

### What happens on a deploy

- The GitHub Actions workflow `.github/workflows/deploy.yml` starts.
- The workflow runs `npm ci` and `npm run build`.
- The workflow pushes the contents of `dist/` to the `gh-pages` branch.
- GitHub Pages serves the `gh-pages` branch at https://longwood.nz/.

A deploy takes about one minute.

### Checking a deploy

```sh
gh run list --limit 5
```

Two runs appear for each deploy. `Deploy to GitHub Pages` builds the site. `pages build and deployment` publishes the site.

### Deploying by hand

Use this only when GitHub Actions is not available.

```sh
npm run deploy
```

This command builds the site on your machine and pushes `dist/` to the `gh-pages` branch.

### Do not edit the gh-pages branch

The `gh-pages` branch holds built output only. Each deploy overwrites that branch. Make every change on `main`.

## The custom domain

The build writes the `CNAME` file into `dist/`. The domain comes from `business.url` in `content/site.yaml`.

## The sitemap date

The build writes `sitemap.xml` from `templates/sitemap.xml.hbs`. The `<lastmod>` date is the date of the last git commit that changed `content/`, `templates/` or `assets/`. The date is in UTC.

The deploy workflow fetches the full git history so that the build can find that commit.

## Rolling back

### Undo a bad change

Revert the bad commit on `main` and push. The push deploys the reverted site.

```sh
git revert <commit>
git push origin main
```

### Emergency rollback

```sh
npm run rollback
```

This command force-pushes the `gh-pages` branch back to commit `af79b53`. That commit is the last hand-deployed version of the site, from before the automated deploys began. The command throws away every deploy after that commit.

The bad change stays on `main` after this command. The next push to `main` deploys the bad change again. Revert the bad commit on `main` as well.
