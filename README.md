# Jared Alonzo - Personal Portfolio Website

A modern, responsive personal portfolio website showcasing Jared Alonzo's academic achievements, professional experience, and technical skills.

## 🚀 Features

### Design & User Experience
- **Modern, Clean Design**: Professional blue color scheme with smooth animations
- **Fully Responsive**: Optimized for desktop, tablet, and mobile devices
- **Smooth Scrolling Navigation**: Seamless section transitions
- **Interactive Elements**: Hover effects, animations, and micro-interactions
- **Accessibility**: Keyboard navigation and screen reader support

### Sections
1. **Hero/Landing**: Introduction with name, tagline, and call-to-action buttons
2. **About**: Personal introduction, education, technical skills, and languages
3. **Experience**: Professional experience with Capital One and Procter & Gamble
4. **Projects**: Featured projects including ESL Progression App
5. **Leadership**: Involvement in SEO, MLT, and ColorStack
6. **Contact**: Contact information and resume download

### Technical Features
- **Vanilla HTML/CSS/JavaScript**: No frameworks required
- **Mobile-First Design**: Responsive grid layouts using CSS Grid and Flexbox
- **Performance Optimized**: Debounced scroll events and efficient animations
- **SEO Ready**: Semantic HTML structure and meta tags
- **Cross-Browser Compatible**: Works on all modern browsers

## 📁 File Structure

```
jared-portfolio/
├── index.html              # Main HTML file
├── styles/
│   └── style.css           # Main stylesheet with CSS variables
├── scripts/
│   └── main.js             # JavaScript functionality
├── assets/
│   ├── images/             # For profile photos and project images
│   └── resume.pdf          # Resume file for download
└── README.md               # This file
```

## 🛠️ Setup Instructions

### Prerequisites
- A modern web browser
- Basic knowledge of HTML/CSS/JavaScript (for customization)

### Installation
1. Clone or download this repository
2. Open `index.html` in your web browser
3. The website should load immediately (no build process required)

### Local Development
For local development, you can use any of these methods:

**Using Python (if installed):**
```bash
python -m http.server 8000
```

**Using Node.js (if installed):**
```bash
npx serve .
```

**Using Live Server (VS Code extension):**
- Install the Live Server extension
- Right-click on `index.html` and select "Open with Live Server"

## 🎨 Customization

### Colors
The website uses CSS custom properties (variables) for easy color customization. Edit the `:root` section in `styles/style.css`:

```css
:root {
    --primary-color: #2563eb;      /* Main blue */
    --primary-dark: #1e40af;       /* Darker blue */
    --accent-color: #059669;       /* Green accent */
    --text-primary: #1e293b;       /* Dark text */
    --text-secondary: #64748b;     /* Secondary text */
    /* ... more variables */
}
```

### Content Updates
- **Personal Information**: Update contact details in the HTML
- **Experience**: Modify the experience cards in the Experience section
- **Projects**: Add or modify project cards with your own projects
- **Skills**: Update the skill tags in the About section
- **Profile Photo**: Replace the placeholder with your actual photo

### Adding New Sections
1. Add the HTML structure in `index.html`
2. Add corresponding CSS styles in `styles/style.css`
3. Add navigation link in the navbar
4. Update JavaScript if needed for interactivity

## 📱 Responsive Breakpoints

- **Desktop**: 1024px and above
- **Tablet**: 768px - 1023px
- **Mobile**: Below 768px

## 🌐 Deployment Options

### Free Hosting Services

**Netlify:**
1. Drag and drop the folder to [netlify.com](https://netlify.com)
2. Get instant deployment with custom domain support

**Vercel:**
1. Connect your GitHub repository
2. Automatic deployments on push

**GitHub Pages:**
1. Push to GitHub repository
2. Enable GitHub Pages in repository settings

**Surge.sh:**
```bash
npm install -g surge
surge
```

## 🔧 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📊 Performance

- **Lighthouse Score**: 95+ (Performance, Accessibility, Best Practices, SEO)
- **First Contentful Paint**: < 1.5s
- **Largest Contentful Paint**: < 2.5s
- **Cumulative Layout Shift**: < 0.1

## 🎯 SEO Features

- Semantic HTML structure
- Meta tags for social sharing
- Open Graph tags
- Structured data (JSON-LD)
- Optimized images and assets
- Fast loading times

## 🔒 Security

- No external dependencies (except CDN fonts and icons)
- HTTPS ready
- No sensitive data in code
- Secure external links

## 📈 Analytics Integration

The website includes placeholder analytics tracking. To add Google Analytics:

1. Add your Google Analytics tracking code to the `<head>` section
2. Update the resume download tracking in `scripts/main.js`

## 🤝 Contributing

This is a personal portfolio website, but suggestions for improvements are welcome:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 About Jared Alonzo

- **Current Status**: Computer Science & Mathematics student at The Ohio State University
- **Expected Graduation**: May 2027
- **GPA**: 4.0/4.0
- **Interests**: Social Innovation, Entrepreneurship, International Travel
- **Languages**: Fluent in Spanish, Novice French & Arabic

## 📞 Contact

- **Email**: jaredignacioalonzo@gmail.com
- **Phone**: (513) 510-0620
- **LinkedIn**: [linkedin.com/in/jared-alonzo](https://linkedin.com/in/jared-alonzo)
- **GitHub**: [github.com/alonzoji](https://github.com/alonzoji)

---

*Built with ❤️ using vanilla HTML, CSS, and JavaScript*
