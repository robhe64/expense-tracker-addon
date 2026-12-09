# Expense Tracker

Single-user expense tracker with Sankey diagrams. The add-on is its own Tailscale node and publishes the app as
**HTTPS on port 443** of a MagicDNS name, for example `https://expenses.<tailnet>.ts.net`. No host port is published by
default, so the app is not reachable from your home network, only from your tailnet. Tailscale Serve is used, never
Funnel: nothing is exposed to the internet.

## First start

1. In the Tailscale admin console: enable **MagicDNS** and **HTTPS certificates** (DNS settings).
2. In the ACL policy, declare a tag: `"tagOwners": {"tag:expense-tracker": ["<your-login>"]}`. Optionally add an ACL
   rule so only your own devices may reach `tag:expense-tracker:443`.
3. Settings → Keys → generate an **auth key**: tagged `tag:expense-tracker`, non-ephemeral, reusable not needed.
4. Set the options `tailscale_hostname` (pick a neutral name: certificate names are public in Certificate Transparency
   logs) and `tailscale_authkey`, then start the add-on.
5. Open `https://<hostname>.<tailnet>.ts.net` from a device with Tailscale connected and install the PWA.
6. Remove the auth key from the options. The node identity is kept in `/data/tailscale` and survives restarts and
   updates. The key is only needed again if that folder is lost.

The add-on log shows `publishing http://127.0.0.1:8080 as HTTPS on port 443` when this worked. The command used is:

```
tailscale serve --bg --https=443 http://127.0.0.1:8080
```

## Options

| Option | Meaning |
|---|---|
| `timezone` | Scheduling and "today". Default `Europe/Brussels`. |
| `backup_time` | Nightly snapshot time (`HH:mm`). |
| `local_retention_days` | Snapshots kept in `/data/backups` (plus the first of each month for 12 months). |
| `onedrive_enabled`, `onedrive_remote`, `onedrive_retention_days` | Off-device upload with rclone, see below. |
| `tailscale_enabled` | Run the Tailscale node. Turn off only if you use the LAN fallback port. |
| `tailscale_hostname` | Node name. |
| `tailscale_authkey` | First start only. |
| `allowed_tailscale_logins` | Optional allow-list, for example `["me@example.com"]`. Empty = any tailnet user. |
| `access_password` | Optional HTTP Basic password for the LAN fallback port. |

## Optional LAN fallback port

Network tab → set a host port for `8080/tcp`. The app is then served as plain HTTP at `http://<pi-ip>:<port>`:
no PWA install, no caching, and anyone on your network can reach it. If you enable it, **set `access_password`** and do
not rely on `allowed_tailscale_logins` (the `Tailscale-User-Login` header can be forged on that port).

## OneDrive backups

Nightly the app writes a verified, gzipped SQLite snapshot to `/data/backups`. With `onedrive_enabled` it uploads it with
`rclone` using `/config/rclone.conf` (on the HA host: `/addon_configs/<hash>_expense_tracker/rclone.conf`, the `<hash>` being the repository prefix you see in that folder). Create the
remote (preferably with `crypt`) on a desktop and copy the file over. See `setup/RCLONE.md` in the repository for the
step-by-step guide.

## Restore

Stop the add-on, replace `/data/expenses.db` with a snapshot (`gunzip`), delete `expenses.db-wal` and `expenses.db-shm`,
start the add-on. Or use **Settings → Data → Import** with a JSON export.

## Notes

- Home Assistant stops the add-on while it makes its own backup (`backup: cold`), so `/data` is consistent. Copy HA's
  backups off the device too. They contain the Tailscale node identity and `rclone.conf`: treat them as credentials.
- Data is stored unencrypted on the Pi. Run HAOS from an SSD or NVMe, not an SD card.
