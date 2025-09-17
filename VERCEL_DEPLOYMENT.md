# Vercel Deployment Guide

## Quick Deployment Steps

### 1. Environment Variables in Vercel

Set these environment variables in your Vercel project dashboard:

**Required for basic functionality:**
```
NEXTAUTH_SECRET=your-secure-random-string-here
NEXTAUTH_URL=https://your-vercel-domain.vercel.app
```

**Optional - for Google OAuth (recommended):**
```
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
```

**Optional - for admin dashboard:**
```
DATABASE_URL=your-postgresql-connection-string
```

### 2. Generate NEXTAUTH_SECRET

Run this command to generate a secure secret:
```bash
openssl rand -base64 32
```

### 3. Google OAuth Setup (Optional but Recommended)

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing one
3. Enable Google+ API
4. Create OAuth 2.0 credentials
5. Add your Vercel domain to authorized domains:
   - `https://your-app.vercel.app`
   - `https://your-app.vercel.app/api/auth/callback/google`

### 4. Database Setup (Optional - Only for Admin Features)

The app works without a database! Database is only needed for:
- Admin dashboard
- User analytics
- Login tracking

**Simple database options:**
- [Neon](https://neon.tech/) - Free PostgreSQL
- [Supabase](https://supabase.com/) - Free PostgreSQL
- [Railway](https://railway.app/) - Simple PostgreSQL hosting

### 5. API Keys Configuration

API keys can be set in two ways:

**Option A: Via Environment Variables (Global)**
```
GROQ_API_KEY=gsk_your_groq_key
E2B_API_KEY=e2b_your_e2b_key
```

**Option B: Via App Settings UI (Per User)**
- Users can add their own API keys through the app interface
- More secure and flexible
- Recommended approach

## Minimum Working Configuration

For a basic working deployment, you only need:

```
NEXTAUTH_SECRET=your-secure-random-string
NEXTAUTH_URL=https://your-app.vercel.app
```

The app will work with limited functionality and users can add their API keys through the UI.

## Troubleshooting

### Build Fails
- Check that all environment variables are set
- Ensure NEXTAUTH_SECRET is properly generated
- Verify no syntax errors in configuration files

### Site Loads But Shows Errors
- Check Vercel function logs
- Verify API keys are properly formatted
- Ensure database connection (if using database features)

### Authentication Issues
- Verify Google OAuth credentials
- Check authorized redirect URIs
- Ensure NEXTAUTH_URL matches your domain

## Production Checklist

- [ ] Set secure NEXTAUTH_SECRET
- [ ] Configure proper NEXTAUTH_URL
- [ ] Set up Google OAuth (optional)
- [ ] Configure database (optional)
- [ ] Test API key functionality
- [ ] Verify all features work as expected