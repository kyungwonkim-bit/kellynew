# Portfolio Website

A modern, responsive portfolio website to showcase your work and skills.

## Features

- Clean and modern design
- Fully responsive (mobile, tablet, desktop)
- Smooth scrolling navigation
- Animated elements on scroll
- Portfolio grid layout
- Contact section with social links

## How to Use

1. **Open the website**: Simply open `index.html` in your web browser

2. **Customize Your Content**:

   ### Personal Information (index.html)
   - Replace "Your Name" with your actual name (line 28)
   - Update the subtitle with your role/title (line 29)
   - Edit the About Me section with your bio (lines 39-41)
   - Update your skills in the skills section (lines 45-51)

   ### Portfolio Projects (index.html)
   - Replace placeholder images with your project screenshots
   - Update project titles and descriptions (lines 60-93)
   - Add links to your live projects or GitHub repos
   - Add more portfolio items by copying the `.portfolio-item` div structure

   ### Contact Information (index.html)
   - Update email address (line 102)
   - Add your GitHub, LinkedIn, Twitter URLs (lines 103-105)
   - Add or remove social links as needed

3. **Customize Colors** (styles.css):
   - Edit the CSS variables at the top of `styles.css` to change colors:
     - `--primary-color`: Main accent color
     - `--secondary-color`: Secondary accent color
     - `--text-dark`: Main text color
     - `--text-light`: Secondary text color

4. **Add Your Own Images**:
   - Create an `images` folder in the project directory
   - Add your project screenshots and profile photo
   - Update the image paths in `index.html`
   - Current placeholder images use `https://via.placeholder.com/400x300`

## Deployment

You can host this website on:

- **GitHub Pages**: Push to a GitHub repo and enable Pages in settings
- **Netlify**: Drag and drop the folder to deploy.netlify.com
- **Vercel**: Import your GitHub repo or drag and drop
- **Any web hosting service**: Upload all files to your hosting provider

## File Structure

```
kellynew/
├── index.html      # Main HTML file
├── styles.css      # All styling
├── script.js       # JavaScript for interactivity
└── README.md       # This file
```

## Browser Support

Works on all modern browsers:
- Chrome
- Firefox
- Safari
- Edge

## Customization Tips

1. **Add more sections**: Copy existing section structure and customize
2. **Change fonts**: Update the `font-family` in `styles.css`
3. **Add animations**: Use the existing animation structure as a template
4. **Add a blog**: Create a new section following the existing pattern

## Need Help?

- Make sure all files are in the same directory
- Check browser console (F12) for any errors
- Ensure image paths are correct if images don't load

Enjoy your new portfolio website!
