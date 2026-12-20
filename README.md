# ANGEL – Jewellery Beyond Time

A premium luxury jewellery e-commerce website built with pure HTML, CSS and
JavaScript. It is a single file with no frameworks, no build step and no
installation.

## Features

- Animated black-and-gold intro screen with the ANGEL logo
- Full-screen hero with a rotating showcase of jewellery photography
- Collections: Bridal, Everyday Luxury, Diamond, Gold and Limited Editions
- Product grid with hover effects, ratings, quick view and wishlist
- Product pop-up with image zoom, material and gemstone details, size selection
- Shopping bag drawer with a "Your order" summary
- Collection discounts: Diamond 10%, Gold 5%, Emerald 20%
- Recently viewed items and personalised recommendations
- Search overlay, category filters and sorting
- About page with the brand story
- Checkout with delivery details, order summary and payment options (demo)
- Prices in Indian rupees (₹)
- Responsive layout for desktop, tablet and mobile

## How to run

1. Download or clone this repository.
2. Open `index.html` in any modern browser.

For live editing, open the folder in VS Code and use the Live Server extension.

## Customising

| What | Where in the code |
|------|-------------------|
| Products and prices | `const P=[` |
| Discount rules | `const DISC=` |
| Colours | `:root{` in the `<style>` section |
| Images | `const IMG=` and `const EDI=` |

## Notes

- Checkout is a demo. No payment is taken and no orders are stored.
- Wishlist, bag and recently viewed items are saved in the browser.
- To accept real payments, connect a payment provider such as Razorpay and
  add a backend for orders.

## Tech

HTML5 · CSS3 · Vanilla JavaScript

## Licence

All rights reserved. Replace this line with a licence of your choice, for
example MIT.
