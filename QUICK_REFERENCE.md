/**
 * QUICK_REFERENCE.md
 * Fast lookup guide for common tasks
 */

# ResuMatch - Quick Reference Guide

## 🚀 Common Commands

### Backend

```bash
cd resumatch-backend

# Install dependencies
npm install

# Start development server
npm run dev

# Start production server
npm start

# View logs
tail -f server.log
```

### Frontend

```bash
cd resumatch-frontend

# Install dependencies
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## 📂 Where to Find Things

| What | Where |
|------|-------|
| User authentication | `/resumatch-backend/src/controllers/authController.js` |
| Resume operations | `/resumatch-backend/src/controllers/resumeController.js` |
| Database models | `/resumatch-backend/src/models/` |
| API routes | `/resumatch-backend/src/routes/` |
| Home page | `/resumatch-frontend/src/pages/Home.jsx` |
| Dashboard | `/resumatch-frontend/src/pages/Dashboard.jsx` |
| Resume editor | `/resumatch-frontend/src/pages/ResumeEditor.jsx` |
| State management | `/resumatch-frontend/src/store/` |
| API client | `/resumatch-frontend/src/services/api.js` |
| Styling | `/resumatch-frontend/src/styles/globals.css` |
| Config | `/resumatch-frontend/tailwind.config.js` |

## 🔧 Configuration Files

```
.env              - Environment variables (DO NOT COMMIT)
.env.example      - Template for .env
.env.local        - Local overrides
.gitignore        - Files to ignore in Git
```

## 🔌 API Endpoint Cheatsheet

### Auth
```
POST   /api/auth/register
POST   /api/auth/login
GET    /api/auth/me
POST   /api/auth/forgot-password
POST   /api/auth/reset-password
```

### Resumes
```
GET    /api/resumes
POST   /api/resumes
GET    /api/resumes/:id
PUT    /api/resumes/:id
DELETE /api/resumes/:id
POST   /api/resumes/:id/duplicate
PATCH  /api/resumes/:id/toggle-public
```

### Users
```
GET    /api/users/profile
PUT    /api/users/profile
PATCH  /api/users/theme
GET    /api/users/stats
```

### AI
```
POST   /api/ai/suggestions
POST   /api/ai/grammar-check
POST   /api/ai/generate-summary
POST   /api/ai/ats-score
```

## 🎨 Component Usage Examples

### Using API Service

```jsx
import { resumeAPI } from '../services/api';

// Fetch
const resume = await resumeAPI.getResume(id);

// Create
const newResume = await resumeAPI.createResume({
  title: 'My Resume',
  template: 'modern'
});

// Update
await resumeAPI.updateResume(id, updatedData);

// Delete
await resumeAPI.deleteResume(id);
```

### Using Zustand Store

```jsx
import { useResumeStore } from '../store/resumeStore';

function MyComponent() {
  const { resumes, fetchResumes, isLoading } = useResumeStore();

  useEffect(() => {
    fetchResumes();
  }, []);

  return (
    <div>
      {isLoading && <p>Loading...</p>}
      {resumes.map(resume => (
        <div key={resume._id}>{resume.title}</div>
      ))}
    </div>
  );
}
```

### Using Framer Motion

```jsx
import { motion } from 'framer-motion';

<motion.div
  initial={{ opacity: 0 }}
  animate={{ opacity: 1 }}
  transition={{ duration: 0.5 }}
>
  Content
</motion.div>
```

### Using Toast Notifications

```jsx
import { toast } from 'sonner';

toast.success('Success message!');
toast.error('Error message!');
toast.info('Info message!');
```

## 🎨 Tailwind Classes Cheatsheet

```jsx
// Colors
className="text-slate-900 dark:text-slate-50"
className="bg-secondary-600 hover:bg-secondary-700"
className="border border-slate-300 dark:border-slate-600"

// Spacing
className="p-6 m-4 space-y-4"

// Layout
className="flex items-center justify-center"
className="grid md:grid-cols-3 gap-6"

// Typography
className="text-lg font-semibold"
className="uppercase tracking-wider"

// Responsive
className="hidden md:block"
className="w-full md:w-1/2 lg:w-1/3"

// Utilities
className="rounded-lg shadow-lg hover:shadow-xl"
className="transition-all duration-300"
```

## 🔐 Security Checklist

- [ ] Never commit .env file
- [ ] Use strong JWT_SECRET
- [ ] Always hash passwords
- [ ] Validate user input
- [ ] Use HTTPS in production
- [ ] Implement CORS correctly
- [ ] Add rate limiting
- [ ] Use environment variables for secrets
- [ ] Sanitize database queries
- [ ] Regular security audits

## 📊 Database Schema Quick Reference

### User
- `_id`: MongoDB ID
- `firstName`, `lastName`: String
- `email`: String (unique)
- `password`: String (hashed)
- `profilePhoto`: String (URL)
- `resumes`: Array of Resume IDs
- `subscription`: Object (plan, status, dates)
- `createdAt`, `updatedAt`: Timestamps

### Resume
- `_id`: MongoDB ID
- `userId`: User ID (reference)
- `title`: String
- `template`: String (template name)
- `personalInfo`: Object (name, email, etc.)
- `education`: Array of objects
- `experience`: Array of objects
- `skills`: Array of objects
- `customization`: Object (colors, fonts, etc.)
- `atsScore`: Object (score, suggestions)
- `createdAt`, `updatedAt`: Timestamps

## 🧪 Testing Tips

### Frontend Testing

```bash
# No tests configured yet
# Can add Jest, React Testing Library, Cypress

# Manual testing checklist:
# - [ ] Sign up works
# - [ ] Login works
# - [ ] Create resume works
# - [ ] Edit resume works
# - [ ] Preview updates in real-time
# - [ ] Dark mode toggles
# - [ ] Mobile responsive
```

### Backend Testing

```bash
# No tests configured yet
# Can add Jest, Supertest

# Manual testing with cURL:
curl -X GET http://localhost:5000/api/health

# Or use Postman/Insomnia
```

## 📈 Performance Tips

### Frontend
- Use React.lazy() for code splitting
- Use memo() for expensive components
- Optimize images
- Minimize bundle size
- Use DevTools Profiler

### Backend
- Add database indexes
- Implement caching
- Use pagination
- Optimize queries
- Monitor response times

## 🆘 Emergency Commands

```bash
# Backend

# Kill process on port 5000
lsof -i :5000 | grep LISTEN | awk '{print $2}' | xargs kill -9

# Clear MongoDB data (CAREFUL!)
mongo
use resumatch
db.dropDatabase()

# Reinstall dependencies
rm -rf node_modules package-lock.json
npm install

# Frontend

# Clear cache
rm -rf dist .vite

# Restart dev server
npm run dev
```

## 📚 Documentation Links

- [Main README](./README.md)
- [Backend README](./resumatch-backend/README.md)
- [Frontend README](./resumatch-frontend/README.md)
- [Setup Instructions](./SETUP_INSTRUCTIONS.md)
- [Deployment Guide](./DEPLOYMENT_GUIDE.md)

## 🎓 Learning Order

1. Read [Setup Instructions](./SETUP_INSTRUCTIONS.md)
2. Run the application locally
3. Explore [Backend README](./resumatch-backend/README.md)
4. Explore [Frontend README](./resumatch-frontend/README.md)
5. Read main [README](./README.md)
6. Check [Deployment Guide](./DEPLOYMENT_GUIDE.md) for production
7. Customize for your needs
8. Deploy to production

## 🎯 Next Steps

- [ ] Run application locally
- [ ] Create test account
- [ ] Test all features
- [ ] Customize branding
- [ ] Add custom features
- [ ] Deploy to production
- [ ] Monitor application
- [ ] Collect user feedback
- [ ] Iterate and improve

---

**Happy coding! 🚀**
