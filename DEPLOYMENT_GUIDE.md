# Portfolio Deployment Guide

This guide will help you deploy your React Router v7 portfolio to your Namecheap domain and GitHub Pages.

## Overview

Your portfolio is built with React Router v7, which requires server-side rendering (SSR). Since GitHub Pages only supports static sites, we'll use **two deployment approaches**:

1. **GitHub Pages** (for repository showcase)
2. **Vercel/Netlify** (recommended for custom domain with SSR support)

---

## Option 1: Deploy to Vercel (Recommended for Custom Domain)

Vercel provides excellent support for React Router v7 and custom domains.

### Step 1: Push to GitHub

```bash
# Initialize git if not already done
git init

# Add all files
git add .

# Commit
git commit -m "Initial portfolio commit"

# Create a new repository on GitHub (https://github.com/new)
# Then add remote and push
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git branch -M main
git push -u origin main
```

### Step 2: Deploy to Vercel

1. Go to [vercel.com](https://vercel.com) and sign in with GitHub
2. Click **"Add New Project"**
3. Import your GitHub repository
4. Vercel will auto-detect React Router settings:
   - **Framework Preset**: React Router
   - **Build Command**: `npm run build`
   - **Output Directory**: `build/client`
   - **Install Command**: `npm install`
5. Click **"Deploy"**

### Step 3: Connect Your Namecheap Domain

#### On Vercel:
1. Go to your project **Settings > Domains**
2. Add your custom domain (e.g., `yourdomain.com`)
3. Vercel will provide DNS records

#### On Namecheap:
1. Log in to [Namecheap](https://www.namecheap.com)
2. Go to **Domain List** → Select your domain → **Manage**
3. Go to **Advanced DNS** tab
4. Add these records:

   **A Record:**
   ```
   Type: A Record
   Host: @
   Value: 76.76.21.21
   TTL: Automatic
   ```

   **CNAME Record:**
   ```
   Type: CNAME Record
   Host: www
   Value: cname.vercel-dns.com
   TTL: Automatic
   ```

5. Save changes (DNS propagation takes 1-48 hours, usually ~30 minutes)

---

## Option 2: Deploy to Netlify (Alternative)

### Step 1: Push to GitHub
(Same as Vercel Step 1 above)

### Step 2: Deploy to Netlify

1. Go to [netlify.com](https://netlify.com) and sign in with GitHub
2. Click **"Add new site" > Import an existing project**
3. Select your GitHub repository
4. Configure build settings:
   - **Build command**: `npm run build`
   - **Publish directory**: `build/client`
   - **Functions directory**: Leave empty
5. Click **"Deploy site"**

### Step 3: Connect Your Domain

#### On Netlify:
1. Go to **Site settings > Domain management**
2. Click **"Add custom domain"**
3. Enter your domain (e.g., `yourdomain.com`)
4. Netlify will provide DNS records

#### On Namecheap:
1. Follow same DNS setup as Vercel, but use Netlify's provided values
2. Typical setup:
   ```
   Type: A Record
   Host: @
   Value: 75.2.60.5
   TTL: Automatic
   
   Type: CNAME Record
   Host: www
   Value: YOUR_SITE.netlify.app
   TTL: Automatic
   ```

---

## Option 3: GitHub Pages (Static Export - Limited)

**⚠️ Warning**: React Router v7 uses SSR by default. GitHub Pages only supports static sites. You'll need to configure static mode.

### Step 1: Configure for Static Export

Add to `react-router.config.ts`:

```typescript
import type { Config } from "@react-router/dev/config";

export default {
  ssr: false, // Disable SSR for GitHub Pages
} satisfies Config;
```

### Step 2: Add GitHub Pages Deployment

Install GitHub Pages package:
```bash
npm install --save-dev gh-pages
```

Update `package.json`:
```json
{
  "scripts": {
    "predeploy": "npm run build",
    "deploy": "gh-pages -d build/client"
  },
  "homepage": "https://YOUR_USERNAME.github.io/YOUR_REPO_NAME"
}
```

### Step 3: Deploy

```bash
# Build and deploy
npm run deploy
```

### Step 4: Configure GitHub Repository

1. Go to your GitHub repository
2. **Settings > Pages**
3. Source: Deploy from a branch
4. Branch: `gh-pages` → `/root`
5. Save

### Step 5: Custom Domain on GitHub Pages

1. In repository **Settings > Pages**
2. Add your custom domain in **Custom domain** field
3. Check **Enforce HTTPS**

4. On Namecheap DNS:
   ```
   Type: A Record
   Host: @
   Value: 185.199.108.153
   
   Type: A Record
   Host: @
   Value: 185.199.109.153
   
   Type: A Record
   Host: @
   Value: 185.199.110.153
   
   Type: A Record
   Host: @
   Value: 185.199.111.153
   
   Type: CNAME Record
   Host: www
   Value: YOUR_USERNAME.github.io
   ```

---

## Recommended Workflow

**Best Practice: Vercel + GitHub**

1. **GitHub**: Store and version control your code
2. **Vercel**: Host and serve your portfolio with SSR
3. **Namecheap**: Point your custom domain to Vercel

### Why Vercel?
- ✅ Full React Router v7 SSR support
- ✅ Automatic deployments on git push
- ✅ Easy custom domain setup
- ✅ Free SSL certificates
- ✅ CDN and edge network
- ✅ Zero configuration needed

---

## Post-Deployment Checklist

After deployment, verify:

- [ ] Homepage loads at `/`
- [ ] Projects page loads at `/projects`
- [ ] Navigation works correctly
- [ ] Project links open in new tabs
- [ ] Resume PDF is accessible
- [ ] All animations work smoothly
- [ ] Mobile responsive design works
- [ ] SSL certificate is active (https://)

---

## Updating Your Portfolio

### With Vercel/Netlify (Auto-deploy):
```bash
git add .
git commit -m "Update portfolio"
git push
# Automatically deploys!
```

### With GitHub Pages:
```bash
npm run deploy
```

---

## Environment Variables

If you add any environment variables later:

**Vercel**: Settings > Environment Variables
**Netlify**: Site settings > Environment variables
**GitHub Pages**: Use repository Secrets

---

## Troubleshooting

### DNS Not Propagating
- Wait 24-48 hours
- Check with: `nslookup yourdomain.com`
- Clear browser cache

### Build Errors on Deployment
- Check build logs in Vercel/Netlify dashboard
- Ensure all dependencies are in `package.json`
- Verify Node.js version matches (20.x recommended)

### 404 Errors on Routes
- **Vercel/Netlify**: Should auto-configure (check `vercel.json` or `netlify.toml`)
- **GitHub Pages**: Add `404.html` that redirects to `index.html`

---

## Support Resources

- [React Router Deployment Docs](https://reactrouter.com/start/deployment)
- [Vercel Documentation](https://vercel.com/docs)
- [Netlify Documentation](https://docs.netlify.com)
- [Namecheap DNS Guide](https://www.namecheap.com/support/knowledgebase/article.aspx/319/2237/how-can-i-set-up-an-a-address-record-for-my-domain/)

---

**Good luck with your deployment! 🚀**
