# APEX - Premium Athletic Footwear Website

A modern, responsive e-commerce website for athletic footwear with Nike/Adidas-inspired design using black and white styling.

## Features

- **Responsive Design**: Optimized for all devices (mobile, tablet, desktop)
- **Product Catalog**: Athletic shoes with categories (Running, Lifestyle, Sports, Casual, Training)
- **Shopping Cart**: Add/remove items with quantity management
- **Search Functionality**: Product search with real-time results
- **Egyptian Pricing**: All prices displayed in EGP (Egyptian Pounds)
- **Social Media Integration**: Direct link to social media page
- **Modern UI**: Clean black and white design with smooth animations

## Technologies Used

- **HTML5**: Semantic markup structure
- **CSS3**: Modern styling with Flexbox and Grid
- **JavaScript**: Interactive functionality and cart management
- **Tailwind CSS**: Utility-first CSS framework via CDN
- **Lucide Icons**: Beautiful icon library
- **Responsive Images**: Optimized product images from Unsplash

## Quick Start

1. **Static Hosting**: Upload all files to any web hosting service
2. **GitHub Pages**: 
   - Upload to GitHub repository
   - Enable GitHub Pages in repository settings
   - Site will be available at `https://yourusername.github.io/repository-name`

## File Structure

```
apex-site-export/
├── index.html          # Main standalone website file
├── README.md          # This documentation
├── package.json       # Node.js project configuration
├── server/            # Backend server files (Node.js/Express)
├── client/            # Frontend React application
├── shared/            # Shared TypeScript schemas
└── config files       # Build and configuration files
```

## Deployment Options

### Option 1: Static Site (Recommended for GitHub)
- Use the `index.html` file - it's a complete standalone website
- No server required, works with GitHub Pages, Netlify, Vercel

### Option 2: Full Stack Application
- Use all files for a complete Node.js application
- Requires Node.js hosting (Heroku, Railway, DigitalOcean)
- Includes backend API and React frontend

## Configuration

### Social Media Link
Update the "Follow Us Here" button URL in the JavaScript section:
```javascript
onclick="window.open('https://ibrahimmustafacv.github.io/my-social-media-page/', '_blank')"
```

### Product Data
Products are stored in the JavaScript `products` array. To modify:
1. Open `index.html`
2. Find the `// Product Data` section
3. Update product information as needed

### Styling
- Colors and themes can be modified in the Tailwind config
- Custom CSS is included in the `<style>` section
- All styling follows a black and white professional theme

## Browser Support

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance Features

- Optimized images via Unsplash CDN
- Minimal JavaScript footprint
- CSS-only animations where possible
- Touch-friendly mobile interface
- Fast loading times

## License

This project is ready for personal or commercial use. All product images are from Unsplash and are free to use.

## Support

For customization or updates, refer to the code comments in `index.html` or the full development files included in this package.