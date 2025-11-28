# Animated Portfolio Website

A modern, responsive portfolio website with smooth animations and interactive elements.

## Features

- 🎨 Modern gradient design with glassmorphism effects
- 📱 Fully responsive design for all devices
- ⚡ Smooth scroll animations and transitions
- 🎭 Interactive hover effects and 3D transformations
- 📊 Animated counters and progress indicators
- 💫 Floating shapes and parallax effects
- 📧 Working contact form with validation
- 🎯 Mobile-friendly navigation
- 🌟 Custom cursor trail effects

## Sections

1. **Hero Section** - Animated introduction with floating shapes
2. **About** - Personal information with animated statistics
3. **Skills** - Interactive skill showcase with hover effects
4. **Projects** - Project gallery with 3D tilt effects
5. **Contact** - Contact form with social media links

## Customization

### Personal Information
Edit the following in `index.html`:

```html
<!-- Update your name -->
<span class="name">Your Name</span>

<!-- Update your title -->
<span class="title-text">Full Stack Developer</span>

<!-- Update description -->
<p class="hero-description">
    I create beautiful, functional, and user-centered digital experiences.
</p>

<!-- Update stats -->
<div class="stat">
    <h4>50+</h4>
    <p>Projects Completed</p>
</div>
```

### Contact Information
Update your contact details:

```html
<!-- Email -->
<p>your.email@example.com</p>

<!-- Phone -->
<p>+1 (555) 123-4567</p>

<!-- Location -->
<p>Your City, Country</p>

<!-- Social Links -->
<a href="https://github.com/yourusername" class="social-link">
    <i class="fab fa-github"></i>
</a>
```

### Projects
Replace the sample projects with your own:

```html
<div class="project-card">
    <div class="project-image">
        <div class="project-placeholder">
            <i class="fas fa-laptop-code"></i>
        </div>
        <div class="project-overlay">
            <a href="https://yourproject.com" class="project-link">
                <i class="fas fa-external-link-alt"></i>
            </a>
            <a href="https://github.com/yourusername/project" class="project-github">
                <i class="fab fa-github"></i>
            </a>
        </div>
    </div>
    <div class="project-content">
        <h3>Your Project Name</h3>
        <p>Project description here.</p>
        <div class="project-tech">
            <span>React</span>
            <span>Node.js</span>
            <span>MongoDB</span>
        </div>
    </div>
</div>
```

### Skills
Update the skills section with your technologies:

```html
<div class="skill-item">
    <i class="fab fa-react"></i>
    <span>React</span>
</div>
```

### Colors
To change the color scheme, update the CSS variables in `styles.css`:

```css
:root {
    --primary-color: #6366f1;
    --secondary-color: #8b5cf6;
    --gradient: linear-gradient(45deg, #6366f1, #8b5cf6);
}
```

## Technologies Used

- HTML5
- CSS3 (Grid, Flexbox, Animations)
- JavaScript (ES6+)
- Font Awesome Icons
- Google Fonts (Inter)

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Getting Started

1. Clone or download the files
2. Open `index.html` in your browser
3. Customize the content as needed
4. Deploy to your preferred hosting platform

## Deployment

You can deploy this portfolio to:
- GitHub Pages
- Netlify
- Vercel
- Any static hosting service

## License

This project is open source and available under the MIT License.

## Support

If you have any questions or need help customizing the portfolio, feel free to reach out!
