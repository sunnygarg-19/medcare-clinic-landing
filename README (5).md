# 🏥 MedCare — Doctor Clinic Landing Page

> A clean, modern, and fully responsive medical clinic landing page built with pure HTML, CSS & JavaScript. Designed to convert visitors into booked patients with a trust-focused layout, smooth interactions, and a strong call-to-action structure.

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Responsive](https://img.shields.io/badge/Responsive-Design-brightgreen?style=for-the-badge)

---

## 🌐 Live Demo

> 🔗 [Add your deployed link here once live!]

---

## ✨ Features

- 🎨 **Professional Medical UI** — Clean blue & white design using Plus Jakarta Sans font with Phosphor Icons
- 📱 **Fully Responsive** — Looks great on all screen sizes with a slide-in mobile menu
- 🦸 **Conversion-Focused Hero** — Badge, headline, trust points, dual CTA buttons & floating stat cards
- ⚖️ **Problem / Solution Section** — Side-by-side layout contrasting patient pain points with clinic solutions
- 🏆 **Benefits Grid** — 5 clinic advantage cards with icons
- 🪜 **How It Works** — 4-step visual process with a connecting step line
- 💬 **Patient Testimonials** — 3 verified star-rated reviews
- ❓ **FAQ Accordion** — Smooth animated open/close with ARIA accessibility support
- 📣 **Final CTA Banner** — Bold call-to-action section to capture appointment bookings
- 📌 **Sticky Navbar** — Shrinks with a shadow on scroll for a polished feel
- 🔝 Clean footer with quick links, contact info & clinic hours

---

## 📁 Project Structure

```
medcare-clinic-landing/
├── index.html      # Full single-page landing page
├── style.css       # All styles, layout & responsive rules
├── script.js       # Sticky navbar, mobile menu & FAQ accordion logic
└── README.md
```

---

## 🗂️ Page Sections

| Section | Description |
|---|---|
| **Navbar** | Sticky header with logo, nav links, Book Appointment CTA & mobile hamburger menu |
| **Hero** | Headline, trust bullet points, dual CTAs, doctor image & floating stat cards (4.9★ rating, 24/7 care) |
| **Problem / Solution** | Two-column layout — patient pain points on the left, clinic solutions on the right |
| **Benefits** | 5-card grid — Experienced Doctors, Quick Appointments, Patient-First, Modern Facilities, Complete Care |
| **How It Works** | 4-step process — Book → Visit → Diagnosis → Recovery |
| **Testimonials** | 3 verified patient reviews with star ratings |
| **FAQ** | Accordion with 4 common questions, smooth open/close animation |
| **Final CTA** | Full-width banner with Book Appointment + Call Now buttons |
| **Footer** | Brand info, quick links, contact details & clinic hours |

---

## 🚀 Getting Started

No build tools or installation needed!

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/medcare-clinic-landing.git

# Navigate into it
cd medcare-clinic-landing

# Open in browser
open index.html
```

Use the **Live Server** extension in VS Code for the best development experience.

---

## 🌍 Deployment (Free Options)

### ⚡ Option 1 — Netlify Drop *(Easiest — 60 seconds)*
1. Go to [app.netlify.com/drop](https://app.netlify.com/drop)
2. Drag & drop your project folder
3. Get a live `https://` link instantly!

### 🐙 Option 2 — GitHub Pages
1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Select `main` branch → Save
4. Live at: `https://yourusername.github.io/medcare-clinic-landing`

---

## ⚙️ Customization Guide

### 🏷️ Change Clinic Name
Search for `MedCare` in `index.html` and replace it with your clinic's name throughout.

### 📞 Update Phone Number
Search for `+1234567890` in `index.html` and replace with your clinic's number.

### 📧 Update Email
Search for `info@medcare.com` in `index.html` and update to your email address.

### 📍 Update Address & Hours
In the footer section of `index.html`, find:
```html
<li><i class="ph ph-map-pin"></i> 123 Health Ave, Medical District</li>
<li><i class="ph ph-clock"></i> Mon-Sat: 8AM - 8PM</li>
```
Replace with your clinic's real address and opening hours.

### 🖼️ Replace Hero Image
In `index.html`, find the `<img class="hero-image">` tag and replace the `src` with your own photo URL or local image path.

### ❓ Add / Edit FAQ Questions
In `index.html`, duplicate any `.accordion-item` block:
```html
<div class="accordion-item">
    <button class="accordion-header" aria-expanded="false">
        Your question here?
        <i class="ph ph-caret-down"></i>
    </button>
    <div class="accordion-content">
        <p>Your answer here.</p>
    </div>
</div>
```

### 🎨 Change Color Theme
At the top of `style.css`, edit the CSS variables:
```css
:root {
    --primary: #your-brand-color;
    --primary-dark: #your-dark-shade;
}
```

---

## 🧩 Dependencies

All dependencies are loaded via CDN — no npm install required.

| Library | Usage |
|---|---|
| [Phosphor Icons](https://phosphoricons.com/) | All icons throughout the page |
| [Plus Jakarta Sans](https://fonts.google.com/specimen/Plus+Jakarta+Sans) | Main typography |
| [Unsplash](https://unsplash.com/) | Hero & FAQ images (replace with your own) |

---

## ♿ Accessibility

- ARIA `aria-expanded` attributes on all accordion buttons
- Semantic HTML5 structure (`header`, `nav`, `section`, `footer`)
- Alt text on all images
- Keyboard-navigable navigation and buttons

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

<p align="center">Built with ❤️ to help clinics get more patients online</p>
