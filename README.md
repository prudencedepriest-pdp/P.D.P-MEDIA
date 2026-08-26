# The Media Market — Website

A one-page site for a photo/video, print merch, and graphic design business.

## What's inside
- `index.html` — the home page (HTML, CSS, and JS in one file, no build step)
- `pricing.html` — a separate pricing page, linked from the "Price" button in the hero and from the top nav
- `images/` — photo samples used across the site

## Put it on GitHub Pages
1. Create a new repository on GitHub (e.g. `media-market-site`).
2. Upload `index.html` to the repository (or `git push` it).
3. Go to **Settings → Pages** in the repo.
4. Under **Build and deployment**, set Source to **Deploy from a branch**, branch `main`, folder `/ (root)`.
5. Save. GitHub gives you a live link within a minute or two, usually
   `https://<your-username>.github.io/<repo-name>/`.

## Before you launch
- Swap the phone number, email, address, and WhatsApp number in the **Contact** section for your real details.
- Update the WhatsApp link too: in `index.html`, find `https://wa.me/2340000000000` and replace the digits with your real number in international format (country code, no `+`, no leading `0` — e.g. a Nigerian number `080X XXX XXXX` becomes `234XXXXXXXXXX`).
- Replace the gallery photos and hero collage images in `images/` with your own work whenever you have new samples.
- The contact form doesn't send messages yet — it just shows a confirmation popup. To make it work without a backend, sign up for a free plan on a form service like Formspree or Getform, and point the `<form>` tag's `action` at the endpoint they give you.
- Update the page `<title>` and meta description if you rename the business.
- **The prices in `pricing.html` are placeholder examples.** Open the file and update each `₦` amount in the `.price-amount` spans to your real rates before sharing the link with customers.

## Editing later
Everything is in `index.html` — colors and fonts are set as CSS variables near the top of the `<style>` block, so you can retheme the whole site by changing a handful of values.
