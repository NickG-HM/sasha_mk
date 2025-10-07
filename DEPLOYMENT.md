# 🚀 GitHub Pages Deployment Guide

This guide will help you deploy the Alexandra Nabieva Fitness landing page on GitHub Pages.

## ✅ Already Completed

✔️ Code pushed to: `https://github.com/NickG-HM/sasha_mk.git`  
✔️ Repository structure optimized for GitHub Pages  
✔️ Main HTML file renamed to `index.html`  
✔️ All image paths are relative and ready for deployment

## 📋 Steps to Enable GitHub Pages

### Step 1: Go to Repository Settings
1. Visit: https://github.com/NickG-HM/sasha_mk
2. Click on **Settings** tab (top right)

### Step 2: Navigate to Pages
1. In the left sidebar, scroll down and click **Pages**

### Step 3: Configure Source
1. Under **Source**, select **Deploy from a branch**
2. Under **Branch**, select:
   - Branch: **main**
   - Folder: **/ (root)**
3. Click **Save**

### Step 4: Wait for Deployment
- GitHub will automatically build and deploy your site
- This usually takes 1-2 minutes
- You'll see a message: "Your site is live at..."

## 🌐 Your Live Site URL

Once deployed, your site will be available at:

**https://nickg-hm.github.io/sasha_mk/**

## 🔧 Troubleshooting

### If images don't load:
- Check that all paths in `index.html` use relative paths (they do!)
- Make sure the `instagram_extracted/` folder is in the repository

### If the page doesn't update:
1. Go to **Actions** tab in GitHub
2. Wait for the deployment to complete (green checkmark)
3. Clear your browser cache
4. Try accessing the site in an incognito/private window

### If you see a 404 error:
- Make sure the repository is **public** (not private)
- Check that GitHub Pages is enabled in Settings
- Verify that `index.html` exists in the root directory

## 🎨 Customization

To make changes to the site:

1. **Edit locally**:
   ```bash
   cd /Users/elizavetaborisova/Desktop/TEMP_shopy
   # Edit index.html or other files
   ```

2. **Test locally**:
   ```bash
   python3 -m http.server 8080
   # Visit http://localhost:8080
   ```

3. **Push changes**:
   ```bash
   git add .
   git commit -m "Update landing page"
   git push origin main
   ```

4. **Wait** for GitHub to automatically redeploy (1-2 minutes)

## 📱 Features Ready for Production

✅ **Mobile Responsive** - Works on all devices  
✅ **Fast Loading** - Optimized images and code  
✅ **SEO Ready** - Proper HTML structure  
✅ **Cross-Browser** - Works on Chrome, Firefox, Safari, Edge  
✅ **Interactive** - Smooth animations and form validation  
✅ **Social Integration** - Direct Instagram link  

## 🎯 Next Steps After Deployment

1. **Share the link** with potential fitness class participants
2. **Test the registration form** to ensure it works as expected
3. **Monitor traffic** using GitHub's built-in analytics (if enabled)
4. **Consider adding**:
   - Google Analytics tracking
   - A custom domain (optional)
   - Email integration for the registration form
   - Payment processing for class bookings

## 💡 Pro Tips

- The site is **completely free** to host on GitHub Pages
- Updates are **automatic** - just push to the `main` branch
- You can add a **custom domain** in GitHub Pages settings
- Enable **HTTPS** (it's automatic with GitHub Pages!)

---

**Need help?** Contact the repository owner or check [GitHub Pages documentation](https://docs.github.com/en/pages).

**Ready to go live?** Just follow Steps 1-4 above! 🚀

