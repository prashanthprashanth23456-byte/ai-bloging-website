# Deployment Guide

Your AI Blogging Platform is ready for deployment!

## 1. Build the Frontend
This compiles your React code into static files in the `dist` folder.
```bash
npm run build
```

## 2. Set up Environment Variables
Create a `.env` file in the `server` directory with your real keys:
```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
OPENAI_API_KEY=your_openai_key
```

## 3. Run the Server
The Node.js server is configured to serve both the API and the React frontend.
```bash
cd server
npm start
```
(Ensure you have `npm install` inside the server folder first)

## Deployment Options
- **Render / Railway / Heroku**:
  - Root directory: `./`
  - Build Command: `npm install && npm run build && cd server && npm install`
  - Start Command: `cd server && npm start`
- **Vercel (Frontend only)**:
  - If you deploy frontend to Vercel, you need to update `App.jsx` to point to your deployed backend URL instead of `localhost:5000`.
