# C2Media Website

A modern, professional website for C2Media, a Dominican Republic-based Business Process Outsourcing (BPO) company.

## Features

- 🎨 Modern, clean design with navy blue, white, and aqua color scheme
- 📱 Fully responsive design for all devices
- ⚡ Fast loading and optimized performance
- 🌐 SEO-friendly structure
- 📞 WhatsApp integration
- 📧 Contact form with validation
- 🎭 Smooth animations and interactions
- 🧭 Easy navigation with mobile menu

## Structure

```
c2media2/
├── index.html          # Main HTML structure
├── styles.css          # Complete styling with responsive design
├── script.js           # Interactive functionality
└── README.md          # This file
```

## Sections

1. **Hero Section** - Main headline with call-to-action
2. **About Us** - Company story and highlights
3. **Services** - All BPO offerings
4. **Why Choose C2Media** - Key advantages
5. **Testimonials** - Client feedback
6. **Contact** - Contact form and information
7. **Footer** - Links and social media

## Getting Started

Simply open `index.html` in a web browser to view the website.

## Customization

### Colors
Edit the CSS variables in `styles.css`:
```css
:root {
    --primary-color: #1e3a8a; /* Navy blue */
    --secondary-color: #3b82f6; /* Lighter blue */
    --accent-color: #06b6d4; /* Aqua blue */
}
```

### Contact Information
Update contact details in `index.html`:
- Phone number in contact section
- WhatsApp button link
- Email address
- Social media links

### Form Submission
Currently, the contact form simulates submission. To connect to a backend:

1. Replace the form submission in `script.js`
2. Add your form endpoint
3. Include any necessary validation or spam protection

## Performance Features

- Optimized CSS and JavaScript
- Lazy loading ready for images
- Smooth scrolling
- Debounced scroll events
- Intersection Observer for animations
- Mobile-first responsive design

## Browser Support

- Chrome/Chromium 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## Deployment

This is a static website and can be deployed to:
- Netlify
- Vercel
- GitHub Pages
- Any static hosting service

## Contact Form Integration

To make the contact form functional, you can integrate with:
- Netlify Forms
- Formspree
- Getform
- Custom backend API

Example for Formspree:
```html
<form action="https://formspree.io/f/your-form-id" method="POST">
```

## Images

The current design uses placeholder icons. To add real images:

1. Add images to an `images/` folder
2. Update image sources in HTML
3. Optimize images for web (WebP format recommended)
4. Add alt text for accessibility

## License

© 2025 C2Media. All rights reserved.