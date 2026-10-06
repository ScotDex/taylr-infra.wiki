# Ownership & Responsibilities

Who controls what. Update this whenever anything changes hands.

## Owners

| Asset | Owner | Role | Access method |
|---|---|---|---|
| Server administration (EC2, Docker stack) | **Gillen** | Operator | SSH key |
| EVE SSO application registration | **Dexomus Viliana** | Registrant | developers.eveonline.com (personal EVE account) |
| AWS account & billing | **<CEO>** | Account owner | AWS console |
| Domain `taylr.space` & DNS (Route 53) | **<CEO>** | Registrant | AWS console |
| Landing page (Cloudflare Pages) | Maintainer | Cloudflare account |
| Discord bot | Developer | Discord Developer Portal |
| Monitoring (UptimeRobot) | Maintainer | Personal accounts |
| This repository | **<org>** | Org owners | GitHub |
| Day-to-day auth admin (groups, members, audits) | **Staff / Directors** | Admins | Own EVE SSO login + permissions |

## Escalation
| Problem | Contact |
|---|---|
| Site down, errors, upgrades | Dexomus Viliana |
| Billing, instance resize, security group / firewall changes | <CEO> |
| DNS changes | <CEO> |
| Member access, groups, permissions | Directors |

## Handover
If an owner steps down, transfer **before** they leave:

| Asset | Transfer method | Impact |
|---|---|---|
| Server access | Add new admin's SSH public key, remove old one | None |
| EVE SSO app | New owner registers a new app and swaps `ESI_SSO_CLIENT_ID` / `ESI_SSO_CLIENT_SECRET` in `.env` | ⚠️ **All member tokens are invalidated: everyone must re-add characters** |
| Cloudflare Pages | Add new owner as account member | None |
| Discord bot | Add to a Developer Portal team | None |
| Monitoring | Recreate under new owner, or share login | Brief alerting gap |