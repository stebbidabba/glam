# Snyrtistofan Glam Website

A complete responsive website for Snyrtistofan Glam beauty salon built with HTML, CSS, and JavaScript.

## Features

- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Hero Slideshow**: Automatic cycling through 3 background images
- **Scroll Animations**: Smooth fade-in and slide-in effects as sections come into view
- **Interactive Elements**: Hover effects, click animations, and smooth transitions
- **Mobile Menu**: Hamburger menu for mobile navigation
- **Contact Form**: Functional form with validation
- **Gallery Lightbox**: Click on gallery images to view them in full size
- **Smooth Scrolling**: Navigation links smoothly scroll to sections

## File Structure

```
olof/
├── index.html          # Main HTML file
├── styles.css          # All CSS styles
├── script.js           # All JavaScript functionality
├── README.md           # This file
└── [Image files]       # Place your images in the root directory
```

## Required Images

Place these images in the root directory:

- `glam.jpg` - Logo image
- `landing1.webp` - Hero background image 1
- `landing2.webp` - Hero background image 2  
- `landing3.webp` - Hero background image 3
- `find.jpg` - Contact section image

Create a `glam/images/` folder and place:

- `about.webp` - About section image
- `work1.webp` through `work6.webp` - Gallery images

## Setup Instructions

1. Place all required images in the correct locations
2. Open `index.html` in a web browser
3. The website is ready to use!

## Customization

### Colors
The color scheme is defined in CSS variables:
- Primary text: `#2F2F2F`
- Muted text: `#9A9A9A`
- Background: `#F7FBF8`
- Gold gradient: `linear-gradient(135deg, #E9DDBE, #CDB888 50%, #9C8655)`

### Fonts
- Headings: Cormorant Garamond
- Script accents: Allura
- Body text: Inter

### Booking Link
The booking button and service cards link to:
`https://noona.is/snyrtistofanglam/book?source=CompanyPageEmployees&employeeId=nKdsQjyqWzDFtNcYg`

## Browser Support

- Chrome (recommended)
- Firefox
- Safari
- Edge

## Features Implemented

✅ Sticky header with transparent background over hero
✅ Logo and navigation (Heim, Um okkur, Þjónusta, Fyrri verk, Hafðu samband)
✅ Hero section with slideshow background
✅ About section with image and text
✅ Services section with interactive cards
✅ Gallery section with hover effects
✅ Contact section with form and map
✅ Footer with contact info
✅ Responsive design for all screen sizes
✅ Scroll animations and interactive effects
✅ Mobile menu functionality
✅ Contact form validation
✅ Gallery lightbox functionality

## Notes

- The website uses modern CSS features like Grid and Flexbox
- JavaScript includes intersection observer for scroll animations
- All animations are smooth and performant
- The design follows the specified color scheme and typography
- No external dependencies required - pure HTML, CSS, and JavaScript
