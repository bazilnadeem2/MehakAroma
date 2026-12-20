# Mehak Aroma

A responsive five-page website for **Mehak Aroma**, a Pakistani brand selling ultrasonic air diffusers and pure essential oils for homes, offices and cars.

Built with plain **HTML, CSS and JavaScript** (no frameworks, no CMS) for Web Technology - Project Module 1, Task 1.

## Pages

| File | Page |
|------|------|
| `index.html` | Home (hero slider, features, featured products) |
| `about.html` | About Us |
| `products.html` | Products (diffusers and aroma oils, with filter buttons) |
| `gallery.html` | Gallery (click-to-enlarge lightbox) |
| `contact.html` | Contact details and validated contact form |

## JavaScript features (`js/script.js`)

- Mobile hamburger menu and active-page highlight
- Auto-playing hero image slider with arrows and dots
- Product category filter
- Gallery lightbox (close with the X, a click outside, or Esc)
- Contact form validation (name, email, optional Pakistani phone number, subject, message length) with live error messages
- Back-to-top button and automatic footer year

## Run locally

No setup needed. Open `index.html` in any browser.

## Project structure

```
MehakAroma/
  index.html  about.html  products.html  gallery.html  contact.html
  css/style.css
  js/script.js
  images/        (logo and product artwork, SVG)
  team.txt       (title, names and roll numbers)
```

## Notes

- The images in `images/` are original vector illustrations. To use real product photos, add them to `images/` and update the `src` attributes (or use the same file names).
- The contact form has no backend, so it validates the input and shows a confirmation message only.

## Team

- Muhammad Bazil Nadeem (F2024-0940)

