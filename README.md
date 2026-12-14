# ADA-AutoFix-Test-GitHub — ShopNest (e-commerce)

Test shop for AccessZen's Auto Fix over a GitHub repo + GitHub Pages site.
Plain static HTML/CSS in `docs/` (no build step), so every violation maps to
one real file and line.

Live site: https://vinothrajm0407.github.io/ADA-AutoFix-Test-GitHub/

## Pages

| Page | File | Seeded violations |
|---|---|---|
| Home | `docs/index.html` | image-alt, button-name, link-name, color-contrast, aria-roles |
| Shop | `docs/products.html` | label, select-name, list, svg-img-alt |
| Product | `docs/product.html` | html-has-lang, aria-allowed-attr, aria-valid-attr-value, definition-list |
| Cart | `docs/cart.html` | document-title, aria-required-attr, aria-command-name, aria-hidden-focus |
| Checkout | `docs/checkout.html` | meta-viewport, autocomplete-valid, label, frame-title |

**21 violations, 20 WCAG rules**, all ones Auto Fix can fix. Each spot is
marked in the HTML with `<!-- A11Y-TEST: rule -->`. The GitLab (DriveDeal,
cars) and Bitbucket (FreshBite, food) test apps seed the same set, so results
compare across hosts.
