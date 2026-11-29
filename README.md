<div align="center">

# 🛏️ SR Mattress

**A fast, bilingual (English + हिंदी) website for a mattress & pillow maker in Ajmer, with a built-in admin dashboard to manage products and prices.**

[**🌐 Live Site**](https://srmattress.vercel.app/) · [Products](https://srmattress.vercel.app/products.html) · [Contact](https://srmattress.vercel.app/contact.html)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/Vanilla%20JS-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)

</div>

---

## 📖 About

SR Mattress makes soft, durable mattresses and pillows in Ajmer, Rajasthan, and sells both retail and wholesale. This website is their online storefront: customers can browse products, see size-wise prices and wholesale rates, and send an enquiry straight to WhatsApp.

The shop owner can update prices, stock and products from a private admin page, so nothing needs to be re-uploaded to GitHub for a price change.

## ✨ Features

**For customers**
- 🌐 **Two languages**: every page exists in English and Hindi, with a language switch in the footer
- 🛒 **Product catalogue** with size-wise prices, "Starting at" price, badges and an **Out of Stock** state
- 💼 **Wholesale section**: per-product wholesale price, minimum order quantity and bulk discount slabs
- 💬 **WhatsApp enquiry form**: fills a ready-made message (name, phone, product, size, quantity) and opens WhatsApp
- 🟢 **Floating WhatsApp button** on every page
- 📍 **Google Map**, opening hours and FAQ on the Contact page
- 🖨️ **Print-friendly price list**: printing the Products page gives a clean A4 price sheet
- 📱 **Fully responsive**: on touch screens, price details show under each card instead of on hover

**For the owner**
- 🔐 **Admin dashboard** (`admin.html`) with email + password login
- ✏️ Change prices per size, add or remove sizes, set wholesale price and MOQ
- 📦 Mark a product *Out of Stock* or hide it from the website
- ➕ Add a new product or delete an old one
- ⚡ Changes go live instantly, with no redeploy needed
- 🔁 Contact page dropdowns (product and size) update automatically from the same data

**Under the hood**
- 🔎 SEO-ready: canonical links, `hreflang` for EN/HI, Open Graph tags and LocalBusiness structured data (JSON-LD)
- ♿ Accessibility: keyboard focus styles, ARIA labels, reduced-motion support
- 🛟 **Never breaks**: if Firebase is down or not set up, the pages keep showing the built-in products written in the HTML
- 🚀 Lazy-loaded images, no framework, no build step

## 📄 Pages

| English | हिंदी | What it is |
| :-- | :-- | :-- |
| `index.html` | `index-hi.html` | Home: hero video, features, product slider, quality story |
| `about.html` | `about-hi.html` | Brand story, values, how the mattresses are made |
| `products.html` | `products-hi.html` | Products, prices, wholesale info and rate slabs |
| `contact.html` | `contact-hi.html` | Address, hours, WhatsApp enquiry form, map, FAQ |
| `admin.html` | (same) | Private product manager (not linked from the site, `noindex`) |

## 🗂️ Project Structure

```
.
├── index.html / index-hi.html
├── about.html / about-hi.html
├── products.html / products-hi.html
├── contact.html / contact-hi.html
├── admin.html              # admin dashboard
├── style.css               # main styles
├── style-hi.css            # extra styles for Devanagari text (loaded on Hindi pages)
├── admin.css               # admin dashboard styles
├── admin.js                # admin login, add / edit / delete products
├── products-live.js        # fills the Products page from Firestore
├── contact-live.js         # fills Contact form dropdowns from Firestore
├── firebase-config.js      # Firebase web config (public keys)
├── firestore.rules         # database security rules (paste into Firebase console)
├── SETUP-GUIDE.md          # one-time admin setup, step by step
└── assets/
    ├── img/                # product photos, logos, gallery images
    └── video/hero.mp4      # home page hero video
```

## 🧰 Tech Stack

- **Frontend**: HTML5, CSS3 (custom properties, grid, `:has()`, scroll-driven animation), vanilla JavaScript (ES modules)
- **Backend**: Firebase Authentication + Cloud Firestore (free Spark plan), loaded from the Firebase CDN
- **Fonts & icons**: Google Fonts (Playfair Display, Poppins, Dancing Script, Noto Devanagari), Font Awesome
- **Hosting**: Vercel (static site)

## 🚀 Run Locally

The `.js` files use ES modules, so they **do not work by double-clicking** an HTML file (`file://`). Use any local server:

```bash
# Python
python3 -m http.server 8000

# or Node
npx serve .
```

Then open <http://localhost:8000>. (Or use the *Live Server* extension in VS Code.)

## 🔐 Admin Dashboard Setup (one-time, ~15 minutes)

Everything runs on Firebase's free plan; no card needed. The full guide is in [`SETUP-GUIDE.md`](./SETUP-GUIDE.md). In short:

1. Create a Firebase project and register a **Web app**
2. Paste the config values into `firebase-config.js`
3. Enable **Email/Password** sign-in and create the admin user
4. Create a **Firestore** database (region `asia-south1`, production mode)
5. Paste [`firestore.rules`](./firestore.rules) into the Rules tab and replace `ADMIN_EMAIL_HERE@gmail.com` with the admin's email, then **Publish**
6. Add your site's domain (for example `srmattress.vercel.app`) under **Authentication → Settings → Authorized domains**
7. Open `/admin.html`, log in, and click **Import Old Products** (once)

> **Security:** the Firebase keys in `firebase-config.js` are public by design. The real protection is `firestore.rules`: anyone can *read* products, but only the admin email can *write* or *delete*. Never skip step 5, and do not link the admin page from the site menu.

## ✏️ Day-to-day Use

| I want to… | Do this |
| :-- | :-- |
| Change a price, wholesale rate or stock | Log in to `/admin.html`, open the product, edit, **Save** |
| Hide or show a product | Untick / tick **Show on website** |
| Add a new product photo | Upload it to `assets/img/` in the repo, then type `assets/img/your-photo.jpg` in the admin |
| Change address, hours or FAQ | Edit the HTML of the Contact and About pages (both languages) |
| Change the WhatsApp / phone number | Search for `918852099018` and replace it in all pages and in `products-live.js` |

## 🌍 Deploy

The site is static, so no build step is needed.

- **Vercel**: import the repo, framework preset *Other*, leave build command empty, output directory `./`
- **GitHub Pages / Netlify**: also work, just publish the repo root

After every `git push`, Vercel redeploys automatically.

## 📞 Business Contact

**SR Mattress**
Plot No. 43 & 44, Khasra No. 541, Foysagar Road, near Shani Mandir, Gram Hathi Khera, Hathi Khera Main Road, Ajmer - 305004, Rajasthan
📞 [+91 88520 99018](tel:+918852099018) · ✉️ [info@srmattress.com](mailto:info@srmattress.com)
🕘 Mon - Sat: 10:00 AM - 8:00 PM · Sunday by appointment

## 👨‍💻 Author

Built by **Sahil**, a frontend developer from Ajmer. [GitHub](https://github.com/sahil67-sn)

---

<div align="center">

© 2026 SR Mattress. All rights reserved.

</div>
