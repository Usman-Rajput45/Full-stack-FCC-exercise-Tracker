# Quick Start Guide

## Windows Setup (Step-by-Step)

### 1. Install Node.js
- Download from https://nodejs.org/
- Run installer and follow prompts
- Verify installation: Open PowerShell and run `node --version`

### 2. Install MongoDB (Local)
- Download Community Edition from https://www.mongodb.com/try/download/community
- Run installer, select "Install MongoDB as a Service"
- MongoDB will auto-start on system boot
- Skip if using MongoDB Atlas

### 3. Setup the Project

Open PowerShell in the project folder:
```powershell
cd "C:\Users\Y.C\Desktop\FCC exercise Tracker\server"
```

Install dependencies:
```powershell
npm install
```

### 4. Start the Server
```powershell
npm start
```

You should see:
```
MongoDB connected
Server running on port 3000
```

### 5. Open in Browser
- Navigate to http://localhost:3000
- Start creating users and logging exercises!

## Development

For automatic reload on code changes:
```powershell
npm run dev
```

This requires nodemon (already in package.json)

## Using MongoDB Atlas (Cloud)

1. Create account at https://www.mongodb.com/cloud/atlas
2. Create a free cluster
3. Get connection string from "Connect" button
4. Update `.env` file:
   ```
   MONGODB_URI=mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/exercise-tracker
   ```
5. Restart server

## Troubleshooting

**Port 3000 already in use?**
- Edit `.env`: Change `PORT=3000` to another number like `PORT=5000`

**MongoDB not connecting?**
- Check if MongoDB service is running (Windows Services)
- Or verify your MongoDB Atlas connection string

**Dependencies won't install?**
- Try: `npm cache clean --force` then `npm install`
- Make sure you're in the `server` folder

## Common Commands

```powershell
# Install dependencies
npm install

# Start server
npm start

# Start server with auto-reload
npm run dev

# Check Node version
node --version

# Check npm version
npm --version
```
