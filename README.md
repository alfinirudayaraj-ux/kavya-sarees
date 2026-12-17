# Kavya Silks — Liquid Glass Saree Boutique

Live site: https://alfinirudayaraj-ux.github.io/kavya-sarees/

A distraction-free saree boutique in a black / silver / white liquid-glass
theme (transparent frosted-glass header, nav, cards and buttons with silver
and white outlines). Completely static — nothing auto-moves or follows the
cursor. All 88 sarees in 3 collections (Mayura Peacock, Kanchipuram Heritage,
Temple Bridal), search/filter/sort, close-up quick-view, Focus Mode, basket,
wishlist, checkout and WhatsApp ordering.

## Before you share it — 3 things to set YOUR values

1. **Your WhatsApp number** — in `index.html` search for `919876543210`
   (appears in `SELLER_PHONE` and in the footer link) and replace with your
   number including country code, no `+`. Orders sent with the green
   "Order on WhatsApp" button go to that number.
2. **Prices** — in `index.html` search `const PRODUCTS` — each saree is one
   entry like `{"id":"KS001",...,"price":2999,"mrp":5999,...}`. Change the
   numbers, keep the commas.
3. **Testimonials / phone in footer** — search `Meenakshi` (reviews) and
   `98765 43210` (footer text).

## How checkout works today (important)

This is a static GitHub Pages site: the checkout form validates the order and
shows a confirmation with an order number. Orders are saved in the customer's
own browser (localStorage) — they do **not** reach you automatically.
To receive real orders use the WhatsApp button (works today, once the number
above is yours), or connect a real payment/order backend later
(Razorpay + a small server / form service).

## Updating the site

Edit `index.html` (and add photos under `images/`), then:

```
git add -A
git commit -m "update"
git push
```

GitHub Pages rebuilds in about a minute.

## Local copy

Edit the source copy at `D:\tmp\kavya-sarees\site\template.html`, run
`python build.py` there to regenerate `index.html` with all 88 products,
then copy `index.html` into this folder and push.
