# Cloudflare Pages Deployment Guide

## Prerequisites

- Cloudflare account
- GitHub repository connected to Cloudflare Pages
- OpenAI API key with ChatKit access
- ChatKit Workflow ID

## Deployment Steps

### 1. Connect Repository to Cloudflare Pages

1. Go to [Cloudflare Dashboard](https://dash.cloudflare.com/)
2. Navigate to **Pages**
3. Click **Create a project**
4. Select **Connect to Git** and choose your repository: `alexpihq/chatkit`

### 2. Configure Build Settings

Set the following in Cloudflare Pages:

- **Framework preset**: `Next.js`
- **Build command**: `npm run build:cloudflare`
- **Build output directory**: `.vercel/output/static`
- **Node.js version**: `18` or higher

### 3. Set Environment Variables

Add these environment variables in Cloudflare Pages settings:

| Variable Name | Value | Notes |
|--------------|-------|-------|
| `OPENAI_API_KEY` | `sk-...` | Your OpenAI API key |
| `NEXT_PUBLIC_CHATKIT_WORKFLOW_ID` | `wf_...` | Your ChatKit workflow ID |
| `NODE_ENV` | `production` | Set to production |
| `CHATKIT_API_BASE` | `https://api.openai.com` | (Optional) Custom API base URL |

### 4. Deploy

1. Click **Save and Deploy**
2. Wait for the build to complete
3. Your app will be live at `https://<project-name>.pages.dev`

## Troubleshooting

### Build fails

- Check that Node.js version is 18 or higher
- Verify build command is `npm run build:cloudflare`
- Check build logs for specific errors

### App doesn't work after deployment

- Verify all environment variables are set correctly
- Check that `OPENAI_API_KEY` has ChatKit access
- Verify `NEXT_PUBLIC_CHATKIT_WORKFLOW_ID` is correct
- Check browser console for errors
- Review Cloudflare Pages function logs

### Session creation fails

- Verify API key permissions
- Check workflow ID is correct and active
- Review network tab in browser DevTools

## Local Preview

To preview the Cloudflare build locally:

```bash
npm run build:cloudflare
npm run preview:cloudflare
```

## Notes

- The app uses Edge Runtime for optimal performance on Cloudflare
- Environment variables prefixed with `NEXT_PUBLIC_` are exposed to the browser
- Keep `OPENAI_API_KEY` secret and never expose it to the client

