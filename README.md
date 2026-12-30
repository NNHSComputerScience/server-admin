# Server administration

How the software engineering apps get from GitHub to our two AWS servers. This repo is public: never put a password, key or connection string in it.

- [Build a server](docs/server-setup.md)
- [Move the school store](docs/school-store-move.md)
- [Move peer tutoring](docs/peer-tutor-move.md): the test site now, the cutover later
- [Move the apps to the new production server](docs/move-production.md)

## How it works

1. A merge on GitHub builds the app there, not on our servers.
2. The development server checks for new builds every five minutes and installs them.
3. On production, a teacher installs a build by hand.
4. If a new version doesn't answer, the server goes back to the previous one by itself.

## Common tasks

Run these on the server, as `ubuntu`. Never type `sudo pm2`.

| To | Type |
| --- | --- |
| Install the newest version | `deploy school-store` |
| Install one particular build | `deploy school-store build-41` |
| Go back one version | `deploy --rollback school-store` |
| See what is running | `deploy --status` |
| Read an app's log | `pm2 logs school-store --lines 100 --nostream` |
| Restart an app | `pm2 restart school-store` |
| Change an app's settings | `nano /srv/apps/school-store/shared/settings.env`, then restart it |
| Get the latest copy of this repo | `git -C ~/server-admin pull` |

## Servers

| Name | Size | Elastic IP |
| --- | --- | --- |
| `se-dev` | `t3.small` | 3.130.96.3 |
| `se-prod` | `t3.medium` | not built yet |


## Apps

| App | Server | Port | Address |
| --- | --- | --- | --- |
| `school-store` | development | 8087 | `schoolstoredev.nnhsse.org` |
| `peer-tutor` | development | 8089 | `peertutornextdev.nnhsse.org` (test site) |
| `busapp` | production | 5182 | `busapp.nnhsse.org` |
| `half-caf` | production | 8088 | `nnhshalfcaf.com` |
| `intelligent-grouping` | production | 8080 | `intelligentgrouping.nnhsse.org` |
| `music-server` | production | 3030 | `musicserver.nnhsse.org` |
| `classroom-leds` | production | 3000 | `classroomleds.nnhsse.org` |
| `peer-tutor-legacy` | production | 8082 | `peertutordev.nnhsse.org` |
| `peer-tutor` | production, from cutover | 8089 | `peertutor.nnhsse.org` |
| `class` | production | none | `class.nnhsse.org` (files in `/srv/sites/class`) |

## What is here

| Folder | Holds |
| --- | --- |
| `apps/dev`, `apps/prod` | One file per app: its repo, port and web address |
| `scripts` | `deploy`, and `add-site`, which connects a web address with HTTPS |
| `nginx` | The templates `add-site` fills in |
| `app-workflow` | The build file to copy into each Next.js app's repo |
