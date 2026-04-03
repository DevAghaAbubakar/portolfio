# 🎨 Customization Template

## Personal Information to Replace

Use this as a checklist to update all your personal information across the portfolio.

### 1. Basic Info
- [ ] Name: `Agha Abubakr` → Your Name
- [ ] Title: `Full Stack Developer` → Your Title
- [ ] Email: Update in Contact.jsx
- [ ] Phone: Update in Contact.jsx if needed
- [ ] Location: `San Francisco, CA` → Your Location

### 2. Bio & About
- [ ] Short tagline in Hero: "Building powerful web experiences from front to back"
- [ ] About section bio - Replace with your background
- [ ] Years of experience: "3+" → Your experience
- [ ] Number of projects: "25+" → Your count
- [ ] Profile image/initials - Replace "AA" with your initials

### 3. Social Links Priority

**Must Update:**
1. GitHub: `https://github.com/DevAghaAbubakar/`
   - Location: Navbar.jsx, Footer.jsx, Contact.jsx, Projects.jsx

2. LinkedIn (if you have one)
   - Location: Contact.jsx social links

3. Twitter/X (if you have one)
   - Location: Contact.jsx social links

### 4. Skills and Proficiency

Edit `src/components/Skills.jsx`:

**Frontend Section:**
- [ ] Update skills and set proficiency 0-100
- [ ] Add/remove skills as needed

**Backend Section:**
- [ ] Update based on your tech stack
- [ ] Adjust proficiency levels

**Database Section:**
- [ ] List your databases
- [ ] Set appropriate levels

**Tools Section:**
- [ ] Update tools and platforms you use

### 5. Projects Section

Edit `src/components/Projects.jsx` - Update all 6 projects:

For each project, provide:
- [ ] Project title
- [ ] Description (2-3 sentences)
- [ ] Technology tags (3-4)
- [ ] GitHub link
- [ ] Live demo link

**Template:**
```javascript
{
  id: 1,
  title: 'Your Project Name',
  description: 'Brief description of what it does and the impact',
  tags: ['Tech1', 'Tech2', 'Tech3', 'Tech4'],
  github: 'https://github.com/your-username/repo-name',
  live: 'https://your-live-project.com',
}
```

### 6. Experience Timeline

Edit `src/components/Experience.jsx` - Update timeline entries:

**For work experience:**
```javascript
{
  id: 1,
  type: 'work',
  period: 'YYYY - YYYY',
  title: 'Job Title',
  company: 'Company Name',
  description: 'What you accomplished...',
}
```

**For education:**
```javascript
{
  id: 2,
  type: 'education',
  period: 'YYYY - YYYY',
  title: 'Degree/Certification',
  company: 'Institution Name',
  description: 'What you learned...',
}
```

### 7. Contact Information

Edit `src/components/Contact.jsx`:

**Contact Info Array:**
- [ ] Update email address
- [ ] Update phone number
- [ ] Update location
- [ ] Update all href links

**Social Links Array:**
- [ ] GitHub URL
- [ ] LinkedIn URL
- [ ] Twitter/X URL

### 8. Footer Navigation

Edit `src/components/Footer.jsx`:

- [ ] Update copyright year (auto-updates)
- [ ] Update social media links
- [ ] Verify all navigation links work

---

## 🎨 Design Customization

### Color Scheme Changes

Edit `src/index.css` - CSS Variables Section:

```css
:root {
  --bg-primary: #0a0a0a;              /* Dark background */
  --bg-secondary: #1a1a1a;            /* Slightly lighter */
  --bg-tertiary: #2a2a2a;             /* Even lighter */
  
  --accent-cyan: #00f5ff;             /* Primary accent */
  --accent-purple: #8b5eff;           /* Secondary accent */
  
  --text-primary: #ffffff;            /* Main text */
  --text-secondary: #b0b0b0;          /* Secondary text */
  
  --border-color: rgba(0, 245, 255, 0.1);
  --glassmorphism: rgba(255, 255, 255, 0.05);
}
```

**Popular Color Schemes:**

**Blue Theme:**
```
--accent-cyan: #00d4ff;
--accent-purple: #0099ff;
```

**Green Theme:**
```
--accent-cyan: #00ff88;
--accent-purple: #00cc66;
```

**Red Theme:**
```
--accent-cyan: #ff0080;
--accent-purple: #ff3366;
```

**Yellow Theme:**
```
--accent-cyan: #ffff00;
--accent-purple: #ffaa00;
```

### Typography Changes

Edit `src/index.css` to change fonts:

**Alternative Google Fonts:**
- Headings: Playfair Display, Montserrat, Operator Mono
- Body: Roboto, Open Sans, Source Sans Pro

Update the import at the top:
```css
@import url('https://fonts.googleapis.com/css2?family=YourFont:wght@400;600;700&display=swap');
```

Then update the font-family:
```css
body {
  font-family: 'YourFont', sans-serif;
}
```

---

## 📸 Adding Images

### Profile Picture
1. Add image to `src/assets/profile.jpg`
2. In `About.jsx`, modify the profile placeholder to use an img tag:

```javascript
<img src="/src/assets/profile.jpg" alt="Profile" />
```

### Project Screenshots (Optional)
1. Add screenshots to `src/assets/projects/`
2. Add to project objects in `Projects.jsx`:

```javascript
{
  id: 1,
  title: 'Project Name',
  image: '/src/assets/projects/project1.jpg',  // Add this
  // ... rest of project
}
```

---

## 🔗 Important Files to Update

### Critical (MUST UPDATE)
- ✅ `src/components/Navbar.jsx` - Logo & social links
- ✅ `src/components/Hero.jsx` - Name, title, tagline
- ✅ `src/components/Projects.jsx` - All 6 projects
- ✅ `src/components/Contact.jsx` - Email, phone, social links
- ✅ `src/components/Footer.jsx` - Social links

### Important (SHOULD UPDATE)
- 📝 `src/components/About.jsx` - Bio and facts
- 📝 `src/components/Skills.jsx` - Skills list
- 📝 `src/components/Experience.jsx` - Timeline entries

### Optional (NICE TO HAVE)
- 🎨 `src/index.css` - Colors and fonts
- 🎨 Component CSS files - Spacing and sizing

---

## ✅ Validation Checklist

Before deploying, verify:

- [ ] Name is updated everywhere
- [ ] GitHub links work
- [ ] Email is correct
- [ ] All skills are filled in
- [ ] All 6 projects have content
- [ ] Timeline entries are recent
- [ ] Contact form is configured
- [ ] Colors look good
- [ ] Mobile navigation works
- [ ] All links are clickable
- [ ] No console errors (F12)

---

## 🚀 Next Steps

1. **Fill in your content** using this template
2. **Test everything locally** with `npm run dev`
3. **Build for production** with `npm run build`
4. **Deploy** to Vercel, Netlify, or your hosting

---

**Questions? Check the main README.md for more details!**
