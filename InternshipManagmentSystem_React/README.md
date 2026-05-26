# 🎓 Internship Management - Frontend

Modern user interface for the internship management platform, developed with React and TypeScript.

## 🚀 Quick Start

### Prerequisites
- Node.js 18+
- pnpm or yarn
- Backend API running on `http://localhost:8080`

### Installation and Launch

```bash
# 1. Navigate to the frontend folder
cd "gestion de stage"

# 2. Install dependencies
pnpm install

# 3. Start the development server
npm run dev

# 4. Open in the browser
# The application will be accessible at http://localhost:5173
```

**Important note**: The backend must be started first because the frontend communicates with the API on port 8080.

## 🛠 Technologies Used

- **React 18** - Frontend framework
- **TypeScript** - Static typing
- **Vite** - Build tool and development server
- **Tailwind CSS** - Utility-first CSS framework
- **Framer Motion** - Animations and transitions
- **React Router v6** - Client-side routing
- **Zustand** - Global state management
- **Axios** - HTTP client
- **React Hook Form** - Form management

## 📁 Project Structure

```
src/
├── components/           # React components
│   ├── admin/           # Administrator components
│   ├── teacher/         # Teacher components
│   ├── etudiant/        # Student components
│   ├── LoginPage.tsx    # Login page
│   ├── RegisterStepper.tsx # Registration process
│   └── ...
├── api/                 # API services
│   ├── authApi.ts       # Authentication
│   ├── studentApi.ts    # Student API
│   ├── enterpriseApi.ts # Company API
│   └── ...
├── store/               # Global state (Zustand)
│   ├── authStore.ts     # Authentication
│   ├── registrationStore.ts # Registration
│   └── ...
├── types/               # TypeScript types
│   ├── auth.ts          # Authentication types
│   ├── student.ts       # Student types
│   └── ...
├── hooks/               # Custom hooks
├── assets/              # Images and resources
└── App.tsx              # Root component
```

## 👥 User Interfaces

### 🔐 Authentication
- **Login**: Email/password with redirection based on user role
- **Registration**: 4-step process with OTP verification
- **Email verification**: 5-digit code with resend option

### 👨🎓 Student Interface
- **Dashboard**: List of approved internship offers
- **Applications**: Submission with CV and cover letter (PDF)
- **Profile**: Management of personal information, languages, GitHub/LinkedIn links
- **Tracking**: Application status (pending, approved, rejected)

### 🏢 Company Interface
- **Offer creation**: Complete form with PDF agreement upload
- **Application management**: Approval/rejection of received applications
- **Company profile**: Information and logo
- **Restriction**: Only partner companies can create offers

### 👨🏫 Teacher Interface
- **Offer validation**: Approval of offers and agreements
- **Student tracking**: Department-based management
- **Statistics**: Internship dashboard

### 🛠 Administrator Interface
- **Company management**: Approval as partners
- **Data export**: Excel download of internships
- **Dashboard**: Global statistics

## 🔄 State Management

### Zustand Stores
- **authStore** : Authentication and user roles
- **registrationStore** : Multi-step registration process
- **applicationsStore** : Application management

### Usage Example
```typescript
import { useAuthStore } from './store/authStore';

const { token, role, login, logout } = useAuthStore();
```

## 🌐 API Integration

### Axios Configuration
```typescript
const api = axios.create({
  baseURL: 'http://localhost:8080',
  headers: {
    'Content-Type': 'application/json'
  }
});
```

### Authentication
```typescript
export const login = async (loginData: LoginRequest) => {
  return await api.post('/login', loginData);
};
```

## 🎯 Key Features

### Role-Based System
- Automatic redirection based on role after login
- Route protection with `ProtectedRoute`
- Interface adapted to each user type

### File Upload
- PDF support for CVs, cover letters, and agreements
- Client-side validation (type, size)
- Intuitive drag & drop interface

### Animations
- Smooth transitions with Framer Motion
- Hover effects on cards
- Modal entry/exit animations

## 🔧 Available Scripts

```bash
# Development
pnpm run dev          # Development server

# Build
pnpm run build        # Production build
pnpm run preview      # Build preview

# Linting
pnpm run lint         # ESLint checking
```

## 🐛 Debugging

### Development Tools
- React DevTools
- Redux DevTools (for Zustand)
- Network tab for API requests

## 🚀 Deployment

### Production Build
```bash
pnpm run build
```

The files are generated in the `dist/` folder and can be served by any static web server.

---

**Frontend Version** : 1.0.0
