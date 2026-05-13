/**
 * GitHub Repository Setup Guide
 * Instructions for uploading to GitHub and deployment
 */

# 📤 GitHub Setup and Deployment Guide

## Part 1: Upload to GitHub

### Step 1: Create GitHub Repository

1. Go to https://github.com/new
2. Create repository name: `resumatch`
3. Add description: "AI-Powered Resume Builder"
4. Choose "Public" (for portfolio) or "Private" (for personal use)
5. Do NOT initialize with README (we already have one)
6. Click "Create repository"

### Step 2: Initialize Git Locally

```bash
# From project root directory
git init
git add .
git commit -m "Initial commit: ResuMatch full-stack application"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/resumatch.git
git push -u origin main
```

### Step 3: Verify Upload

- Visit https://github.com/YOUR_USERNAME/resumatch
- Verify all files are uploaded
- Check that .gitignore is working (node_modules should be ignored)

## Part 2: Backend Deployment

### Deploy to Render

1. **Connect GitHub to Render**
   - Visit https://render.com
   - Sign up / Login with GitHub
   - Allow Render to access your repositories

2. **Create Web Service**
   - Click "New +"
   - Select "Web Service"
   - Connect your resumatch repository
   - Select resumatch-backend as the root directory

3. **Configure Service**
   ```
   Name: resumatch-api
   Environment: Node
   Build Command: npm install
   Start Command: npm start
   ```

4. **Add Environment Variables**
   - Click "Advanced" (or Environment)
   - Add each variable from your .env file:
     - MONGODB_ATLAS_URI
     - JWT_SECRET
     - JWT_EXPIRE
     - FRONTEND_URL (https://your-frontend-domain.com)
     - GOOGLE_CLIENT_ID
     - GOOGLE_CLIENT_SECRET
     - GOOGLE_CALLBACK_URL (https://resumatch-api.onrender.com/api/auth/google/callback)
     - etc.

5. **Deploy**
   - Click "Create Web Service"
   - Wait for build to complete
   - Note your API URL: https://resumatch-api.onrender.com

### Deploy to Railway.app (Alternative)

1. Visit https://railway.app
2. Connect GitHub
3. Create new project
4. Select GitHub repo
5. Add environment variables
6. Deploy

## Part 3: Frontend Deployment

### Deploy to Vercel (Recommended)

1. **Connect GitHub**
   - Visit https://vercel.com
   - Sign up / Login with GitHub
   - Click "New Project"
   - Select your resumatch repository

2. **Configure Project**
   ```
   Root Directory: resumatch-frontend
   Build Command: npm run build
   Output Directory: dist
   Install Command: npm install
   ```

3. **Add Environment Variables**
   - In project settings
   - Add Environment Variables tab
   - Add: `VITE_API_URL=https://resumatch-api.onrender.com/api`
   - Note: Keep VITE_API_URL for all environments or specific ones

4. **Deploy**
   - Click "Deploy"
   - Wait for build
   - Get your frontend URL: https://resumatch.vercel.app

### Deploy to Netlify (Alternative)

1. **Build Locally**
   ```bash
   cd resumatch-frontend
   npm run build
   ```

2. **Deploy**
   - Visit https://app.netlify.com
   - Login with GitHub
   - Click "New site from Git"
   - Select your repository
   - Configure:
     - Base directory: resumatch-frontend
     - Build command: npm run build
     - Publish directory: dist
   - Add environment variable: VITE_API_URL

3. **Deploy**
   - Click "Deploy site"

## Part 4: Configure Production URLs

### Update Backend .env (Production)

1. Go to Render/Railway dashboard
2. Update environment variables:
   ```
   FRONTEND_URL=https://resumatch.vercel.app
   NODE_ENV=production
   ```

### Update Frontend .env (Production)

In Vercel/Netlify dashboard:
```
VITE_API_URL=https://resumatch-api.onrender.com/api
VITE_APP_URL=https://resumatch.vercel.app
```

## Part 5: Database Setup

### Using MongoDB Atlas (Cloud)

1. Visit https://www.mongodb.com/cloud/atlas
2. Create account / Login
3. Create new cluster
4. Get connection string:
   - Click "Connect"
   - Choose "Drivers"
   - Copy connection string
5. Add to backend .env as `MONGODB_ATLAS_URI`

### Connection String Format
```
mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/resumatch?retryWrites=true&w=majority
```

## Part 6: Continuous Deployment

### Auto-Deploy on Push

Both Vercel and Render automatically:
- Watch your GitHub repository
- Deploy on every push to main branch
- Support preview deployments for pull requests

### Branch Protection

1. Go to GitHub Settings
2. Click "Branches"
3. Add rule for "main" branch
4. Require status checks before merge
5. This ensures code is tested before deployment

## Part 7: Domain Configuration

### Custom Domain Setup

1. **Purchase Domain**
   - Use Namecheap, GoDaddy, or Google Domains
   - Note: Total cost is usually $10-15/year

2. **Connect to Vercel**
   - Go to Vercel project settings
   - Domains tab
   - Add your domain
   - Update nameservers at domain registrar

3. **Connect to Render (Backend)**
   - Go to Render service settings
   - Custom domain
   - Add your API subdomain (api.yourdomain.com)

### SSL/HTTPS
- Vercel provides automatic SSL
- Render provides automatic SSL
- Both renew certificates automatically

## Part 8: Monitoring & Maintenance

### Vercel Analytics
- Dashboard shows deployment history
- Function performance
- Error tracking
- Real User Monitoring

### Render Analytics
- Logs tab for debugging
- Metrics tab for CPU/Memory/Network
- Events tab for deployment history

## Part 9: CI/CD with GitHub Actions (Optional)

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      
      - name: Install Node.js
        uses: actions/setup-node@v2
        with:
          node-version: '16'
      
      - name: Install and build frontend
        run: |
          cd resumatch-frontend
          npm install
          npm run build
      
      - name: Test backend
        run: |
          cd resumatch-backend
          npm install
          npm run test
```

## Part 10: Troubleshooting Deployments

### Backend Deploy Issues

**Build fails:**
- Check Node version matches
- Verify all dependencies in package.json
- Check environment variables are set

**Runtime errors:**
- Check logs in Render/Railway
- Verify database connection
- Check CORS configuration

### Frontend Deploy Issues

**Build fails:**
- Check API URL is correct
- Verify environment variables
- Clear node_modules and rebuild locally

**Runtime errors:**
- Check browser console for errors
- Verify API is accessible
- Check CORS headers from backend

## 📊 Deployment Checklist

- [ ] Code pushed to GitHub
- [ ] Backend deployed to Render/Railway
- [ ] Frontend deployed to Vercel/Netlify
- [ ] MongoDB Atlas connection configured
- [ ] Environment variables set on all platforms
- [ ] API URL updated in frontend
- [ ] Frontend URL updated in backend
- [ ] Google OAuth credentials configured
- [ ] Email service configured (if applicable)
- [ ] Cloudinary configured (if applicable)
- [ ] Custom domain connected (optional)
- [ ] SSL certificate verified
- [ ] Monitoring/alerts configured
- [ ] Backup strategy in place

## 📝 Post-Deployment

### Monitor Application

1. **Error Tracking**
   - Set up Sentry for error tracking
   - Add Sentry to both frontend and backend

2. **Uptime Monitoring**
   - Use Uptime Robot (free)
   - Monitor API and frontend URLs

3. **Performance**
   - Use Google Lighthouse
   - Monitor Core Web Vitals
   - Set up performance budgets

### Scaling (If Needed)

- Render: Upgrade instance size
- Vercel: Usage increases automatically
- Database: MongoDB Atlas auto-scaling

## 🔒 Security in Production

- [ ] Regenerate JWT_SECRET for production
- [ ] Use strong passwords
- [ ] Enable 2FA on GitHub
- [ ] Review IAM permissions
- [ ] Set up rate limiting
- [ ] Enable HTTPS everywhere
- [ ] Use environment secrets (never in code)
- [ ] Regular security audits

---

**Your ResuMatch application is now live! 🚀**

Visit:
- Frontend: https://resumatch.vercel.app
- Backend API: https://resumatch-api.onrender.com/api/health
