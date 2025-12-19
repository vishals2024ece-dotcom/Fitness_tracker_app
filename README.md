# Fitness Tracker - Full Stack Application

A complete fitness tracking application with React frontend and Node.js backend.

## 📁 Project Structure

```
fitness_tracker/
├── frontend/              # React application
│   ├── src/
│   │   ├── components/    # React components
│   │   ├── pages/         # Page components
│   │   └── ...
│   └── package.json
├── backend/               # Node.js API server
│   ├── models/           # MongoDB models
│   ├── routes/           # API routes
│   └── package.json
└── package.json          # Main project scripts
```

## 🚀 Quick Start

### 1. Install Dependencies
```bash
npm run install:all
```

### 2. Setup Database
```bash
npm run backend:setup
```

### 3. Start Development Servers

**Terminal 1 - Backend:**
```bash
npm run backend:dev
```

**Terminal 2 - Frontend:**
```bash
npm run dev
```

## 🌐 URLs

- **Frontend**: http://localhost:5174
- **Backend**: http://localhost:5000
- **API Health**: http://localhost:5000/health

## 📊 Features

- ✅ Workout logging and tracking
- ✅ BMI calculator with history
- ✅ Goal setting and progress tracking
- ✅ Dashboard with analytics
- ✅ Responsive design
- ✅ Real-time data sync

## 🛠️ Available Scripts

### Main Project
- `npm run install:all` - Install all dependencies
- `npm run dev` - Start frontend development server
- `npm run build` - Build frontend for production

### Backend
- `npm run backend:dev` - Start backend server
- `npm run backend:setup` - Setup database with sample data
- `npm run backend:test` - Test API endpoints

## 🔧 Requirements

1. **Node.js** (v16 or higher)
2. **MongoDB** (local or Atlas)
   - Local: Install MongoDB Community Server
   - Cloud: Use MongoDB Atlas (free tier)

## 🗄️ Database

The app uses MongoDB with these collections:
- `workouts` - Exercise logs
- `goals` - User fitness goals  
- `bmis` - BMI calculation history

## 🔄 API Endpoints

- `GET/POST/DELETE /api/workouts` - Workout management
- `GET/PUT /api/goals` - Goal management
- `POST/GET /api/bmi` - BMI calculations
- `GET /api/stats` - Dashboard statistics