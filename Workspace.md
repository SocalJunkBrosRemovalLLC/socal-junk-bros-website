# JunkBros Workspace – Deployment & Development Task Guide

**This document outlines the exact tasks required to deploy and maintain the SoCal Junk Bros website on a Cloudflare Pages (Free Plan) setup, using VS Code on Windows 11, GitHub, and Google Drive. It is designed as a practical, step‑by‑step workspace guide.**

---

## 1. Project Foundations

### 1.1 Tools You Will Use
- **VS Code** (main development environment)
- **GitHub** (stores website files, triggers Cloudflare deployments)
- **Cloudflare Pages** – Free Plan (hosting platform)
- **Google Drive** (asset storage, backups, client file sharing)
- **Local VPS servers** (Mission Control Dashboard later phase)

### 1.2 Project Constraints
- No paid Cloudflare add‑ons
- No paid email services
- No paid databases
- All hosting must remain on Cloudflare Free Plan
- All backend logic must be static or GitHub‑based
- Contact forms must store submissions in GitHub (XML/JSON)

---

## 2. Website Deployment Tasks

### 2.1 Prepare the Repository
- Create a new GitHub repository for the business website
- Name example: socal-junk-bros-website
- Add folders:
- - /public (final static site)
- - /assets (images, videos, icons)
- - /forms (XML submissions)
- - /templates (HTML structure references)
- Add README describing project structure

### 2.2 Add Initial Website Files
- Create the following pages:
- - `index.html`
- - `contact.html`
- - `about.html`
- - `services.html`
- - `testimonials.html`
- - `before-after.html`
- - `our-trucks.html`
- Copy footer structure from `index.html` (as required)
- Add placeholder content for each page
- Add navigation bar linking all pages

### 2.3 Connect GitHub to Cloudflare Pages
- Log into Cloudflare Dashboard
- Go to **Workers & Pages → Pages**
- Create new project → **Connect to Git**
- Select your GitHub repo
- Build settings:
- - Build command: *(leave empty)*
- - Output directory: `/public`
- Deploy

### 2.4 Connect Domain
- Domain: `socal-junk-bros.com`
- In Cloudflare Pages → Custom Domains:
- - Add `socal-junk-bros.com`
- - Add `www.socal-junk-bros.com`
- Cloudflare automatically creates DNS records

---

## 3. Development Workflow

### 3.1 Local Editing in VS Code
- Open the repo folder in VS Code
- Edit HTML/CSS files directly
- Use Live Server extension for preview
- Commit changes to GitHub to trigger deployment

### 3.2 Asset Management
- Store images/videos in:
- - `/assets/images`
  - `/assets/videos`
- Store backups in **Google Drive**

### 3.3 SEO Structure
- Each page must include:
- - `<title>` with city + service
  - `<meta name="description">`
  - `<link rel="canonical">`
  - OpenGraph tags
- Use filename pattern:
- - `{service}-{location}.html` when needed

---

## 4. Contact Form System (No Paid Services)

### 4.1 Form Submission Flow
- HTML form → POST → Cloudflare Worker → GitHub repo
- Store submissions as:
- - XML
  - JSON

### 4.2 Required Form Features
- Name
- Phone
- Email
- Message
- WhatsApp button
- QR code vCard - `Name, Phone, Email, Website` (vCard Contact save).

### 4.3 Dashboard Integration (Later Phase)
- Mission Control Dashboard will read submission files from GitHub
- Display them in a secure UI on local VPS

---

## 5. Page‑Specific Requirements

### 5.1 Before & After Page
- Blog‑style layout
- Images + YouTube embeds
- Grid layout similar to `gallery.html`

### 5.2 Our Trucks Page
- Structure similar to `copy-of-contact-trash-removal-furniture.html`
- Display equipment and vehicle images

### 5.3 About Page
- Use structure from `about-junk-removal-long-beach.html`
- Replace content with business‑specific text

---

## 6. Ongoing Maintenance Tasks
- Update images and videos regularly
- Add new testimonials
- Add new Before/After jobs
- Keep navigation consistent across all pages
- Validate HTML and links monthly
- Backup assets to Google Drive

---

## 7. Future Phase: Mission Control Dashboard

### 7.1 Requirements
- Hosted on local VPS (Intel NUC / Raspberry Pi 5)
- Built with Shadcn UI
- Reads form submissions from GitHub
- Displays:
- - Contact form entries
  - WhatsApp leads
  - QR code scans vCard in the Header, for quick grab contact.

### 7.2 Constraints
- Must run locally
- No paid cloud services
- Must work over VPN router (TP‑Link ER605)

--- 

## 8. Information Needed From You [CoPilotAI Chat Response]
- To finalize the deployment workflow, I need:
- GitHub repository name you want to use
- Whether you want a starter template generated for the HTML pages
- Whether you want the contact form Worker script included in this workspace
- Whether you want a color theme/style guide added to the workspace

**This workspace file will evolve as you build the site. Let me know what you want to tackle next.**

---

***Note*** GeminiAI generated vCard-QrCode-Generator.html file is available. Generate your Contact vCard. 
