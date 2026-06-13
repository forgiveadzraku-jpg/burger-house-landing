# Ember & Oak — Premium Burger House Landing Page

A sleek, single-page website for a premium burger restaurant. Dark theme with warm
orange accents, built as one self-contained `index.html` file — no build tools, no
dependencies to install.

![Ember & Oak](https://images.unsplash.com/photo-1568901346375-23c9450c58cd?auto=format&fit=crop&w=1200&q=80)

## What's inside

| Section | What it shows |
|---|---|
| **Hero** | Full-width food photo, headline, and call-to-action |
| **About** | The restaurant's story and what makes it special |
| **Menu Highlights** | Six signature burgers with photos and prices |
| **Reviews** | Customer testimonials with star ratings |
| **Location** | Address, hours, phone, and an embedded Google Map |
| **Reservation** | A "Book a Table" button that opens a working booking form |

## How to view it

Just **double-click `index.html`** — it opens in any web browser. That's it.

## How to put it online (free)

This is a plain static site, so any of these will host it for free:

- **GitHub Pages** — In this repo, go to **Settings → Pages**, set the source to
  the `main` branch, and your site goes live at
  `https://<your-username>.github.io/burger-house-landing/`.
- **Netlify** or **Vercel** — drag the folder onto their dashboard.

## Customizing it (no coding required)

Everything lives in `index.html`. To change text, open it in any text editor and
edit the words between the tags. Common edits:

- **Restaurant name** — search for `Ember&Oak` and replace it.
- **Menu items & prices** — search for `dish-body` to find each burger.
- **Address, hours, phone** — search for `loc-list`.
- **Map** — search for `google.com/maps` and replace the address in the link.
- **Photos** — search for `unsplash.com` to swap in your own image links.

> The reservation form is a front-end demo — it shows a confirmation message but
> doesn't yet email or store bookings. Connecting it to a real booking service
> (e.g. a form backend or reservation platform) is a quick next step when you're ready.

---

Built with plain HTML, CSS, and JavaScript. Photos via [Unsplash](https://unsplash.com).
