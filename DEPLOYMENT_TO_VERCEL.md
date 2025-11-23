# Deployment Guide - Vercel

## Overview

This guide explains how to deploy the Student Gate Pass Management System to Vercel.

**Note**: Vercel is optimized for frontend hosting. For this full-stack application, you'll need:
1. **Frontend** → Vercel
2. **Backend** → Vercel or alternative (Railway, Render, Heroku)
3. **Database** → Cloud MySQL (PlanetScale, AWS RDS, etc.)

## Prerequisites

1. **Vercel Account**: Create one at https://vercel.com
2. **GitHub Repository**: Push your code to GitHub (done ✅)
3. **Vercel CLI** (Optional): `npm install -g vercel`

## Step 1: Prepare Environment Variables

### Backend Environment Variables (needed for Vercel)
Create a `.env` file with these values:

```env
DATABASE_URL=mysql://user:password@host:port/database
JWT_SECRET=your-secret-key-here
NODE_ENV=production
PORT=3000
```

Replace with your actual database credentials.

### Frontend Environment Variables
Create a `.env.production` file in frontend directory:

```env
REACT_APP_API_URL=https://your-backend-domain.vercel.app/api
```

## Step 2: Deploy Frontend to Vercel

### Option A: Using Vercel Dashboard (Easiest)

1. Go to https://vercel.com/dashboard
2. Click **"Add New..." → "Project"**
3. Select your GitHub repository
4. Configure:
   - **Framework Preset**: React
   - **Root Directory**: `frontend`
   - **Build Command**: `npm run build`
   - **Output Directory**: `build`
5. Add Environment Variables:
   - `REACT_APP_API_URL`: Your backend API URL
6. Click **Deploy**

### Option B: Using Vercel CLI

```bash
cd /Users/apple/Documents/myproject/gate
vercel --prod
```

## Step 3: Deploy Backend

For the backend, Vercel has limitations with long-running processes and databases. Consider alternatives:

### Option 1: Deploy to Render.com (Recommended)

1. Go to https://render.com
2. Create new **Web Service**
3. Connect GitHub repository
4. Configure:
   - **Root Directory**: `backend`
   - **Build Command**: `npm install`
   - **Start Command**: `node src/server.js`
5. Add Environment Variables:
   - `DATABASE_URL`: MySQL connection string
   - `JWT_SECRET`: Your secret key
   - `NODE_ENV`: production
6. Deploy

### Option 2: Deploy to Railway.app

1. Go to https://railway.app
2. Create new project
3. Connect GitHub
4. Select backend directory
5. Configure environment variables
6. Deploy

### Option 3: Deploy to Heroku (with Credit Card)

```bash
npm install -g heroku
heroku login
heroku create your-app-name
git push heroku main
```

## Step 4: Set Up Database

For MySQL hosting, use:

### Option 1: PlanetScale (MySQL-compatible, Free tier available)
1. https://planetscale.com
2. Create new database
3. Get connection string
4. Update `DATABASE_URL` in backend environment

### Option 2: AWS RDS
1. Create RDS instance for MySQL
2. Configure security groups
3. Get connection endpoint
4. Update `DATABASE_URL`

### Option 3: Render.com Databases
1. Create PostgreSQL database on Render
2. Get connection string
3. Update backend environment

## Step 5: Update API Endpoint in Frontend

After deploying backend, update the frontend API URL:

**File**: `frontend/src/utils/api.js`

```javascript
const API_URL = process.env.REACT_APP_API_URL || 'http://localhost:3001/api';
```

Redeploy frontend with the new API URL in environment variables.

## Complete Deployment URLs

After successful deployment:

```
Frontend:  https://your-project.vercel.app
Backend:   https://your-backend.railway.app (or render/heroku)
Database:  your-mysql-db.connection-string
```

## Post-Deployment Steps

1. **Run Database Migrations**:
   ```bash
   # SSH into backend and run:
   mysql -u root -p -h your-db-host < database/schema.sql
   mysql -u root -p -h your-db-host < database/seed.sql
   ```

2. **Test Login**:
   - Visit https://your-project.vercel.app
   - Login with test credentials:
     - Admin: `admin.portal@test.com` / `Admin@12345`
     - Student: `demo3.student@test.com` / `Test123456`
     - Gatekeeper: `gatekeeper1@university.edu` / `GateKeeper@123`

3. **Monitor Logs**:
   - Vercel Dashboard: Deployments → Logs
   - Backend provider dashboard for server logs

## Troubleshooting

### Frontend builds fail
- Check Node version compatibility
- Ensure all dependencies are in package.json
- Clear build cache: `npm run build`

### API calls return 404
- Verify `REACT_APP_API_URL` is set correctly
- Check backend deployment is running
- Review CORS configuration in backend

### Database connection fails
- Verify `DATABASE_URL` format
- Check database whitelist/security groups
- Ensure connection string is correct

### QR Code scanning not working
- Verify camera permissions are granted
- Check HTTPS is enabled (required for camera access)
- Test on production URL, not localhost

## Rollback/Updates

To update your deployment:

1. **Push changes to GitHub**:
   ```bash
   git add -A
   git commit -m "Update: description"
   git push origin main
   ```

2. **Vercel auto-deploys** on GitHub push

3. **For manual deployment**:
   ```bash
   vercel --prod
   ```

## Cost Estimation

- **Vercel Frontend**: Free (for most use cases)
- **Render Backend**: Free tier or ~$7/month paid
- **Database**: $10-50/month depending on provider
- **Total**: ~$10-60/month

## Security Checklist

- ✅ Environment variables secured (not in code)
- ✅ HTTPS enabled on all services
- ✅ Database behind firewall/VPC
- ✅ JWT secret configured
- ✅ CORS properly configured
- ✅ Rate limiting enabled
- ✅ Input validation active
- ✅ Error messages don't leak sensitive data

## Support Links

- Vercel Docs: https://vercel.com/docs
- Render.com Docs: https://render.com/docs
- Railway.app Docs: https://docs.railway.app
- PlanetScale Docs: https://planetscale.com/docs

---

**Status**: Ready for deployment ✅
**Last Updated**: November 20, 2025
