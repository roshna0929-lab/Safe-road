# Safe Road – AI-Powered Accessible and Safety-Aware Navigation System

Safe Road helps pedestrians, especially blind and visually impaired people, navigate safely by identifying dangerous roads, crime-prone locations, potholes, poorly lit streets, and accessible safe routes.

---

## Features

- Interactive map with OpenStreetMap and Leaflet.js
- Color-coded hazard markers (Red: crime, Orange: damaged roads, Yellow: unlit roads, Purple: obstacles, Green: safe routes)
- Smart location search with autocomplete (Nominatim geocoding)
- Voice navigation and spoken hazard alerts
- AI-powered chatbot assistant
- Community hazard reporting
- User authentication (JWT + bcrypt)
- Admin dashboard for report management
- Fully responsive, mobile-first design

---

## Tech Stack

**Frontend:** React, Vite, Tailwind CSS, Leaflet.js, Lucide React  
**Backend:** Node.js, Express.js  
**Database:** MongoDB Atlas (Mongoose)  
**APIs:** Nominatim (geocoding), OSRM (routing), Web Speech API

---

## Local Development Setup

### Prerequisites
- Node.js 18+
- MongoDB Atlas account (free tier)

### 1. Clone the repository
```bash
git clone https://github.com/your-username/safe-road.git
cd safe-road
```

### 2. Backend setup
```bash
cd backend
cp .env.example .env
# Edit .env with your MongoDB URI and JWT secret
npm install
npm run dev
```

### 3. Frontend setup
```bash
cd frontend
cp .env.example .env
# Edit .env with your backend URL
npm install
npm run dev
```

### 4. Seed demo data
```bash
cd backend
npm run seed
```

The frontend runs on http://localhost:5173  
The backend runs on http://localhost:5000

---

## Environment Variables

### Backend `.env`
```
PORT=5000
MONGODB_URI=mongodb+srv://<user>:<password>@cluster.mongodb.net/saferoad
JWT_SECRET=your_super_secret_jwt_key
NODE_ENV=development
FRONTEND_URL=http://localhost:5173
```

### Frontend `.env`
```
VITE_API_URL=http://localhost:5000/api
```

---

## Deployment

**Frontend:** Deploy to Vercel or Netlify  
**Backend:** Deploy to Render (set environment variables in dashboard)  
**Database:** MongoDB Atlas (free M0 cluster)

---

## Demo Locations

The seed script adds demo hazard data for:
- Chinappa Church Road
- Android Straight Road
- Route from Supermarket to Madiyan Kottai

---

## License

MIT
