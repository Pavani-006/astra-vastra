# Deploy Frontend (Astra-Vastra) to Vercel - Step-by-Step Guide

## 🎯 What You're Deploying

You'll deploy the **Astra-Vastra** React frontend to Vercel, which is already configured to communicate with your Render backend API at: `https://astra-vastra.onrender.com`

---

## 📋 Prerequisites

- ✅ GitHub account with your repository pushed
- ✅ Vercel account (create at https://vercel.com)
- ✅ Backend API deployed on Render
- ✅ Frontend code with API URL configured

---

## 🔧 Step 1: Prepare Your Frontend Code

### 1.1 Verify Environment Variables Are Set

Check that your frontend has these files:

**`frontend/astra-vastra/.env.production`:**
```
VITE_API_URL=https://astra-vastra.onrender.com
```

**`frontend/astra-vastra/.env.development`:**
```
VITE_API_URL=http://localhost:3000
```

✅ Already configured! These files have been created.

### 1.2 Verify Build Configuration

Your `frontend/astra-vastra/vite.config.ts` should have:
- Output directory: `dist/public`
- Base path configured from environment variables
- React plugin enabled

✅ Already configured!

---

## 🚀 Step 2: Create a Vercel Account

1. Go to https://vercel.com
2. Click **Sign Up**
3. Choose **GitHub** to sign up with your GitHub account
4. Authorize Vercel to access your repositories
5. Complete account setup

---

## 🛠️ Step 3: Deploy on Vercel

### Option A: Deploy from Vercel Dashboard (Recommended)

#### 3.1 Import Your Project

1. Go to https://vercel.com/dashboard
2. Click **Add New** → **Project**
3. Click **Import Git Repository**
4. Select your GitHub account
5. Find and select `Design-Showcase` repository (or search for it)
6. Click **Import**

#### 3.2 Configure Project Settings

On the **Configure Project** page:

| Setting | Value |
|---------|-------|
| **Framework Preset** | `Vite` |
| **Root Directory** | `frontend/astra-vastra` |
| **Build Command** | `pnpm install && pnpm run build` |
| **Output Directory** | `dist/public` |
| **Install Command** | `pnpm install` |

#### 3.3 Add Environment Variables

1. Scroll to **Environment Variables** section
2. Add the following variables:

```
VITE_API_URL = https://astra-vastra.onrender.com
```

3. These variables apply to: **Production** (and optionally Preview/Development)
4. Click **Deploy**

#### 3.4 Wait for Deployment

Vercel will:
- Clone your repository
- Run `pnpm install`
- Run `pnpm run build`
- Deploy to a live URL

You'll see a preview URL like: `https://design-showcase-XXXXX.vercel.app`

---

## ✅ Step 4: Verify Your Deployment

### 4.1 Check Deployment Status

1. Go to your Vercel project dashboard
2. Check the **Deployments** tab
3. Look for a green checkmark next to the latest deployment

### 4.2 Test Your Frontend

1. Click the deployment URL
2. Navigate through the application:
   - ✅ HOME page loads
   - ✅ Navigation menu works
   - ✅ Designs display
   - ✅ Click design for details
   - ✅ ADD DESIGN page works
   - ✅ Other pages load

### 4.3 Test API Connection

Try these actions (they'll call your Render backend):
- Add a new design (if API routes are implemented)
- Fetch design data (if API routes are implemented)
- Check browser console for any API errors

---

## 🔗 Step 5: Connect Domain (Optional)

### 5.1 Using Vercel Domain

Your app gets a free Vercel subdomain automatically:
```
https://your-project-name.vercel.app
```

### 5.2 Using Custom Domain

To use your own domain:

1. Go to your Vercel project **Settings**
2. Click **Domains**
3. Enter your domain name
4. Follow DNS configuration instructions
5. Point your domain's DNS to Vercel

---

## 🔄 Step 6: Enable Auto-Deploy

Vercel automatically re-deploys when you push to GitHub:

```bash
# Make changes locally
git add .
git commit -m "Update frontend"
git push origin main

# Vercel will automatically redeploy within seconds
```

---

## 📊 Important Notes

### ✅ What Works on Vercel Free Tier
- Unlimited deployments
- Automatic SSL/HTTPS
- Edge network globally distributed
- Automatic previews for pull requests
- Up to 100GB bandwidth/month
- Serverless functions support

### ❌ Limitations
- Maximum build time: 45 seconds (may need to optimize for large projects)
- Only one concurrent build
- No paid tier needed for basic static/SPA sites

---

## 🐛 Troubleshooting

### Issue: Build fails with "pnpm not found"

**Solution 1:** Ensure pnpm is available. Update your build command:
```
npm install -g pnpm@latest && pnpm install && pnpm run build
```

**Solution 2:** In Vercel Project Settings → General → Node.js Version, set to `22.x` or later

### Issue: API calls fail with 404

**Solution:** Verify the environment variable is set:
1. Go to Vercel Project Settings → Environment Variables
2. Confirm `VITE_API_URL=https://astra-vastra.onrender.com`
3. Redeploy the project

### Issue: CORS errors when calling backend

**Solution:** Update your Render backend CORS configuration:

**File:** `backend/api-server/src/app.ts`
```typescript
app.use(cors({
  origin: ["https://your-vercel-domain.vercel.app"],
  credentials: true,
}));
```

### Issue: Build times out

**Solution:** 
1. Check if there are unnecessary dependencies
2. Optimize imports
3. Consider splitting large bundles
4. Increase build timeout in Vercel settings if possible

---

## 📱 Deployment Checklist

- ✅ GitHub repository up to date
- ✅ Environment variables configured
- ✅ Frontend code ready in `frontend/astra-vastra`
- ✅ Vercel account created
- ✅ GitHub connected to Vercel
- ✅ Project imported to Vercel
- ✅ Build settings configured correctly
- ✅ Environment variables added to Vercel
- ✅ Deployment successful
- ✅ Frontend accessible and working
- ✅ API calls reaching Render backend

---

## 🎉 Success!

Your frontend is now live on Vercel! 

**Frontend URL:** `https://your-project-name.vercel.app`  
**Backend URL:** `https://astra-vastra.onrender.com`

---

## 📚 Additional Resources

- [Vercel Docs](https://vercel.com/docs)
- [Vite on Vercel](https://vercel.com/docs/frameworks/vite)
- [Environment Variables](https://vercel.com/docs/concepts/projects/environment-variables)
- [Custom Domains](https://vercel.com/docs/concepts/projects/domains)
- [Deploying Multiple Apps](https://vercel.com/docs/concepts/monorepos)

