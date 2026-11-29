# G1itchOverlays

Marketing and storefront site for G1itchOverlays — rank overlays and stream FX
for OBS. Currently Apex Legends and Marvel Rivals.

Static single page, no build step. `index.html` is the whole site; the only
external dependency is Google Fonts (Teko and Saira Condensed), which the
overlay products use too.

## Domain

Live at **g1itchoverlays.com** (registered on Squarespace via Google Workspace;
email is Google Workspace, contact address support@g1itchoverlays.com).

The old domain **svoidsapexfx.com** forwards here. Keep it renewed: past
customers' receipts and old links still point at it, and the old mailbox
(svoid37@svoidsapexfx.com) still receives mail.

Changing the domain again means updating `CNAME`, every `mailto:`, and `og:url`
together, and only after the new mailbox is confirmed working.

## Publishing

Served by GitHub Pages from `main`, at the apex domain in `CNAME`.

DNS records needed at the registrar:

| Type | Name | Value |
|---|---|---|
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| CNAME | `www` | `svoid37-stack.github.io.` |

Turn on **Enforce HTTPS** in Settings → Pages once the certificate is issued.

## Before this goes live

- [x] Set the prices — $7.99 overlay, $15.99 custom frame
- [x] Buy button wired to the Stripe payment link (Apex)
- [x] Contact address — support@g1itchoverlays.com
- [ ] **Rivals buy button** — `#buyRivalsBtn` in `index.html` is a disabled
      "Coming soon" placeholder (marked `data-todo="stripe-link-pending"`) and
      the listing's badge reads "Coming soon". Create a separate Stripe payment
      link for the Rivals overlay, turn the placeholder back into a link, and
      flip the badge to `status live` / "Out now". It is
      deliberately *not* pointed at the Apex link: that would check buyers out
      against the wrong product.

## Promo codes

Free copies for streamers and viewer discounts are handled by the store
(100%-off and percentage codes), not by anything in the overlay file. A code
check inside the HTML would be trivially removable and would only add friction
for paying customers.

## Product source

The overlays live in their own private repos, deliberately not in this one —
this repo is public.

| Product | Repo | Game API |
|---|---|---|
| Apex Rank Overlay | `Overlays/Apex/Apex-Overlay` | [Apex Legends Status](https://apexlegendsstatus.com) |
| Rivals Rank Overlay | `Overlays/Rivals/Rivals-Overlay` | [Marvel Rivals API](https://marvelrivalsapi.com) |

## Adding another game

The `#overlays` section stacks one `.product` block per game. Copy the Rivals
block, change the `.game-tag`, the `<h3>`, the `.feats` list and the buy link.
The `.product + .product` rule draws the divider between them automatically, and
the 900px media query collapses them to one column.

Also update, or the new game will be half-listed:

- the hero `.eyebrow` (lists the games)
- the "Stats come from a public API" panel in `#safe`
- the trademark line in the footer, and in `terms.html` / `privacy.html`
- the "Console?" and season-threshold answers in `#faq`
