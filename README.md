# Jeff Karkari-Apau — Portfolio

Personal developer portfolio for Jeff Karkari-Apau, AI Solutions & Automation Engineer.

## Tech stack

Plain HTML/CSS/JS. Tailwind CSS via CDN. No build step, no npm dependencies.

## Local development

Open [index.html](index.html) directly in a browser.

## Deployment

Pushes to `main` trigger [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml), which assumes an OIDC-federated IAM role (no long-lived AWS keys), mirrors `index.html`/`assets/` into the `jeffkarkariapau.co.uk` S3 bucket via `aws s3 sync --delete`, and invalidates the CloudFront distribution in front of it.

## Links

- [GitHub](https://github.com/jeffnet-ltd)
- [LinkedIn](https://www.linkedin.com/in/jeffrey-karkari-apau)
- [Hugging Face](https://huggingface.co/spaces/JeffNet/)
