# Lesson 3 – Ubuntu Deployment (Next.js)

## Goal
Deploy the Next.js app to an Ubuntu server and expose it via Nginx.

## Environment
- Ubuntu 22.04
- Node.js (LTS via nvm)
- Next.js 16 (App Router)
- Nginx reverse proxy

## Build Steps
```bash
npm ci
npm run lint
npm run build
Runtime
App runs on port 3000

Started with:

bash
Copy code
npm run start -- -p 3000
Nginx
Reverse proxy from port 80 → 127.0.0.1:3000

Config file:

swift
Copy code
/etc/nginx/sites-available/next-scientist-poetry-hub
Verification
Local server test:

bash
Copy code
curl -I http://127.0.0.1:3000
Public access:

cpp
Copy code
http://140.82.20.226
Notes
This lesson establishes the baseline production deployment.
Process managers (PM2/systemd) and HTTPS will be handled in later lessons.

markdown
Copy code

