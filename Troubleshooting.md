# Troubleshooting

All commands from `~/aa-docker` unless stated. Prefix with `sudo` if not in the docker group.

## Is it up?
```bash
docker compose ps --format '{{.Name}}\t{{.Status}}'   # anything "Restarting" = problem
curl -sI https://auth.taylr.space | head -1           # expect 302
free -h && df -h /                                     # memory / disk
```

## Logs
```bash
docker compose logs --tail 50 allianceauth_gunicorn    # web app
docker compose logs --tail 50 allianceauth_worker      # task workers
docker compose logs --tail 50 proxy                    # NPM / SSL
docker compose logs -f --tail 0 2>&1 | grep -iE "error|traceback|critical"   # live errors only
```

## Common fixes
| Symptom | Fix |
|---|---|
| 502 Bad Gateway | `docker compose restart nginx` |
| Container crash-looping | `docker compose logs <service> --tail 30`. The last traceback line names the cause |
| `.env` changes not applied | `docker compose --env-file=.env up -d --force-recreate` then restart nginx |
| SSO "redirect URL does not match" | Check `AUTH_SUBDOMAIN=auth`, `DOMAIN=taylr.space`, `PROTOCOL=https://` in `.env` |
| SSO "Client could not be found" | EVE SSO app deleted. Re-register at developers.eveonline.com and update `.env` |
| SSL cert won't issue | `docker compose exec proxy tail -30 /data/logs/letsencrypt.log` (max 5 failures/hour) |
| `docker.sock: permission denied` | Use `sudo`, or `sudo usermod -aG docker $USER` and re-login |

## Tasks / Celery
```bash
docker compose exec allianceauth_worker celery -A myauth inspect ping       # workers alive?
docker compose exec auth_mysql sh -c 'mariadb -uroot -p"$MYSQL_ROOT_PASSWORD" -N -e \
  "SELECT TIMESTAMPDIFF(MINUTE, MAX(last_run_at), UTC_TIMESTAMP()) FROM alliance_auth.django_celery_beat_periodictask"'
# ↑ minutes since beat last scheduled anything; >30 = beat is stuck
```

## Django management
```bash
docker compose exec allianceauth_gunicorn bash -c "python manage.py <command>"
# migrate | collectstatic --noinput | changepassword <user> | createsuperuser | check
```
(`auth` alias only works in an interactive shell: `docker compose exec allianceauth_gunicorn bash`)

## Resources
```bash
docker stats --no-stream --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}"
docker system df                                       # docker disk usage
docker image prune -f                                  # clear dangling images after rebuilds
```

## Restart levels (least → most disruptive)
1. `docker compose restart <service>`
2. `docker compose up -d --force-recreate`
3. `sudo systemctl restart docker`
4. `sudo reboot` (stack auto-starts)