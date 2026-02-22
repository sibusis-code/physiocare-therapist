# Physiocare - Professional Physiotherapy Services

A modern, professional website for Physiocare physiotherapy services in Pretoria.

## 🚀 Live Demo

Once deployed, your site will be available at:
`https://sibusis-code.github.io/physiocare-therapist/`

## 📋 Deployment Instructions

### Automatic Deployment (GitHub Pages)

This repository is configured to automatically deploy to GitHub Pages when you push to the main branch.

**To enable GitHub Pages:**

1. Go to your repository on GitHub: https://github.com/sibusis-code/physiocare-therapist
2. Click on **Settings** (top menu)
3. In the left sidebar, click on **Pages**
4. Under "Build and deployment":
   - Source: Select **GitHub Actions**
5. The workflow will automatically deploy your site

Your site will be live at: `https://sibusis-code.github.io/physiocare-therapist/`

### Manual Deployment

If you prefer manual deployment or want to use a different hosting service:

#### Option 1: Netlify
1. Sign up at [Netlify](https://www.netlify.com/)
2. Click "Add new site" → "Import an existing project"
3. Connect to your GitHub repository
4. Deploy settings: Leave default (static site)
5. Click "Deploy site"

#### Option 2: Vercel
1. Sign up at [Vercel](https://vercel.com/)
2. Click "New Project"
3. Import your GitHub repository
4. Click "Deploy"

#### Option 3: GitHub Pages (Manual)
```bash
# Push your changes
git add .
git commit -m "Update site"
git push origin main
```

## 🛠️ Local Development

Simply open `index.html` in your browser to view the site locally.

## 📁 Project Structure

```
physiocare-therapist/
├── .github/
│   └── workflows/
│       └── deploy.yml       # GitHub Actions deployment workflow
├── index.html               # Main website file
└── README.md               # This file
```

## ✨ Features

- Professional physiotherapy service showcase
- Responsive design
- Modern UI/UX
- Contact information
- Service descriptions

## 📝 License

All rights reserved - Physiocare Physiotherapy Services

---

**Need help?** Open an issue or contact the development team.
