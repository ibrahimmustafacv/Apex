# APEX Website Deployment Guide

## Quick Deployment Options

### 1. GitHub Pages (Recommended - Free)

1. **Upload to GitHub**:
   - Create new repository on GitHub
   - Upload all files from this folder
   - Enable GitHub Pages in repository Settings > Pages
   - Select "Deploy from a branch" and choose "main"

2. **Access your site**:
   - Your site will be available at: `https://yourusername.github.io/repository-name`
   - Use the `index.html` file for static hosting

### 2. Netlify (Free with custom domain)

1. **Drag & Drop Deployment**:
   - Go to [netlify.com](https://netlify.com)
   - Drag the entire `apex-site-export` folder to Netlify
   - Your site will be live instantly with a random URL
   - Optionally add custom domain

### 3. Vercel (Free)

1. **Import from GitHub**:
   - Connect your GitHub repository to Vercel
   - Automatic deployments on every commit
   - Custom domain support

### 4. Full Stack Deployment (Node.js)

For the complete React + Express application:

1. **Railway/Heroku/DigitalOcean**:
   ```bash
   npm install
   npm run build
   npm start
   ```

2. **Environment Variables**:
   - Set `NODE_ENV=production`
   - Configure database URL if using PostgreSQL

## File Usage Guide

- **`index.html`**: Complete standalone website (use for static hosting)
- **Full project files**: Use for Node.js hosting with backend features
- **`client/`**: React frontend source code
- **`server/`**: Express.js backend API
- **`shared/`**: TypeScript schemas and types

## Post-Deployment Steps

1. **Test all features**:
   - Product browsing and filtering
   - Cart functionality
   - Search feature
   - Mobile responsiveness

2. **Update social media link**:
   - Modify the "Follow Us Here" button URL in `index.html`

3. **Analytics (Optional)**:
   - Add Google Analytics tracking code
   - Monitor site performance

## Troubleshooting

- **Site not loading**: Check file paths and ensure `index.html` is in root
- **Images not showing**: Verify internet connection (images load from Unsplash CDN)
- **Mobile issues**: Clear browser cache and test in incognito mode

Your APEX shoe website is now ready for deployment!