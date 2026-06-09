# Production Deployment (VPS + pm2)

Quick pattern for deploying Next.js apps to a VPS with pm2 for auto-restart.

## Prerequisites
- VPS with Node.js and npm
- Project built with `npm run build` (production build)

## Full Deploy Sequence

```bash
# 1. Install pm2 globally
npm install -g pm2

# 2. Build for production
cd /root/apps/<project>
npm run build

# 3. Kill any existing dev server using port 3000
# (use process(action='kill') if running in background)

# 4. Start with pm2 (uses npm start → next start)
pm2 start npm --name "<project-name>" -- start

# 5. Verify
sleep 3 && pm2 status
curl -s http://localhost:3000/dashboard -o /dev/null -w "HTTP %{http_code}"

# 6. Persist across reboots
pm2 startup        # generates systemd init script
pm2 save           # saves current process list
```

## Access Check

```bash
# Get public IP
curl -4 -s ifconfig.me

# Test external access
curl -s http://<public-ip>:3000/dashboard -o /dev/null -w "HTTP %{http_code}"

# If unreachable, check:
ss -tlnp | grep 3000          # is it listening on *:3000?
ufw status                    # is firewall blocking?
```

## Deploying Updates

```bash
cd /root/apps/<project>
git pull
npm install           # if deps changed
npm run build
pm2 restart <project-name>
```

## Vercel Alternative

For Next.js, Vercel is often simpler (free HTTPS, auto-deploy). Requires:
```bash
npm install -g vercel
vercel login       # needs browser or --token <token>
cd /root/apps/<project>
vercel --prod       # deploy to production
```
