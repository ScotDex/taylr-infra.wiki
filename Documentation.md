Documentation references for server maintenance. 


## References

### Alliance Auth
- [Alliance Auth documentation](https://allianceauth.readthedocs.io/)
- [Docker installation guide](https://allianceauth.readthedocs.io/en/latest/installation-containerized/docker.html)
- [Source & release notes (GitLab)](https://gitlab.com/allianceauth/allianceauth/-/releases)
- [django-esi](https://gitlab.com/allianceauth/django-esi): ESI client used by AA (v10 from AA 5.5.0)

### Plugins
- [CorpTools (GitHub)](https://github.com/Solar-Helix-Independent-Transport/allianceauth-corp-tools) · [PyPI](https://pypi.org/project/allianceauth-corptools/)
- [django-eveonline-sde (PyPI)](https://pypi.org/project/django-eveonline-sde/): EVE static data, required by CorpTools
- [django-modeltranslation](https://django-modeltranslation.readthedocs.io/): required by eve_sde (must be first in `INSTALLED_APPS`)

### EVE Online
- [EVE Developers portal](https://developers.eveonline.com/): SSO application & scopes

### Infrastructure
- [Nginx Proxy Manager](https://nginxproxymanager.com/)
- [Let's Encrypt rate limits](https://letsencrypt.org/docs/rate-limits/)
- [Docker Compose](https://docs.docker.com/compose/)
- [Docker json-file log rotation](https://docs.docker.com/engine/logging/drivers/json-file/)
- [docker-autoheal](https://github.com/willfarrell/docker-autoheal)
- [MariaDB dump](https://mariadb.com/kb/en/mariadb-dump/)
- [Ubuntu automatic security updates](https://help.ubuntu.com/community/AutomaticSecurityUpdates)
- [AWS burstable instances (T3 CPU credits)](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/burstable-performance-instances.html)
- [Cloudflare Pages](https://developers.cloudflare.com/pages/)

### Monitoring & Discord
- [healthchecks.io docs](https://healthchecks.io/docs/)
- [UptimeRobot](https://uptimerobot.com/)
- [Discord Developer Portal](https://discord.com/developers/applications) · [Docs](https://discord.com/developers/docs/intro)