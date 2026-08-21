# Humps Home Remodeling LLC

Static marketing site for Humps Home Remodeling LLC (Dayton, OH). Plain HTML/CSS/JS, no build step.

## Local preview

```bash
python3 -m http.server 8941
```

Then open http://localhost:8941

## Before going live

- **No business email yet**: the site is phone-only (call/text) for now, no `mailto:` links.
- **Contact form**: The quote request form still posts to Formspree, which needs an email to deliver
  submissions to. Replace `YOUR_FORM_ID` in the form's `action` attribute in `index.html` with a real
  Formspree form ID (sign up free at https://formspree.io) — you'll need some inbox for this, even a free
  Gmail created just to receive quote-request notifications works.
- **Social/reviews**: No Facebook or Google review link is included yet — add one to the contact section
  and footer if you have one.

## Deploy

Static site — deploys to Vercel with zero configuration.
