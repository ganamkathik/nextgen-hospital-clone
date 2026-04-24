# NextGen Hospitals Website Clone

A beautiful, responsive static HTML clone of the NextGen Hospitals homepage, customized with hospital-specific branding and content.

## Features

- **Fully responsive design** - Mobile-first approach with Tailwind CSS
- **Modern UI components** - Cards, buttons, navigation, hero section
- **Interactive mobile menu** - Toggle navigation for small screens
- **Hospital-specific branding** - Uses NextGen Hospitals name and Hyderabad location context
- **Contact form** - Ready for Netlify Forms (static hosting friendly)
- **Fast loading** - No build step, just HTML/CSS/JS
- **Clean code** - Semantic HTML, Tailwind utility classes, custom CSS

## File Structure

```
nextgen-hospital-clone/
├── index.html          # Main HTML file
├── styles.css          # Custom CSS styles
├── script.js           # JavaScript for interactivity (mobile menu toggle)
├── serve.py            # Local development server
└── README.md           # This file
```

## How to Use

### Local Development

1. **Open directly**: Simply open `index.html` in any modern web browser.
2. **Local server**: For proper form testing and to avoid CORS issues, run the included server:
   ```bash
   cd /mnt/d/obsidian/aadyant/03-Projects/nextgen-hospital-clone
   python3 serve.py
   ```
   Then visit `http://localhost:8000` in your browser.

### Deployment

This site is ready for free static hosting:

#### Netlify (Recommended for Forms)
1. Push this folder to a Git repository (GitHub, GitLab, Bitbucket)
2. Connect the repo to Netlify
3. Netlify will automatically detect the static site and enable form handling
4. The contact form will work out-of-the-box with Netlify Forms

#### Vercel
1. Push to GitHub
2. Import project on Vercel
3. Note: Vercel doesn't have built-in form handling, but you can use third-party services like Formspree or EmailJS

#### GitHub Pages
1. Push to GitHub repository
2. Enable GitHub Pages in repository settings
3. Note: Forms won't work without a backend, but you can use Formspree or similar

## Customization

### Colors
- **Primary**: `#A71930` (NextGen Red) - used in headers, buttons, accents
- **Secondary**: `#FAA713` (Yellow/Orange) - used for accent buttons

To change colors, edit `styles.css`:
- `.ngh-red` and `.ngh-red-bg` for primary color
- `.ngh-yellow` and `.ngh-yellow-hover` for secondary color

### Content
All text content is in `index.html`. Key sections to customize:
- Hero section headline and description
- "Need Care Now?" section
- Quick links section (Find a Doctor, Find a Location, Health Plans, Virtual Care)
- Featured services section
- CTA section
- Footer information
- Contact form fields

## Tech Stack

- **HTML5** - Semantic markup
- **Tailwind CSS v4** - Utility-first CSS framework (via CDN)
- **JavaScript** - Vanilla JS for mobile menu toggle and smooth scrolling
- **Google Fonts** - Inter font family

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Credits

Cloned and customized from the NextGen Hospitals Google Maps listing for educational/demonstration purposes.

## License

For demonstration use only.