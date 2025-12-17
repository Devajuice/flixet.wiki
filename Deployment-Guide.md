# Deployment Guide

Deploy Flixet to Vercel with GitHub integration.

## Prerequisites

- GitHub account
- Vercel account (free tier available)
- TMDB API key

## Deploy to Vercel

### Method 1: Vercel Dashboard (Recommended)

1. Push your code to GitHub
2. Go to [Vercel Dashboard](https://vercel.com/dashboard)
3. Click "Add New" → "Project"
4. Import your GitHub repository
5. Configure project:
   - **Framework Preset**: Next.js
   - **Root Directory**: ./
   - **Build Command**: `npm run build`
   - **Output Directory**: .next

6. Add environment variables:
```env
NEXT_PUBLIC_TMDB_API_KEY=your_key
NEXT_PUBLIC_SITE_URL=https://your-domain.vercel.app/
```
7. Click "Deploy"

### Method 2: Vercel CLI

1. Install Vercel CLI
```bash
npm i -g vercel
```
2. Login to Vercel
```bash
vercel login
```
3. Deploy
```bash
vercel
```
4. Deploy to Production
```bash
vercel --prod
```

## Environment Variables

In Vercel Dashboard → Settings → Environment Variables, add:

| Variable | Value | Environment |
|----------|-------|-------------|
| `NEXT_PUBLIC_TMDB_API_KEY` | Your TMDB API key | Production, Preview, Development |
| `NEXT_PUBLIC_SITE_URL` | Your Vercel URL | Production |

## Custom Domain

1. Go to Project Settings → Domains
2. Add your custom domain
3. Update DNS records with your domain provider:
   - Type: `CNAME`
   - Name: `@` or `www`
   - Value: `cname.vercel-dns.com`

4. Wait for DNS propagation (up to 48 hours)

## Automatic Deployments

Vercel automatically deploys when you:
- Push to `main` branch → Production deployment
- Push to other branches → Preview deployment
- Create pull request → Preview deployment

## Build Optimization

### next.config.js

```js
module.exports = {
images: {
domains: ['image.tmdb.org'],
formats: ['image/avif', 'image/webp'],
},
compress: true,
poweredByHeader: false,
}
```

## Monitoring

- **Analytics**: Vercel Dashboard → Analytics
- **Logs**: Vercel Dashboard → Deployments → View Logs
- **Performance**: Use Vercel Speed Insights

## Alternative: Deploy to Netlify

1. Connect GitHub repository
2. Build command: `npm run build`
3. Publish directory: `.next`
4. Add environment variables
5. Deploy

## Troubleshooting Deployment

### Build Fails
- Check build logs in Vercel
- Verify all dependencies in package.json
- Test `npm run build` locally

### Environment Variables Not Working
- Ensure variables start with `NEXT_PUBLIC_`
- Re-deploy after adding variables
- Check variable scope (Production/Preview)

### Images Not Loading
- Add TMDB image domain to next.config.js
- Verify image URLs are correct
