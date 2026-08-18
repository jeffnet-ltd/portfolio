# Jeff Karkari-Apau — Portfolio

Personal developer portfolio for Jeff Karkari-Apau, AI Solutions & Automation Engineer.

## Tech stack

Plain HTML/JS. Tailwind CSS compiled ahead of time with the Tailwind CLI (no CDN runtime script), so the page keeps its styling even with JavaScript disabled.

## Local development

```
npm install
npm run build:css
```

Then open [index.html](index.html) directly in a browser. Re-run `npm run build:css` after editing [src/input.css](src/input.css), [tailwind.config.js](tailwind.config.js), or any Tailwind classes in `index.html`.

## Deployment

Pushes to `main` trigger [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml), which installs dependencies, compiles the Tailwind stylesheet, validates the site artifacts, stages `index.html` + `assets/` into `dist/`, and publishes that to GitHub Pages via `actions/upload-pages-artifact` and `actions/deploy-pages`. Live at [https://jeffnet-ltd.github.io/portfolio/](https://jeffnet-ltd.github.io/portfolio/).

## Links

- [GitHub](https://github.com/jeffnet-ltd)
- [LinkedIn](https://www.linkedin.com/in/jeffrey-karkari-apau)
- [Hugging Face](https://huggingface.co/spaces/JeffNet/)
