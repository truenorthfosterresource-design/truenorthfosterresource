# TNFR Landing Page

Welcome to the True North Foster Resource (TNFR) landing page repository.

## About TNFR

TNFR is a complete training and support system for:
- Foster parents
- Kinship caregivers
- Youth in crisis
- Training professionals

Created by Susan Dyck, a foster parent and advocate with 20+ years of real-world experience.

## What's Inside

This landing page includes:

- **Product showcase** - All TNFR offerings with clear pricing
- **Features section** - Key benefits and value propositions
- **Testimonials** - Real stories from caregivers and trainers
- **Responsive design** - Works on all devices (mobile, tablet, desktop)
- **Professional styling** - Modern, accessible, engaging design

## Products Offered

1. **TNFR Workbook** - $39 (one-time)
   - Complete digital workbook (PDF)
   - Practical exercises & worksheets
   - Printable resources

2. **TNFR Premium Membership** - $149/year (or $14.99/month)
   - Everything in the workbook
   - 24/7 Crisis Support App
   - Monthly webinars & updates
   - Resource library
   - AI Assistant
   - Community forum
   - Incident tracking
   - Priority support

3. **Trainer Certification** - $597 (or 3 payments of $199)
   - Everything in Premium (1 year)
   - Trainer manual & materials
   - Facilitator guide
   - Training videos
   - Certification assessment
   - Digital certificate
   - License to teach TNFR

4. **Professional Bundle** - $749
   - Everything in Trainer Certification
   - Professionally printed workbook
   - 2 years Premium access
   - Priority support

## Getting Started

### Option 1: Host on GitHub Pages (Free)

1. Create a new repository
2. Upload these files
3. Go to Settings → Pages
4. Select "Deploy from a branch"
5. Choose your branch and save
6. Your site will be live at `https://yourusername.github.io/repository-name`

### Option 2: Deploy on Netlify (Free & Easy)

1. Go to [netlify.com](https://netlify.com)
2. Sign up with GitHub
3. Click "New site from Git"
4. Select this repository
5. Click "Deploy"

### Option 3: Deploy on Vercel (Free & Fast)

1. Go to [vercel.com](https://vercel.com)
2. Click "New Project"
3. Import this GitHub repository
4. Click "Deploy"

### Option 4: Local Development

Simply open `index.html` in a web browser, or use a local server:

```bash
python -m http.server 8000
# or
npx http-server
```

Then visit `http://localhost:8000`

## File Structure

```
.
├── index.html      # Main landing page
├── styles.css      # All styling
├── script.js       # Interactive features
└── README.md       # This file
```

## Customization

### Colors
Edit the CSS variables at the top of `styles.css`:

```css
:root {
    --primary-color: #2c5282;      /* Main blue */
    --secondary-color: #d4af37;    /* Gold accent */
    /* ... more colors ... */
}
```

### Content
Edit text directly in `index.html`. Key sections:
- Navigation: `<nav class="navbar">`
- Hero: `<section class="hero">`
- Products: `<section id="products">`
- Features: `<section id="features">`
- Testimonials: `<section class="testimonials">`
- Footer: `<footer>`

### Adding Payment Integration

To add payment processing, integrate with:
- **Stripe** - Professional payments
- **Gumroad** - Digital products
- **PayPal** - Simple checkout
- **Shopify** - E-commerce platform

## Next Steps

1. **Set up GitHub Pages or deploy** to Netlify/Vercel
2. **Add contact form** (Formspree, Netlify Forms, or similar)
3. **Integrate payment** (Stripe, Gumroad, PayPal)
4. **Add analytics** (Google Analytics)
5. **Set up email notifications** (Mailchimp, ConvertKit)
6. **Create admin dashboard** (for managing sales, users)
7. **Build the app** (React, Vue, or mobile apps)
8. **Add team members** for content, development, and support

## Support

For questions about TNFR, contact Susan Dyck or the TNFR team.

## License

All content and design © 2026 True North Foster Resource. All rights reserved.

---

**Made with ❤️ for foster families and caregivers.**
