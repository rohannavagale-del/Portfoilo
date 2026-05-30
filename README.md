# Rohan Navagale - Portfolio Website

A modern, responsive portfolio website built with HTML, CSS, and JavaScript.

## Features

- **Responsive Design**: Works perfectly on all devices (desktop, tablet, mobile)
- **Modern UI**: Clean, professional design with smooth animations
- **Interactive Elements**: 
  - Smooth scrolling navigation
  - Mobile-friendly hamburger menu
  - Parallax effects
  - Scroll reveal animations
  - Contact form with validation
  - Typing effect for hero title
  - Counter animations for stats

## Sections

1. **Hero**: Introduction with call-to-action buttons and social links
2. **About**: Personal information and statistics
3. **Projects**: Showcase of featured projects with tech stacks
4. **Skills**: Categorized display of technical skills
5. **Contact**: Contact form and contact information

## File Structure

```
portfolio/
|-- index.html          # Main HTML structure
|-- styles.css          # Styling and responsive design
|-- script.js           # Interactive features and animations
|-- README.md           # This file
```

## Customization Guide

### Personal Information

Update the following in `index.html`:

1. **Name and Title** (Hero section):
   ```html
   <h1 class="hero-title">
       Hi, I'm <span class="highlight">Your Name</span>
   </h1>
   <h2 class="hero-subtitle">Your Title/Role</h2>
   ```

2. **About Section**:
   ```html
   <p>Your personal description...</p>
   <div class="info-item">
       <span class="info-label">Email:</span>
       <span class="info-value">your.email@example.com</span>
   </div>
   ```

3. **Contact Information**:
   ```html
   <div class="contact-item">
       <i class="fas fa-envelope"></i>
       <span>your.email@example.com</span>
   </div>
   ```

### Social Links

Update social media links throughout the file:
```html
<a href="https://github.com/yourusername" class="social-link" aria-label="GitHub">
    <i class="fab fa-github"></i>
</a>
```

### Projects

Modify the projects section with your actual projects:
```html
<div class="project-card">
    <div class="project-image">
        <img src="path/to/your/project-image.jpg" alt="Project Name">
    </div>
    <div class="project-content">
        <h3 class="project-title">Your Project Name</h3>
        <p class="project-description">Project description...</p>
        <div class="project-tech">
            <span class="tech-tag">Technology1</span>
            <span class="tech-tag">Technology2</span>
        </div>
        <div class="project-links">
            <a href="https://your-project-demo.com" class="project-link">
                <i class="fas fa-external-link-alt"></i> Live Demo
            </a>
            <a href="https://github.com/yourusername/project" class="project-link">
                <i class="fab fa-github"></i> GitHub
            </a>
        </div>
    </div>
</div>
```

### Skills

Update the skills section with your actual skills:
```html
<div class="skill-item">
    <i class="fab fa-react"></i>
    <span>React</span>
</div>
```

### Profile Image

Replace the placeholder profile image:
```html
<div class="profile-img">
    <img src="path/to/your/profile-image.jpg" alt="Your Name">
</div>
```

### Colors and Theme

Modify colors in `styles.css` by updating the CSS variables:
```css
:root {
    --primary-color: #4F46E5;    /* Main brand color */
    --secondary-color: #10B981;   /* Secondary accent */
    --accent-color: #F59E0B;      /* Highlight color */
    /* ... other color variables */
}
```

## Deployment

### Local Development

1. Open `index.html` in your web browser
2. Or use a local server:
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js
   npx serve .
   
   # Using PHP
   php -S localhost:8000
   ```

### Online Deployment

You can deploy this portfolio to various platforms:

1. **GitHub Pages** (Free)
   - Push to GitHub repository
   - Enable GitHub Pages in repository settings
   - Select main branch as source

2. **Netlify** (Free tier available)
   - Drag and drop the folder to Netlify
   - Or connect to Git repository

3. **Vercel** (Free tier available)
   - Import from GitHub
   - Automatic deployment on push

4. **Firebase Hosting** (Free tier available)
   - Use Firebase CLI to deploy

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Performance

The website is optimized for:
- Fast loading times
- Smooth animations
- Mobile performance
- SEO best practices

## Security

- No server-side dependencies
- Safe to host on static hosting
- Contact form uses client-side validation (configure backend for production)

## Need Help?

If you need help customizing or have questions:
1. Check the HTML comments in the files
2. Refer to this README
3. Test changes locally before deploying

## License

This portfolio template is open source. Feel free to use it for your personal portfolio.

---

**Happy Coding!** Build something amazing with your portfolio!
