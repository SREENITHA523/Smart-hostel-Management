# Vercel Deployment Fix Guide

## Problem Fixed
Your Django app was throwing **500 errors** because it used **SQLite on Vercel's ephemeral filesystem**. Files are lost between requests on Vercel. The fix involves using **PostgreSQL** instead.

## Changes Made
1. ✅ Updated `settings.py` to use PostgreSQL via `DATABASE_URL` environment variable
2. ✅ Added PostgreSQL driver and deployment tools to `requirements.txt`
3. ✅ Created `vercel.json` for proper build configuration
4. ✅ Created `api/index.py` as the WSGI entry point
5. ✅ Created `.vercelignore` to exclude unnecessary files

## Step-by-Step Deployment Instructions

### Step 1: Set Up PostgreSQL Database
Choose ONE option:

**Option A: Use Vercel Postgres (Recommended)**
1. Go to https://vercel.com/dashboard
2. Navigate to your project → Storage → Create Database → Postgres
3. Copy the `POSTGRES_URL_NON_POOLING` value (ends with `?sslmode=require`)

**Option B: Use External Provider (AWS RDS, Railway, etc.)**
1. Create a PostgreSQL database
2. Get the connection URL in format: `postgresql://user:password@host:port/dbname`

### Step 2: Add Environment Variables to Vercel
1. Go to Your Project → Settings → Environment Variables
2. Add the following:
   
   ```
   DATABASE_URL = postgresql://... (your database URL from Step 1)
   DEBUG = False
   ALLOWED_HOSTS = your-vercel-domain.vercel.app,localhost
   ```

3. Click "Save"

### Step 3: Deploy
In your terminal:
```bash
# Commit all changes
git add .
git commit -m "Fix: Use PostgreSQL for Vercel deployment"
git push origin main
```

Vercel will automatically detect the changes and redeploy.

### Step 4: Test the Deployment
1. Visit https://your-deployment.vercel.app
2. Try registering a new account
3. Try logging in
4. Check if 500 errors are gone

## Troubleshooting

**Still getting 500 errors?**
- Check Vercel build logs: Project → Deployments → Click the deployment → Logs
- Verify DATABASE_URL is set correctly in Environment Variables
- Ensure the database is accessible from Vercel (IP whitelisting if needed)

**Database appears empty?**
- Run migrations manually through Vercel CLI:
  ```bash
  vercel env pull
  python manage.py migrate
  ```

**Performance issues?**
- Add `?sslmode=require` to your PostgreSQL URL if not already present
- Consider upgrading Vercel serverless function memory if needed

## Local Testing (Optional)
To test locally with PostgreSQL:
1. Install PostgreSQL locally
2. Create a local PostgreSQL database
3. Set `DATABASE_URL` in `.env` file
4. Run: `python manage.py migrate`
5. Run: `python manage.py runserver`
