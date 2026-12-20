# mariachietera.com

Website for Maria Chietera (Training, Coaching, Mindfulness) built with [Hugo](https://gohugo.io/) and deployed to GitHub Pages.

## Local Development

Requires [Hugo](https://gohugo.io/installation/) (extended):

```bash
# Preview published site
hugo server

# Preview including draft pages
hugo server -D

# Production build (outputs to public/)
hugo --gc --minify
```

## Deployment

Pushing to `main` builds and deploys automatically via [GitHub Actions](.github/workflows/github-pages.yml) to [mariachietera.com](https://mariachietera.com).

## Copyright & License

Copyright &copy; Maria Chietera. All rights reserved.

All original writing, photography, custom Hugo theme, layout, UI/UX design, code, and brand assets in this repository are the property of Maria Chietera and may not be reproduced or redistributed without permission. Partners and media may use the official brand kit assets listed at [mariachietera.com/brand](https://mariachietera.com/brand/) solely to feature or credit Maria Chietera.

All third-party company logos and certification marks remain the trademarks of their respective owners and are used solely to identify collaborations and active credentials. Typefaces (`Cormorant Garamond`, `Inter`) are served via Google Fonts under the SIL Open Font License (OFL).
