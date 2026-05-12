# PieXpress Website

A modern, responsive website for PieXpress - Lagos's freshest pie delivery service.

## Features

- **Responsive Design**: Works perfectly on desktop, tablet, and mobile
- **Modern UI**: Clean, professional design with smooth animations
- **Menu Display**: Showcases pie combos and drink options
- **Order Integration**: Direct links to Glovo for ordering
- **Performance Optimized**: Fast loading with minimal dependencies

## Technology Stack

- **HTML5**: Semantic markup
- **CSS3**: Modern styling with custom properties
- **JavaScript**: Vanilla JS for interactions
- **Google Fonts**: Playfair Display & DM Sans

## Deployment Options

### Netlify
1. Push to GitHub repository
2. Connect Netlify to your GitHub account
3. Select the repository
4. Set build command: `echo "No build needed"`
5. Set publish directory: `.`
6. Deploy

### Vercel
1. Push to GitHub repository
2. Connect Vercel to your GitHub account
3. Import the repository
4. Set framework preset: "Other"
5. Deploy

### GitHub Pages
1. Push to GitHub repository
2. Go to repository Settings
3. Scroll to "GitHub Pages"
4. Select source: "Deploy from a branch"
5. Select branch: `main`
6. Save and deploy

### Traditional Hosting
Upload the `index.html` file directly to your web server's root directory.

## Local Development

1. Clone the repository
2. Open `index.html` in your browser
3. Or use a local server:
   ```bash
   python -m http.server 8000
   # or
   npx serve .
   ```

## File Structure

```
PieXpress/
├── index.html          # Main website file
├── .gitignore         # Git ignore file
└── README.md          # This file
```

## Customization

- Edit colors and fonts in the CSS variables section (lines 11-23)
- Update menu items and prices in the HTML sections
- Modify contact information and links as needed
- Add analytics tracking in the `<head>` section

## Browser Support

- Chrome/Chromium 60+
- Firefox 55+
- Safari 12+
- Edge 79+
