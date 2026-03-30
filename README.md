# SP Digital LLC — Project Hub

A centralised portfolio for all SP Digital LLC projects: ideas, works in progress, and shipped apps.

## 🌐 Live Site

Hosted on **GitHub Pages** → `https://driver727-pixel.github.io/SP-Digital-LLC/`

## 📁 Structure

| File | Purpose |
|------|---------|
| `index.html` | Main portfolio page |
| `styles.css` | Dark-themed stylesheet |
| `projects.js` | Project data (edit to add permanent entries) |
| `app.js` | Rendering logic + password-protected admin panel |

## ✅ Current Projects

| Project | Status | URL |
|---------|--------|-----|
| SeePrice | Finished | https://seeprice.replit.app |
| Mad Food Loop | Finished | https://www.madfoodloop.com |
| CraftLingua | Finished | https://craftlingua.app |
| LibraryScout | Finished | https://libraryscout.info |

## ➕ Adding a New Project

**Via the UI (temporary — saved to browser localStorage):**
1. Click the **+** button in the bottom-right corner of the site.
2. Enter the admin password when prompted.
3. Fill in the project form and click **Save Project**.

**Permanently (recommended):**
Open `projects.js` and add a new entry to the `SP_PROJECTS` array following the existing format.

## 🔐 Admin Password

The admin password for the **+** button is `spdigital2024`.  
To change it, generate a SHA-256 hash of your new password and update `ADMIN_HASH` in `app.js`.
