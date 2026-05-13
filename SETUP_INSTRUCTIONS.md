/**
 * SETUP_INSTRUCTIONS.md
 * Complete setup guide for beginners
 */

# 🚀 ResuMatch - Complete Setup Instructions

Welcome to ResuMatch! This guide will walk you through setting up the entire application from scratch.

## 📋 Prerequisites Check

Before starting, verify you have:

```bash
# Check Node.js is installed (v16 or higher)
node --version

# Check npm is installed
npm --version

# Check Git is installed
git --version
```

If any of these are missing, install them from:
- Node.js: https://nodejs.org
- Git: https://git-scm.com

## 🎯 Step-by-Step Setup

### Step 1: Clone or Extract Project

```bash
# If you have a GitHub repository
git clone https://github.com/yourusername/resumatch.git
cd resumatch

# Or if extracted from ZIP
cd resumatch
```

### Step 2: Backend Setup

```bash
# Navigate to backend folder
cd resumatch-backend

# Install all dependencies
npm install

# This will take 2-3 minutes and install all packages listed in package.json
```

#### Configure Backend

```bash
# Create environment file
cp .env.example .env

# Open .env file in your editor and fill in:
# 1. MongoDB connection string (see MongoDB setup below)
# 2. JWT_SECRET (use any random string)
# 3. FRONTEND_URL (keep as http://localhost:5173 for now)

# For Google OAuth:
# 1. Go to https://console.cloud.google.com
# 2. Create new project
# 3. Enable Google+ API
# 4. Create OAuth 2.0 credentials (Web application)
# 5. Copy Client ID and Client Secret to .env
```

#### Test Backend

```bash
# Start backend development server
npm run dev

# You should see:
# ✅ MongoDB Connected
# 🚀 ResuMatch Server running on port 5000
```

Keep terminal open. Open new terminal for frontend.

### Step 3: Frontend Setup

```bash
# In new terminal, navigate to frontend folder
cd resumatch-frontend

# Install all dependencies
npm install
```

#### Configure Frontend

```bash
# Create environment file
cp .env.example .env

# Open .env file and verify:
VITE_API_URL=http://localhost:5000/api
VITE_APP_NAME=ResuMatch
VITE_APP_URL=http://localhost:5173
```

#### Test Frontend

```bash
# Start frontend development server
npm run dev

# You should see:
# ➜  Local:   http://localhost:5173/
```

Open http://localhost:5173 in your browser. You should see the ResuMatch home page!

### Step 4: MongoDB Setup (Choose One)

#### Option A: Local MongoDB

**macOS:**
```bash
# Install MongoDB
brew install mongodb-community

# Start MongoDB
brew services start mongodb-community

# Verify it's running
mongosh
# (type 'exit' to quit)
```

**Windows:**
1. Download: https://www.mongodb.com/try/download/community
2. Run installer
3. Follow instructions
4. MongoDB will start automatically

**Linux (Ubuntu):**
```bash
# Install MongoDB
sudo apt-get install -y mongodb

# Start MongoDB
sudo systemctl start mongodb

# Verify
mongo --version
```

#### Option B: MongoDB Atlas (Cloud - Recommended for Production)

1. Visit https://www.mongodb.com/cloud/atlas
2. Sign up for free
3. Create new project
4. Create cluster (choose free tier)
5. Wait for cluster to initialize (5-10 minutes)
6. Click "Connect"
7. Choose "Drivers"
8. Copy connection string
9. Replace username and password
10. Add to backend `.env` as `MONGODB_ATLAS_URI`

Example:
```
mongodb+srv://myuser:mypassword@cluster0.xxxxx.mongodb.net/resumatch
```

### Step 5: Test API Connection

1. Open http://localhost:5173
2. Click "Sign Up"
3. Create test account
4. If successful, you're connected!

## 🎨 Basic Customization

### Change App Theme Colors

Edit `resumatch-frontend/tailwind.config.js`:

```js
colors: {
  secondary: {
    600: '#4f46e5', // Change this to your brand color
  }
}
```

### Change App Name

Edit multiple files:
- `resumatch-frontend/index.html` - Browser title
- `resumatch-frontend/src/App.jsx` - App name
- `resumatch-backend/src/controllers/authController.js` - Email templates

### Add Logo

1. Add logo image to `resumatch-frontend/public/`
2. Update Navbar component to use logo

## 🔐 Security Setup (Before Production)

```bash
# Generate strong JWT secret
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"

# Use the output as JWT_SECRET in .env
```

## 📱 Test Key Features

1. **Sign Up**: Create account
2. **Login**: Log in with credentials
3. **Create Resume**: Try creating a resume
4. **Edit Resume**: Edit and preview
5. **Download PDF**: Export as PDF (if configured)
6. **Dark Mode**: Toggle theme

## 🚀 Next Steps

### Deploy to Production

1. Push code to GitHub (see DEPLOYMENT_GUIDE.md)
2. Deploy backend to Render or Railway
3. Deploy frontend to Vercel or Netlify
4. Connect custom domain (optional)

### Add More Features

1. PDF export functionality
2. Email verification
3. Payment integration
4. Real AI features (OpenAI)
5. Image upload to Cloudinary
6. Advanced analytics

## 🐛 Troubleshooting

### Backend won't start

```bash
# Error: Port 5000 already in use
# Solution: Change PORT in .env to 5001

# Error: MongoDB connection failed
# Solution: 
# 1. Make sure MongoDB is running
# 2. Check connection string in .env
# 3. Verify no firewall blocking
```

### Frontend won't load

```bash
# Error: Cannot connect to API
# Solution:
# 1. Make sure backend is running
# 2. Check VITE_API_URL in .env is correct
# 3. Check browser console for errors

# Error: npm install fails
# Solution:
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
```

### Database errors

```bash
# MongoDB connection timeout
# Solution: Check if MongoDB service is running

# On macOS:
brew services list

# On Linux:
sudo systemctl status mongodb

# On Windows:
# Check Services for MongoDB
```

## 📚 Learning Resources

- [React Documentation](https://react.dev)
- [Express.js Guide](https://expressjs.com)
- [MongoDB University](https://university.mongodb.com)
- [Tailwind CSS Docs](https://tailwindcss.com/docs)
- [REST API Best Practices](https://restfulapi.net)

## 💬 Getting Help

1. **Check logs**: Look at console output for errors
2. **Read error messages**: They usually tell you what's wrong
3. **Check .env file**: Most issues are related to configuration
4. **Search online**: Google the error message
5. **Ask community**: Post in forums or GitHub issues

## ✅ Setup Checklist

- [ ] Node.js installed (v16+)
- [ ] Git installed
- [ ] Project cloned/extracted
- [ ] Backend dependencies installed
- [ ] Frontend dependencies installed
- [ ] MongoDB installed or MongoDB Atlas set up
- [ ] Backend .env configured
- [ ] Frontend .env configured
- [ ] Backend running on port 5000
- [ ] Frontend running on port 5173
- [ ] Can access http://localhost:5173
- [ ] Can create account and login
- [ ] Can create and edit resume

## 🎉 Congratulations!

You've successfully set up ResuMatch! Start building amazing resumes! 🚀

---

**Need help?** Check README.md or create an issue on GitHub!
