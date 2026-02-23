# Radiant Torus - Landing Page

A beautiful, responsive landing page for Radiant Torus - AI-powered lead generation and Google Maps audit platform.

## Features

✨ **Beautiful Design**
- Violet-to-magenta-pink gradient background with angel numbers (111, 222, 333, etc.)
- Fully responsive (mobile, tablet, desktop)
- Modern UI with smooth animations

🎯 **Services Showcase**
- Lead Generation Service ($111, $222, $333/month)
- Google Maps Audit Service ($111, $222, $333, $555/month)
- Detailed feature lists for each tier

📱 **Responsive Layout**
- Mobile-first design
- Touch-friendly buttons
- Optimized for all screen sizes

⚡ **Fast & Lightweight**
- Single HTML file (no build process needed)
- Pure HTML/CSS (no external dependencies)
- Instant loading

## Deployment Options

### Option 1: GitHub Pages (FREE)
1. Fork this repository
2. Go to Settings → Pages
3. Select "Deploy from a branch"
4. Choose "main" branch and "/" root
5. Your site will be live at `https://yourusername.github.io/radiant-torus-landing`

### Option 2: Netlify (FREE)
1. Go to [netlify.com](https://netlify.com)
2. Click "Add new site" → "Deploy manually"
3. Drag and drop the `index.html` file
4. Your site will be live instantly

### Option 3: Vercel (FREE)
1. Go to [vercel.com](https://vercel.com)
2. Click "New Project"
3. Import this GitHub repository
4. Click "Deploy"
5. Your site will be live with a custom domain option

### Option 4: Custom Domain with Netlify
1. Deploy to Netlify (see Option 2)
2. Go to Site Settings → Domain Management
3. Add your custom domain (e.g., `landing.iconiqai.tech`)
4. Update DNS records as instructed

## Customization

### Update Links
Edit the `onclick` handlers in `index.html` to point to your actual app:
```html
onclick="window.location.href='https://your-app-url.com'"
```

### Change Logo
Replace the image URL in the header:
```html
<img src="YOUR_LOGO_URL" alt="Radiant Torus">
```

### Update Colors
Modify the gradient in the CSS:
```css
background: linear-gradient(135deg, #7b2cbf 0%, #c77dff 25%, ...);
```

### Change Pricing
Edit the pricing cards section with your current pricing.

## Local Development

Simply open `index.html` in your browser - no build process needed!

For local server:
```bash
# Using Python 3
python -m http.server 8000

# Using Node.js
npx http-server
```

Then visit `http://localhost:8000`

## File Structure

```
radiant-torus-landing/
├── index.html          # Main landing page
├── README.md           # This file
└── LICENSE             # MIT License
```

## Backup & Ownership

This repository serves as a permanent backup of your landing page. Even if your Manus subscription lapses, you can always:

1. Clone this repository
2. Deploy it to any hosting platform
3. Continue operating your landing page independently

## Support

For issues or questions, check the main Radiant Torus repository or contact support.

## License

MIT License - Feel free to use and modify this landing page for your business.

---

**Built with ❤️ for Radiant Torus**
