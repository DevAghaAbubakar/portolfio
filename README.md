# Modern Portfolio Website - Agha Abubakr

A stunning, modern personal portfolio website showcasing a Full Stack Developer's skills, projects, and experience. Built with React, Vite, and Framer Motion, featuring a dark theme with cyan accents, smooth animations, and fully responsive design.

## 🌟 Features

### ✨ Design & UX
- **Dark Theme**: Sleek `#0a0a0a` background with vibrant cyan (`#00f5ff`) accents
- **Glassmorphism**: Modern glass-effect cards with backdrop blur
- **Smooth Animations**: Framer Motion-powered animations and transitions
- **Fully Responsive**: Mobile, tablet, and desktop optimized
- **Sticky Navbar**: Active section highlighting with smooth scrolling

### 📱 Sections Included

1. **Navbar** - Fixed navigation with smooth active section highlighting, mobile-responsive hamburger menu
2. **Hero** - Full-screen intro with animated gradient orbs, engaging CTA buttons
3. **About** - Bio section with profile placeholder, key facts cards (Experience, Projects, Technologies)
4. **Skills** - 4 categories (Frontend, Backend, Database, Tools) with animated progress bars
5. **Projects** - Grid of 6 professional projects with tech tags, GitHub and live demo links
6. **Experience** - Vertical timeline with work experience and education highlights
7. **Contact** - Contact form, contact information, and social media links
8. **Footer** - Quick links, social links, and copyright information

## 🛠 Tech Stack

- **Frontend Framework**: React 19.2.4 (Functional Components + Hooks)
- **Build Tool**: Vite 8.0.1
- **Styling**: Modern CSS3 with CSS Modules
- **Animations**: Framer Motion
- **Icons**: React Icons
- **Typography**: Google Fonts (Inter & Poppins)
- **Package Manager**: npm

## 📋 Installed Dependencies

```json
{
  "dependencies": {
    "react": "^19.2.4",
    "react-dom": "^19.2.4",
    "framer-motion": "^10.x.x",
    "react-icons": "^4.x.x"
  }
}
```

## 🚀 Getting Started

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn

### Installation

```bash
# Navigate to the project directory
cd d:/androoid/my-app

# Install dependencies
npm install

# Start the development server
npm run dev
```

The application will open at `http://localhost:5174` (or the next available port).

### Build for Production

```bash
# Build the optimized production bundle
npm run build

# Preview the production build locally
npm run preview
```

## 📁 Project Structure

```
src/
├── components/
│   ├── Navbar.jsx          # Navigation bar with active section highlighting
│   ├── Navbar.css
│   ├── Hero.jsx            # Full-screen hero section
│   ├── Hero.css
│   ├── About.jsx           # About me section with facts
│   ├── About.css
│   ├── Skills.jsx          # Skills with animated progress bars
│   ├── Skills.css
│   ├── Projects.jsx        # Project grid showcase
│   ├── Projects.css
│   ├── Experience.jsx      # Timeline of experience & education
│   ├── Experience.css
│   ├── Contact.jsx         # Contact form & social links
│   ├── Contact.css
│   ├── Footer.jsx          # Footer with links
│   └── Footer.css
├── App.jsx                 # Main app component
├── App.css                 # App wrapper styles
├── index.css               # Global styles & CSS variables
├── main.jsx                # React DOM entry point
└── assets/                 # Static assets

```

## 🎨 Customization Guide

### Update Personal Information

Edit the content in each component file to personalize the portfolio:

- **Navbar**: Update logo and social links in [Navbar.jsx](src/components/Navbar.jsx)
- **Hero**: Change name, title, and tagline in [Hero.jsx](src/components/Hero.jsx)
- **About**: Update bio and facts in [About.jsx](src/components/About.jsx)
- **Skills**: Modify skill categories and proficiency levels in [Skills.jsx](src/components/Skills.jsx)
- **Projects**: Update project details and links in [Projects.jsx](src/components/Projects.jsx)
- **Experience**: Edit timeline entries in [Experience.jsx](src/components/Experience.jsx)
- **Contact**: Update contact information and social links in [Contact.jsx](src/components/Contact.jsx)
- **Footer**: Modify footer links and copyright in [Footer.jsx](src/components/Footer.jsx)

### Color Scheme

Global CSS variables defined in [index.css](src/index.css):

```css
:root {
  --bg-primary: #0a0a0a;           /* Main background */
  --bg-secondary: #1a1a1a;         /* Secondary background */
  --accent-cyan: #00f5ff;          /* Primary accent */
  --accent-purple: #8b5eff;        /* Secondary accent */
  --text-primary: #ffffff;         /* Main text */
  --text-secondary: #b0b0b0;       /* Secondary text */
}
```

To change colors, modify these variables in `index.css`.

### Typography

- **Headings**: [Poppins](https://fonts.google.com/specimen/Poppins) - Modern, geometric
- **Body**: [Inter](https://fonts.google.com/specimen/Inter) - Clean, readable

Fonts are imported from Google Fonts in `index.css`.

## 🎭 Animation Details

- **Page loader animations**: Staggered fade-in with Framer Motion
- **Hover effects**: Glassmorphism cards lift on hover
- **Scroll-triggered**: Sections animate in when scrolled into view
- **Active navigation**: Smooth underline animation
- **Floating elements**: Continuous gentle animations in Hero section

## 📱 Responsive Breakpoints

- **Desktop**: Full layout with multi-column grids
- **Tablet** (max-width: 1024px): Adjusted spacing and 2-column grids
- **Mobile** (max-width: 768px): Single-column layout, hamburger menu for navigation

All components are fully responsive and tested across breakpoints.

## 🌐 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 📊 Contact Form Setup

The contact form in the Contact component currently logs to the console. To enable email functionality:

1. Integrate with a backend service (Node.js, Express) or
2. Use a third-party service like:
   - [Formspree](https://formspree.io/)
   - [EmailJS](https://www.emailjs.com/)
   - [SendGrid](https://sendgrid.com/)

Update the `handleSubmit` function in [Contact.jsx](src/components/Contact.jsx) with your chosen service.

## 📝 License

This portfolio template is free to use and customize for personal and commercial projects.

## 🤝 Credits

- Built with [React](https://react.dev)
- Powered by [Vite](https://vite.dev)
- Animations by [Framer Motion](https://www.framer.com/motion/)
- Icons from [React Icons](https://react-icons.github.io/react-icons/)
- Fonts from [Google Fonts](https://fonts.google.com/)

## 📧 Get In Touch

**Name**: Agha Abubakr  
**Title**: Full Stack Developer  
**GitHub**: [GitHub Profile](https://github.com/DevAghaAbubakar/)

---

Made with ♥ using React + Vite
