# 🚀 Railway Deployment Guide

## Quick Start

### Prerequisites
- [Railway CLI](https://docs.railway.app/guides/cli) installed
- GitHub account with this repo pushed
- Telegram Bot Token (from @BotFather)

### Method 1: Deploy via Railway Dashboard (Recommended)

1. **Go to Railway Dashboard**
   - Login at https://railway.app
   - Click "New Project"
   - Select "Deploy from GitHub"
   - Connect your GitHub account and select this repo

2. **Set Environment Variables**
   ```
   TELEGRAM_BOT_TOKEN=your_bot_token_here
   NODE_ENV=production
   CORS_ORIGIN=https://your-domain.com
   PORT=3000
   ```

3. **Deploy**
   - Click "Deploy"
   - Railway will automatically:
     - Build the Docker image
     - Deploy to their servers
     - Assign a public URL

4. **Get Your Public URL**
   - Railway will show you: `https://yourapp.up.railway.app`
   - Use this as your webhook URL in Telegram bot settings

### Method 2: Deploy via Railway CLI

```bash
# Login to Railway
railway login

# Create new project
railway init

# Set environment variables
railway variable set TELEGRAM_BOT_TOKEN your_bot_token
railway variable set NODE_ENV production

# Deploy
railway up
```

### Method 3: Deploy via Docker Hub (Advanced)

```bash
# Build image
docker build -t yourusername/bigbasket-miniapp .

# Push to Docker Hub
docker push yourusername/bigbasket-miniapp

# In Railway Dashboard: Deploy from Docker Hub image
```

## Configuration for Telegram Bot

### Update Bot Webhook

```bash
curl -X POST https://api.telegram.org/botYOUR_BOT_TOKEN/setWebhook \
  -F "url=https://your-railway-domain/bot-webhook"
```

### Bot Commands Setup

```bash
curl -X POST https://api.telegram.org/botYOUR_BOT_TOKEN/setMyCommands \
  -H "Content-Type: application/json" \
  -d '{
    "commands": [
      {"command": "start", "description": "Start shopping"},
      {"command": "login", "description": "Login to BigBasket"},
      {"command": "help", "description": "Get help"}
    ]
  }'
```

## Performance Optimizations Included

✅ **Backend Optimizations:**
- Gzip compression middleware
- Request deduplication
- API instance caching
- Removed verbose logging
- Connection pooling
- Graceful shutdown

✅ **Frontend Optimizations:**
- Lazy image loading
- Virtual scrolling for product lists
- Debounced search (500ms)
- Batch rendering
- Efficient DOM manipulation

✅ **Database Optimizations:**
- Indexed queries
- Connection pooling
- Prepared statements

✅ **Infrastructure:**
- Multi-stage Docker build
- Alpine Linux base (25MB vs 900MB)
- Non-root user for security
- Health checks
- Automatic restart on failure

## Monitoring

### Check Logs
```bash
railway logs
```

### Monitor Performance
```bash
railway logs -f
```

### View Metrics
- CPU, Memory, Network in Railway Dashboard
- Target: <100ms API response time
- Target: <2s page load time

## Troubleshooting

### 500 Errors
```
railway logs | grep ERROR
```

### Slow Response
1. Check database queries: `NODE_ENV=development`
2. Check API logs
3. Verify compression is enabled
4. Check Railway resource limits

### Database Issues
```bash
# Reset database (WARNING: destructive)
railway exec npm run setup-db
```

### Telegram Webhook Issues
```bash
# Test webhook
curl -X POST https://api.telegram.org/botYOUR_BOT_TOKEN/getWebhookInfo
```

## Cost Optimization

Railway Pricing (as of 2024):
- **Free Tier**: $5/month credit (~600 hours)
- **Pro Plan**: Pay as you go (~$0.50 per 1M requests)

This app should run on free tier with moderate usage.

## Scaling

If you exceed free tier:

1. **Database**: Migrate to Railway Postgres
   ```bash
   railway add
   # Select Postgres
   ```

2. **Caching**: Add Redis
   ```bash
   railway add
   # Select Redis
   ```

3. **Load Balancing**: Railway auto-scales with multiple replicas
   ```
   Max Concurrency: 10 per instance
   ```

## Production Checklist

- [ ] Set `NODE_ENV=production`
- [ ] Configure CORS_ORIGIN for your domain
- [ ] Set strong Telegram bot token
- [ ] Enable Railway monitoring
- [ ] Set up error alerts
- [ ] Test webhook connection
- [ ] Verify database backups
- [ ] Test graceful shutdown
- [ ] Monitor first 24 hours

## Support

- Railway Docs: https://docs.railway.app
- Telegram Bot API: https://core.telegram.org/bots/api
- Issues: Check Railway dashboard logs first

---

**Deployment Status**: Ready to deploy ✅
**Estimated Deploy Time**: 2-3 minutes
**Estimated Monthly Cost**: $0-5 (free tier)
