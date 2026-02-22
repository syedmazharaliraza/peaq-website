# PEAQ - Physiotherapy & Wellness Website

A professional, single-page website with integrated CMS for easy content management.

## Features

✅ **Fully CMS-Driven**: All content manageable through Netlify CMS
✅ **SEO Optimized**: Meta tags, Open Graph, Schema.org structured data
✅ **Responsive Design**: Works on all devices
✅ **Professional Blue Theme**: Matches PEAQ logo colors
✅ **Free Hosting**: Deployed on Netlify
✅ **Easy Content Updates**: No coding required to update content

## Deployment Instructions

### Step 1: Create GitHub Repository

1. Go to [GitHub](https://github.com) and sign in
2. Click the **+** icon in the top right → **New repository**
3. Name it `peaq-website` (or any name you prefer)
4. Keep it **Public** (required for free Netlify CMS)
5. **DO NOT** initialize with README, .gitignore, or license
6. Click **Create repository**

### Step 2: Push Code to GitHub

In your terminal, run these commands:

```bash
# Add your GitHub repository as remote (replace USERNAME with your GitHub username)
git remote add origin https://github.com/USERNAME/peaq-website.git

# Push your code
git push -u origin main
```

### Step 3: Deploy to Netlify

1. Go to [Netlify](https://www.netlify.com/) and sign up/login (use GitHub account)
2. Click **Add new site** → **Import an existing project**
3. Choose **GitHub** and authorize Netlify
4. Select your `peaq-website` repository
5. Keep the default build settings (no build command needed)
6. Click **Deploy site**
7. Wait for deployment to complete (~1 minute)

### Step 4: Enable Netlify Identity (CMS Access)

1. In your Netlify site dashboard, go to **Site settings** → **Identity**
2. Click **Enable Identity**
3. Under **Registration preferences**, select **Invite only**
4. Under **External providers**, you can enable GitHub, Google, etc. (optional)
5. Under **Services** → **Git Gateway**, click **Enable Git Gateway**

### Step 5: Invite Your Friend to CMS

1. In Netlify dashboard, go to **Identity** tab
2. Click **Invite users**
3. Enter your friend's email address
4. They'll receive an invitation email
5. After accepting, they can access the CMS at: `https://your-site-name.netlify.app/admin/`

## Content Management

### Accessing the CMS

**CMS URL**: `https://your-site-name.netlify.app/admin/`

### What Can Be Managed

- **Hero Section**: Title, description, buttons, stats
- **Services**: Service cards with icons, titles, descriptions
- **About Us**: Company info and features
- **Our Approach**: 4-step process
- **CTA Section**: Call-to-action text and button
- **Contact Info**: Phone, email, hours, social media links

### How to Edit Content

1. Go to the CMS URL
2. Log in with your credentials
3. Select the section you want to edit
4. Make your changes
5. Click **Save** → **Publish**
6. Changes appear on the website within 1-2 minutes

## SEO Features

✅ Meta descriptions and keywords
✅ Open Graph tags for social sharing
✅ Twitter Card support
✅ Schema.org structured data for search engines
✅ Semantic HTML structure
✅ Mobile-friendly and fast loading
✅ Proper heading hierarchy

## Technical Stack

- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **CMS**: Netlify CMS (Git-based)
- **Hosting**: Netlify (Free tier)
- **Content**: JSON files
- **Version Control**: Git + GitHub

## Support

For issues or questions:
- Check [Netlify Documentation](https://docs.netlify.com/)
- Check [Netlify CMS Documentation](https://decapcms.org/docs/)

## License

© 2025 PEAQ. All rights reserved.
