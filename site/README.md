# yiranzai — personal site

Live at <https://yiranzai.github.io/yiranzai/>.

This site lives in the `site/` folder of the `yiranzai/yiranzai` repository. The repository root still holds the GitHub profile README and LICENSE, so the profile page is unchanged.

## Stack

- Astro 5, static output
- Newsreader and Inter from Fontsource
- No client-side JavaScript
- GitHub Actions to GitHub Pages

## Content

- Hero and intro
- Selected work: TAMXXI, ImmediateEarth, php-dht, Typora themes
- Writing links to the existing blog at <https://blog.yiranzai.cn>
- About and facts

The site links to the Tamxxi portfolio at <https://yiranzai.github.io/tamxxi/>.

## Run

```bash
cd site
npm install
npm run dev
```

## Build

```bash
cd site
npm run build
```

For the project-site path:

```bash
cd site
BASE_PATH=/yiranzai/ SITE_URL=https://yiranzai.github.io npm run build
```

## Deploy

The workflow at the repository root builds `site/` and deploys `site/dist` to GitHub Pages.

- Repository: `yiranzai/yiranzai`
- URL: `https://yiranzai.github.io/yiranzai/`
- Pages source: GitHub Actions
- Trigger: push to `master`, or manual dispatch
