# Security policy

Rebook holds people's phone numbers, identity documents, private files and payment records. If you find a way to reach any of it that you shouldn't, please tell us privately so we can fix it before anyone else finds it.

## Reporting a vulnerability

**Don't open a public issue.** Instead:

1. Go to the repository's **Security** tab and choose **Report a vulnerability**. Only the maintainers can see the report.
2. Tell us what you found, how to reproduce it, and what someone could do with it.

We'll reply within **3 working days**, keep you updated while we fix it, and credit you when it's resolved, if you'd like that. Rebook is built by part-time students in FORGE, so please give us reasonable time to fix it before you talk about it publicly.

## Please don't

- Access, change or delete other people's data, beyond the minimum needed to show the problem.
- Run denial-of-service, spam or social-engineering tests against Rebook, its users or its team.
- Test against real accounts. Use demo mode or your own local setup (see `README.md`).

## What's covered

- The Rebook web app and API in this repository, and the deployments built from it.

Problems in a third-party service we use, such as Google sign-in, Gemini, Vercel or Render, should go to that provider. Tell us too if it affects Rebook.

## For contributors

- Never commit secrets. Keys belong in the Render and Vercel dashboards or in your local `.env`, which is ignored by git. Secret scanning blocks pushes that contain known key formats.
- Never put real people's data in seeds, tests, screenshots or issues.
- Changes to sign-in, identity documents, payments, private files, migrations and deployment settings need a review from the code owners (see `.github/CODEOWNERS`).
