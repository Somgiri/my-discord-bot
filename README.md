# Portfolio Website

A modern, responsive portfolio website built with HTML, CSS, and JavaScript.

## Features

### 🎨 Design
- Modern gradient-based design with smooth animations
- Fully responsive layout (mobile, tablet, desktop)
- Clean and professional UI with custom cursor effects
- Smooth scroll animations and transitions
- Interactive hover effects

### 📱 Sections
1. **Hero Section** - Eye-catching introduction with animated background
2. **About Section** - Personal introduction with statistics counter
3. **Skills Section** - Organized skill categories with tags
4. **Projects Section** - Filterable project showcase with 6 sample projects
5. **Experience Section** - Timeline-based experience and education display
6. **Contact Section** - Functional contact form with validation

### ⚡ Functionality
- Mobile-responsive navigation with hamburger menu
- Project filtering by category (All, Web Apps, Mobile, Design)
- Contact form with real-time validation
- Animated statistics counters
- Scroll progress indicator
- Download CV functionality
- Smooth scrolling navigation
- Active section highlighting
- Parallax effects on hero shapes
- Intersection Observer for scroll animations

### 🎯 Interactive Elements
- 18+ event listeners for user interactions
- Form validation with error messages
- Button ripple effects
- Custom cursor for desktop
- Keyboard navigation support (ESC to close menu)
- Lazy loading support for images

## Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Modern styling with CSS Grid, Flexbox, animations
- **JavaScript (ES6+)** - Interactive functionality
- **Google Fonts** - Inter & Space Grotesk typography

## File Structure

```
/vercel/sandbox/
├── index.html          # Main HTML structure (28KB)
├── style.css           # All styles and animations (19KB)
├── script.js           # Interactive functionality (17KB)
└── README.md           # This file
```

## Getting Started

### Option 1: Direct File Access
Simply open `index.html` in your web browser.

### Option 2: Local Server
```bash
# Using Python 3
python3 -m http.server 3000

# Using Node.js
npx http-server -p 3000

# Then visit: http://localhost:3000
```

## Customization Guide

### 1. Personal Information
Edit `index.html` and replace:
- "Your Name" with your actual name
- "Full Stack Developer & Designer" with your title
- Update email, phone, location in contact section
- Modify social media links

### 2. About Section
- Update the about text paragraphs
- Change statistics (projects, years, clients)
- Replace the placeholder image/avatar

### 3. Skills
Modify the skill tags in each category:
- Frontend skills
- Backend skills
- Tools & Others

### 4. Projects
For each project card, update:
- Project title and description
- Technology tags
- Project links
- Replace SVG placeholders with actual images

### 5. Experience
Update timeline items with:
- Your actual work experience
- Education details
- Dates and descriptions

### 6. Colors & Branding
Edit CSS variables in `style.css`:
```css
:root {
    --primary-color: #6366f1;
    --secondary-color: #ec4899;
    --accent-color: #06b6d4;
    /* Modify these to match your brand */
}
```

### 7. CV Download
Replace the CV download functionality in `script.js` with your actual PDF:
```javascript
// Find the downloadCVButton section
// Replace with link to your actual CV file
```

## Browser Compatibility

Tested and compatible with:
- ✅ Chrome/Edge (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## Performance Features

- Debounced scroll events for better performance
- Intersection Observer for efficient animations
- CSS transforms for smooth animations
- Lazy loading support for images
- Optimized event listeners

## Responsive Breakpoints

- **Desktop**: > 768px
- **Tablet**: 481px - 768px
- **Mobile**: ≤ 480px

## Animations

5 keyframe animations:
1. `float` - Floating shapes in hero
2. `slideInUp` - Hero content entrance
3. `scrollBounce` - Scroll indicator
4. `shimmer` - Image container effect
5. `fadeIn` - General fade-in effect

## Accessibility

- Semantic HTML structure
- ARIA labels for social links
- Keyboard navigation support
- Focus states for interactive elements
- Proper heading hierarchy

## Future Enhancements

Consider adding:
- Dark/Light mode toggle
- Blog section
- Testimonials section
- Real backend for contact form
- Project detail pages
- Multi-language support
- Analytics integration

## License

MIT License - Feel free to use this template for your own portfolio!

## Credits

Built with modern web technologies and best practices.
Fonts: Google Fonts (Inter, Space Grotesk)

---

**Note**: This is a template. Remember to customize all content with your actual information before deploying!
