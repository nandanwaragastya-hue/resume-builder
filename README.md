# ResuMatch - AI-Powered Resume Builder

> Build professional, ATS-optimized resumes with AI-powered suggestions and modern templates.

## 🌟 Features

### Core Features
- **Multiple Resume Templates**: 9+ professionally designed templates (Modern, Minimalist, Creative, Professional, Elegant, Tech, Corporate, Startup, Executive)
- **Real-time Preview**: See changes instantly as you edit
- **Customizable Sections**: Personal info, education, experience, skills, projects, certifications, and more
- **AI-Powered Features**:
  - Smart content suggestions
  - Grammar and spell checking
  - Achievement enhancement
  - ATS score analysis
  - Keyword optimization

### User Experience
- **Dark/Light Mode**: Comfortable viewing in any lighting
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile
- **Modern UI/UX**: Glassmorphism effects, smooth animations, premium design
- **Drag-and-Drop**: Rearrange resume sections with ease
- **Auto-Save**: Never lose your work

### Authentication & Security
- Email/Password authentication
- Google OAuth integration
- JWT token-based sessions
- Password reset functionality
- Profile management

### Export & Sharing
- **PDF Download**: Export resume as professional PDF
- **Public Links**: Share resumes via unique links
- **View Analytics**: Track resume views and engagement
- **Multiple Formats**: Support for different paper sizes (A4, Letter)

## 🚀 Tech Stack

### Frontend
- **React 18** - UI framework
- **Vite** - Fast build tool
- **Tailwind CSS** - Utility-first CSS
- **Framer Motion** - Smooth animations
- **Zustand** - State management
- **React Router** - Navigation
- **Axios** - HTTP client
- **React Toastify** - Notifications

### Backend
- **Node.js** - Runtime
- **Express.js** - Web framework
- **MongoDB** - Database
- **Mongoose** - MongoDB ODM
- **JWT** - Authentication
- **Bcryptjs** - Password hashing
- **Passport.js** - OAuth support
- **Nodemailer** - Email service
- **Cloudinary** - Image uploads

## 📋 Prerequisites

Before you begin, ensure you have the following installed:
- **Node.js** (v16.x or higher)
- **npm** or **yarn**
- **MongoDB** (local or MongoDB Atlas)
- **Git**

## 🔧 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/resumatch.git
cd resumatch
```

### 2. Backend Setup

```bash
cd resumatch-backend

# Install dependencies
npm install

# Create .env file
cp .env.example .env

# Configure environment variables
# Edit .env and add your configuration
```

#### Environment Variables (Backend)
```env
PORT=5000
NODE_ENV=development
MONGODB_URI=mongodb://localhost:27017/resumatch
MONGODB_ATLAS_URI=your_mongodb_atlas_uri
JWT_SECRET=your_super_secret_jwt_key_change_in_production
JWT_EXPIRE=7d
FRONTEND_URL=http://localhost:5173
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
```

### 3. Frontend Setup

```bash
cd resumatch-frontend

# Install dependencies
npm install

# Create .env file
cp .env.example .env

# Configure environment variables
# Edit .env and add your API URL
```

#### Environment Variables (Frontend)
```env
VITE_API_URL=http://localhost:5000/api
VITE_APP_NAME=ResuMatch
VITE_APP_URL=http://localhost:5173
```

## 🏃 Running the Application

### Development

**Terminal 1 - Backend:**
```bash
cd resumatch-backend
npm run dev
# Server runs on http://localhost:5000
```

**Terminal 2 - Frontend:**
```bash
cd resumatch-frontend
npm run dev
# App runs on http://localhost:5173
```

### Production Build

**Backend:**
```bash
cd resumatch-backend
npm start
```

**Frontend:**
```bash
cd resumatch-frontend
npm run build
npm run preview
```

## 📚 API Documentation

### Authentication Endpoints

```
POST   /api/auth/register       - Register new user
POST   /api/auth/login          - Login user
POST   /api/auth/logout         - Logout user
GET    /api/auth/me             - Get current user
POST   /api/auth/forgot-password - Request password reset
POST   /api/auth/reset-password - Reset password
```

### Resume Endpoints

```
POST   /api/resumes             - Create resume
GET    /api/resumes             - Get all user resumes
GET    /api/resumes/:id         - Get resume by ID
PUT    /api/resumes/:id         - Update resume
DELETE /api/resumes/:id         - Delete resume
POST   /api/resumes/:id/duplicate - Duplicate resume
PATCH  /api/resumes/:id/toggle-public - Toggle public/private
GET    /api/resumes/share/:shareLink - Get public resume
```

### User Endpoints

```
GET    /api/users/profile       - Get user profile
PUT    /api/users/profile       - Update profile
POST   /api/users/profile-photo - Upload profile photo
PATCH  /api/users/theme         - Update theme preference
GET    /api/users/stats         - Get user statistics
POST   /api/users/change-password - Change password
DELETE /api/users/account       - Delete account
```

### AI Endpoints

```
POST   /api/ai/suggestions      - Get resume suggestions
POST   /api/ai/grammar-check    - Check grammar
POST   /api/ai/generate-summary - Generate professional summary
POST   /api/ai/ats-score        - Analyze ATS score
POST   /api/ai/enhance-achievements - Enhance achievements
```

## 🗄️ Project Structure

```
resumatch/
├── resumatch-backend/
│   ├── src/
│   │   ├── config/
│   │   │   └── database.js
│   │   ├── controllers/
│   │   │   ├── authController.js
│   │   │   ├── resumeController.js
│   │   │   ├── userController.js
│   │   │   └── aiController.js
│   │   ├── middleware/
│   │   │   ├── auth.js
│   │   │   ├── errorHandler.js
│   │   │   ├── validation.js
│   │   │   └── requestLogger.js
│   │   ├── models/
│   │   │   ├── User.js
│   │   │   └── Resume.js
│   │   ├── routes/
│   │   │   ├── authRoutes.js
│   │   │   ├── resumeRoutes.js
│   │   │   ├── userRoutes.js
│   │   │   └── aiRoutes.js
│   │   ├── services/
│   │   │   ├── emailService.js
│   │   │   ├── pdfService.js
│   │   │   └── aiService.js
│   │   └── utils/
│   │       ├── helpers.js
│   │       └── validators.js
│   ├── server.js
│   ├── package.json
│   ├── .env.example
│   └── .gitignore
│
├── resumatch-frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── Navbar.jsx
│   │   │   ├── Footer.jsx
│   │   │   └── ...
│   │   ├── pages/
│   │   │   ├── Home.jsx
│   │   │   ├── Login.jsx
│   │   │   ├── Register.jsx
│   │   │   ├── Dashboard.jsx
│   │   │   ├── ResumeEditor.jsx
│   │   │   ├── Profile.jsx
│   │   │   ├── TemplateGallery.jsx
│   │   │   └── ...
│   │   ├── services/
│   │   │   └── api.js
│   │   ├── store/
│   │   │   ├── authStore.js
│   │   │   ├── resumeStore.js
│   │   │   └── themeStore.js
│   │   ├── styles/
│   │   │   └── globals.css
│   │   ├── utils/
│   │   │   ├── validators.js
│   │   │   └── formatters.js
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── index.html
│   ├── vite.config.js
│   ├── tailwind.config.js
│   ├── postcss.config.js
│   ├── package.json
│   ├── .env.example
│   └── .gitignore
│
└── README.md
```

## 🌐 Deployment

### Backend Deployment (Render/Heroku)

1. **Prepare repository**
   ```bash
   git add .
   git commit -m "Initial commit"
   git push origin main
   ```

2. **Deploy to Render**
   - Visit https://render.com
   - Connect your GitHub repository
   - Create new Web Service
   - Set build command: `npm install`
   - Set start command: `npm start`
   - Add environment variables
   - Deploy

### Frontend Deployment (Vercel/Netlify)

**Vercel:**
1. Install Vercel CLI: `npm i -g vercel`
2. Run: `vercel`
3. Follow prompts and deploy

**Netlify:**
1. Run: `npm run build`
2. Drag and drop the `dist` folder to Netlify
3. Configure environment variables in Netlify dashboard

## 📝 Usage Guide

### Creating a Resume

1. **Sign Up** - Create an account
2. **Dashboard** - Click "Create Resume"
3. **Select Template** - Choose from 9+ templates
4. **Edit** - Fill in your information
5. **Preview** - See real-time preview
6. **Customize** - Adjust colors, fonts, sections
7. **Export** - Download as PDF or share link

### Using AI Features

1. **Go to Editor** - Open your resume
2. **AI Suggestions** - Click "Get Suggestions"
3. **Grammar Check** - Use "Check Grammar" button
4. **ATS Analysis** - View your ATS score
5. **Enhance Achievements** - Get better achievement descriptions

### Sharing Resumes

1. **Make Public** - Toggle "Make Public" button
2. **Share Link** - Copy and share the unique link
3. **Track Views** - See how many times it was viewed
4. **Analytics** - View detailed view history

## 🔐 Security Considerations

- Passwords are hashed with bcryptjs
- JWT tokens expire after 7 days
- Passwords are never returned from API
- CORS is configured for frontend URL only
- SQL injection and XSS protection through input validation
- Rate limiting should be implemented in production
- Use HTTPS in production
- Keep dependencies updated

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit changes: `git commit -m 'Add amazing feature'`
4. Push to branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- React and Vite communities
- Tailwind CSS documentation
- MongoDB documentation
- Express.js community

## 📞 Support

For support, email support@resumatch.com or create an issue in the repository.

## 🎯 Roadmap

- [ ] Advanced ATS scoring algorithm
- [ ] Real AI integration (OpenAI API)
- [ ] Collaboration features
- [ ] Team management
- [ ] Custom domain support
- [ ] Advanced analytics
- [ ] Mobile app
- [ ] Video tutorials

---

**Happy resume building! 🚀**
