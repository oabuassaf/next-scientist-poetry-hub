# Process Management (systemd) — Next Scientist Poetry Hub

This project runs as a systemd service on Ubuntu to ensure:
- background execution
- automatic restart on failure
- automatic start on reboot
- standard operational controls (start/stop/restart/status/logs)

## Service
- Unit file: `/etc/systemd/system/next-scientist-poetry-hub.service`
- Runs as: `www-data`
- Working dir: `/var/www/next-scientist-poetry-hub/app`
- Port: `3000` (Nginx reverse proxy targets `127.0.0.1:3000`)

## Common Operations

### Status
```bash
sudo systemctl status next-scientist-poetry-hub --no-pager

Start / Stop / Restart
sudo systemctl start next-scientist-poetry-hub
sudo systemctl stop next-scientist-poetry-hub
sudo systemctl restart next-scientist-poetry-hub

Enable/Disable on boot
sudo systemctl enable next-scientist-poetry-hub
sudo systemctl disable next-scientist-poetry-hub

Logs (last 200 lines)
sudo journalctl -u next-scientist-poetry-hub -n 200 --no-pager

Follow logs (live)
sudo journalctl -u next-scientist-poetry-hub -f

Verification Checklist
App and proxy working

Service running:

sudo systemctl status next-scientist-poetry-hub --no-pager


Expect: Active: active (running)

Port open locally:

sudo ss -ltnp | grep ':3000' || true


Expect: a node/next process bound to 127.0.0.1:3000 (or *:3000)

Nginx proxy returns 200:

curl -I http://127.0.0.1/


Expect: HTTP/1.1 200 OK

Reboot persistence (optional test)

Reboot:

sudo reboot


After reconnect:

sudo systemctl status next-scientist-poetry-hub --no-pager
curl -I http://127.0.0.1/

Notes

Do not run npm run start in a foreground SSH session for production.

Build before starting production:

npm run build
sudo systemctl restart next-scientist-poetry-hub


EOF


**Why this step exists:** production needs a runbook so you (or anyone) can operate the service consistently.

✅ After running it, paste:

```bash
ls -la docs && sed -n '1,40p' docs/process.md


