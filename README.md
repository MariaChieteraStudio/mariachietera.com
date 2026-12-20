# mariachietera.com

Website for Maria Chietera (Training, Coaching, Mindfulness) built with [Hugo](https://gohugo.io/) and [PaperMod](https://github.com/adityatelange/hugo-PaperMod), deployed to GitHub Pages.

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

Pushing to `master` builds and deploys automatically via [GitHub Actions](.github/workflows/github-pages.yml) to [mariachietera.com](https://mariachietera.com).
