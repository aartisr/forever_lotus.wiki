# Engineering & operations

## Platform

The production application uses Next.js App Router, TypeScript, Tailwind CSS, and Framer Motion. It provides public routes for the Manifesto, philosophy, research, insights, ecosystem, evaluator, Awaricon, and citation resources.

## Discoverability

The application includes canonical metadata, language alternates, sitemap, robots directives, structured data, RSS, social previews, llms.txt, llms-full.txt, and IndexNow support. Technical foundations do not themselves create authority: reputable editorial citations and useful content remain necessary.

## Quality gates

Run typecheck, lint, test, production build, bundle-budget, and GitHub Pages verification before release. The Pages verifier checks static pages for a single H1, metadata, a main landmark, canonical URLs, valid local assets, sitemap coverage, and robots configuration.

## Operations references

- [Discoverability operations](https://github.com/aartisr/forever_lotus/blob/main/docs/DISCOVERABILITY_OPERATIONS.md)
- [Reliability SLO baseline](https://github.com/aartisr/forever_lotus/blob/main/docs/WORLD_CLASS_RELIABILITY_SLO.md)
- [Incident response](https://github.com/aartisr/forever_lotus/blob/main/docs/runbooks/INCIDENT_RESPONSE.md)
- [Rollback](https://github.com/aartisr/forever_lotus/blob/main/docs/runbooks/ROLLBACK.md)
- [Security baseline](https://github.com/aartisr/forever_lotus/blob/main/docs/WORLD_CLASS_SECURITY_BASELINE.md)
