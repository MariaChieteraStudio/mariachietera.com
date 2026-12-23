<p align="center">
  <a href="https://mariachietera.com">
    <img alt="Maria Chietera" src="static/brand/logo-tile-512.png" width="72" height="72">
  </a>
</p>

# mariachietera.com

Website for Maria Chietera (Training, Coaching, Mindfulness) built with [Hugo](https://gohugo.io/) and deployed to GitHub Pages.

## Where to Edit Content

| What you want to update | File or folder |
| --- | --- |
| Blog articles | [`content/blog/`](content/blog/) |
| Testimonials (Home & `/testimonials`) | [`data/testimonials.yaml`](data/testimonials.yaml) |
| Events (Upcoming & Past) | [`data/events.yaml`](data/events.yaml) and [`layouts/events.html`](layouts/events.html) |
| Home page (Hero, partner logos, pillars) | [`layouts/home.html`](layouts/home.html) |
| Services page | [`layouts/services.html`](layouts/services.html) |
| About page (bio, experience, credentials, badges) | [`layouts/about.html`](layouts/about.html) |
| Contact page & email form | [`content/contact.md`](content/contact.md), [`layouts/contact.html`](layouts/contact.html), and [`layouts/_shortcodes/contact-form.html`](layouts/_shortcodes/contact-form.html) |
| Brand Guidelines page | [`layouts/brand.html`](layouts/brand.html) |
| Newsletter & booking links (`/newsletter`, `/call`) | [`config/_default/params.yml`](config/_default/params.yml) (`newsletterUrl`, `bookingUrl`, `bookingEmbedUrl`) |
| Site navigation & title | [`config/_default/hugo.toml`](config/_default/hugo.toml) |
| Photos, logos & badges | [`static/images/`](static/images/) |
| Downloadable brand kit assets | [`static/brand/`](static/brand/) |
| Self-hosted fonts | [`static/fonts/`](static/fonts/) |
| Social media kit (repo-only, not published to site) | [`socials/`](socials/) |
| Styles & colours | [`assets/css/style.css`](assets/css/style.css) |

## Social Media Kit

Platform-sized covers, headers, and avatars for all socials live in [`socials/`](socials/README.md) (kept in the repository, not published to the live website).

### Adding a New Blog Post

Create a new `.md` file in [`content/blog/`](content/blog/) (for example `content/blog/my-new-post.md`) with this header:

```markdown
---
title: "Your article title"
date: 2026-12-20T09:00:00Z
draft: false
---

Write your article here...
```

Set `draft: true` to keep an article hidden until ready to publish.

### Adding a Testimonial

Add a new entry to [`data/testimonials.yaml`](data/testimonials.yaml). Set `featured: true` to show it in the 3-card row on the Home page (all entries appear on `/testimonials/`).

### Adding an Event

Add a new entry under `upcoming:` or `past:` in [`data/events.yaml`](data/events.yaml):

```yaml
upcoming:
  - title: "Mindfulness Workshop in London"
    date: "May 2026"
    format: "London" # or "Online"
    venue: "Yonder" # optional
    venue_url: "https://www.thisisyonder.com/" # optional
    category: "Workshop"
    url: "https://..." # optional booking link (shown on upcoming events)
    description: "Short summary of the event."
```

When an event finishes, move it from `upcoming:` to `past:` (newest first). Leaving `upcoming: []` automatically shows the newsletter & inquiry card.

### Changing the Newsletter & Booking Links

Short redirect links on the site are configured in [`config/_default/params.yml`](config/_default/params.yml):

```yaml
newsletterUrl: "https://mariachietera.kit.com/"
bookingUrl: "https://calendar.app.google/BFUdmmTiKWS8cJ9v8"
bookingEmbedUrl: "https://calendar.google.com/calendar/appointments/schedules/..."
```

- **Newsletter ([`mariachietera.com/newsletter`](https://mariachietera.com/newsletter))**: Updating `newsletterUrl` updates the `/newsletter` redirect as well as the footer link and newsletter buttons on the Blog and Events pages.
- **Book a free intro call ([`mariachietera.com/call`](https://mariachietera.com/call))**: Updating `bookingUrl` updates the `/call` redirect and the "Open in new tab" link in the Contact page booking modal. Update `bookingEmbedUrl` as well if you change the embedded Google Calendar appointment schedule on `/contact/`.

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

All third-party company logos and certification marks remain the trademarks of their respective owners and are used solely to identify collaborations and active credentials. Self-hosted typefaces (`Cormorant Garamond`, `Inter`) are licensed under the SIL Open Font License (OFL).
