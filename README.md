# In Style Fashion – boutique website

HTML, CSS, JavaScript and Bootstrap 5 (included locally). No build step.

## Folder structure

    instyle-fashion/
    ├── index.html            Home
    ├── collections.html      Collections with category filtering
    ├── new-arrivals.html     New Arrivals
    ├── about.html            About Us
    ├── contact.html          Contact + form
    ├── css/
    │   ├── style.css         Colours, layout, animations
    │   └── fonts.css         Local font setup
    ├── js/
    │   ├── data.js           EDIT: business details, categories, products
    │   └── main.js           Header, footer, dropdown, cards, popup, form
    ├── assets/images/
    │   ├── logo.png          Your logo, cropped from your screenshot
    │   ├── hero.svg          Home banner illustration
    │   ├── about.svg         About page illustration
    │   └── products/         21 sample product illustrations
    ├── vendor/bootstrap/     Bootstrap 5.3.3 and its licence
    ├── vendor/fonts/         Cormorant Garamond and Jost, with licences
    └── README.md

## Run locally

1. Unzip the folder.
2. Double-click `index.html`.

Or run a local server from inside the folder:

    python -m http.server 8000      (use python3 on Mac/Linux)

then open http://localhost:8000. The VS Code "Live Server" extension also works.
Internet is needed only for the external links (WhatsApp, Instagram, Maps).

## Editing

- **Products and prices:** edit `PRODUCTS` in `js/data.js`.
- **Your photos:** put e.g. `green-kurti.jpg` in `assets/images/products/` and set
  `image: "green-kurti.jpg"`. Portrait 4:5 photos fit best.
- **Categories:** edit `CATEGORIES` in `js/data.js`. The dropdown, filters and
  footer category list update automatically. The About page text is in `about.html`.
- **Phone, address, links:** update `BUSINESS` in `js/data.js`, and also the
  copies written directly in the HTML pages (search for the old value).
- **Colours:** the variables at the top of `css/style.css`.
- **Header / footer:** `renderHeader` and `renderFooter` in `js/main.js`.

## Before going live

- [ ] Replace sample products, prices and illustrations with real ones.
- [ ] Remove the "demo" labels once real (search for "demo" and "sample").
- [ ] Replace `logo.png` with your original logo file for sharper quality.
- [ ] Check the About page wording and tagline.
- [ ] Test the WhatsApp, Instagram and Google Maps links on your phone.

The contact form does not store or email anything. It opens WhatsApp with the
message filled in, and the visitor presses Send.
