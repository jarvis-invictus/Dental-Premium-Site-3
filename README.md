# Dental-Premium-Site-3

This repository contains the premium Dental template site (Lumora Dental). The site is a fully static multi-page website built with HTML, vanilla CSS, vanilla JS, GSAP, jQuery, and Webflow IX2 animations.

## Key Features
- **No Build Step:** This is a purely static site. No Node.js, `npm install`, or bundlers (Vite, Webpack, etc.) are needed.
- **GSAP & Webflow Animations:** Smooth scroll animations and reveal effects.
- **Image Guard:** A built-in image guard script replaces any broken images with an on-brand gradient card seamlessly.
- **Responsive & Modern Design:** Designed for premium dental services.

## How to Run Locally

You can run this site locally using any simple HTTP server. Since it's purely static, even `file://` protocol works for most things, but using a local server is recommended to ensure all resources load correctly.

**Using Python (Recommended):**
```bash
python3 -m http.server 8123 --bind 127.0.0.1
```
Then visit: `http://127.0.0.1:8123`

## How to Create New Color Variants

The styling is governed by CSS variables defined in `assets/css/lumora.css`. Creating a new color variant is as simple as overriding these CSS variables.

### 1. Identify the Target CSS File
All color themes are driven by custom properties (variables) in `assets/css/lumora.css`.

### 2. Update the Primary Colors
Open `assets/css/lumora.css` and find the `:root` block. Modify the `--primary-*` variables to your desired brand colors.

```css
:root {
  /* Example of updating to a Purple/Violet Variant */
  --primary-base: #5a32fa; /* Main Brand Color */
  --primary-hover: #4b26e0; /* Darker shade for hovers */
  --primary-light: #ece8ff; /* Very light tint for backgrounds */
  --primary-text: #2d187a; /* Dark shade for text */
}
```

### 3. Folder-Based Variants
If you want to keep multiple variants in the same project (like the existing `variant-blue/`), simply:
1. Duplicate the root `index.html` (and other pages if necessary) into a new folder, e.g., `variant-purple/`.
2. Ensure the CSS and JS links correctly point to the `../assets/` directory.
3. Either link a new CSS file (`variant-purple.css`) overriding the `:root` variables, or update inline `<style>` tags in the HTML `<head>` for that specific variant.

## Deployment Instructions

Since this is a static site, deployment is instant and requires no build configurations.

### Option A: GitHub Pages
1. Push this code to a GitHub repository.
2. Go to **Settings > Pages**.
3. Under **Source**, select **Deploy from a branch**.
4. Choose the `main` branch and `/ (root)` folder.
5. Save. Your site will be live in ~1 minute.

### Option B: Netlify
Simply drag and drop the `Dental-Premium-Site-3` folder into [Netlify Drop](https://app.netlify.com/drop). The site will be published immediately. No build command is required.

### Option C: Vercel
Run `npx vercel --prod` from the project directory. If asked for a framework, select **"Other"**. Leave the build command empty, and use `.` (root) for the output directory.

## Customizing Content
- **Text & Copy:** Edit the `.html` files directly.
- **Logos:** Replace `assets/img/lumora-logo.svg` and `assets/img/lumora-logo-dark.svg`.
- **Contact Info & Links:** Find and replace the placeholder booking links (e.g., Calendly URLs) and phone numbers within the HTML.
