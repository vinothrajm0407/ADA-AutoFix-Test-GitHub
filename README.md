# ADA-AutoFix-Test-GitHub — ShopNest (e-commerce)

Test shop for AccessZen's Auto Fix over a GitHub repo + GitHub Pages site.
Plain static HTML/CSS in `docs/` (no build step), so every violation maps to
one real file and line.

Live site: https://vinothrajm0407.github.io/ADA-AutoFix-Test-GitHub/

## Demo login

| Email | Password |
|---|---|
| demo@accesszen.test | Demo@123 |

Sign in at `login.html`. `account.html` is members-only: without signing in it
sends you to the sign-in page. This is a browser-only demo login for testing
AccessZen's scans behind a sign-in (not real security). In AccessZen use
login page `https://vinothrajm0407.github.io/ADA-AutoFix-Test-GitHub/login.html` with the email and password above.

## Pages

| Page | File | Seeded violations |
|---|---|---|
| Home | `docs/index.html` | image-alt, button-name, link-name, color-contrast, aria-roles |
| Shop | `docs/products.html` | label, select-name, list, svg-img-alt |
| Product | `docs/product.html` | html-has-lang, aria-allowed-attr, aria-valid-attr-value, definition-list |
| Cart | `docs/cart.html` | document-title, aria-required-attr, aria-command-name, aria-hidden-focus |
| Checkout | `docs/checkout.html` | meta-viewport, autocomplete-valid, label, frame-title |
| Sign in | `docs/login.html` | none (clean) |
| My account (members only) | `docs/account.html` | image-alt, button-name, aria-required-parent (2 tabs), object-alt |

**26 violations across 22 WCAG rules**, all ones Auto Fix can fix. Each spot is
marked in the HTML with `<!-- A11Y-TEST: rule -->`. The GitLab (DriveDeal) and Bitbucket (FreshBite) test apps
seed the same set, so results compare across hosts.
