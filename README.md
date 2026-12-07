# Noor Maison by Saba — website

The live store at **noormaisonbysaba.com**. Plain HTML pages, no build step.
What you see in this repo is exactly what the site serves (GitHub Pages, `main` branch, root folder).

## Pages

| File | What it is |
|---|---|
| `index.html` | Home page |
| `explore.html` | Full catalogue, with category filters (`?cat=`) |
| `product.html` | One product page for every piece — the piece is chosen by `?p=<id>` |
| `nails.html` | Press-on nail sets |
| `account.html` | Customer account page (orders, wishlist, settings) |
| `login.html` | Customer sign-in / sign-up |
| `studio-wvm10r.html` | Saba's admin (add pieces, see orders). Keep the odd filename — it hides the page from casual guessing. It is also blocked in `robots.txt`. |
| `privacy.html`, `terms.html`, `facts.html` | Legal and facts pages |

## Where the data lives

Everything dynamic is in **Supabase** (project `noor-maison`, Mumbai region):

- `products` — the catalogue. The pages read it live on every visit, so a piece
  Saba adds or re-prices in the Studio shows on the site at once.
- `orders` — every order placed on the site.
- `profiles` — customer details saved at checkout.
- Storage bucket `product-photos` — photos Saba uploads from the Studio.

The pages talk to Supabase with plain `fetch()` calls. The long key in the page
code is the public "anon" key — it is safe to be public; the database rules
(RLS) decide what it can read and write. There is no secret key anywhere in
this repo, and there must never be one.

## Payments

Razorpay. The checkout code is finished and test-mode is proven end to end.
It goes live the day Saba's **live** Razorpay keys replace the test ones in
two places: the Supabase Edge Function secrets, and the `razorpayKeyId`
setting near the top of `index.html`, `explore.html` and `product.html`.
The step-by-step list travels with the project files (ask the owner for
`GO-LIVE.md`).

## How to change something

1. Edit the page file.
2. Upload it to this repo, same name, root folder (GitHub web UI is fine).
3. GitHub Pages republishes in about a minute. Hard-refresh to see it.

Two conventions worth knowing before you edit CSS:

- **Later style blocks win.** Each page grew by appending small, clearly
  labelled `<style>` blocks just before `</head>` (for example
  `BUTTON TREATMENT`, `METALLIC GOLD`) instead of rewriting the big original
  stylesheet. To change one of those treatments, edit its own block — do not
  add a competing rule elsewhere.
- **One gold.** Every gold on the site is one metallic family — champagne at
  the top, rich gold in the middle, deep bronze at the bottom — defined in
  the `METALLIC GOLD` block of each page. If you add a gold element, use
  those stops so the site stays one metal.

## Domain

`noormaisonbysaba.com` is registered at GoDaddy and points at GitHub Pages
(apex A records to GitHub; `www` redirects to the apex). HTTPS is on.

## Owner

Noor Maison by Saba, Noorkhan Bazar, Hyderabad — Instagram `@noormaison_by_saba`.
