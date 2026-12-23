# Server administration

How the software engineering apps get from GitHub to our two AWS servers. This repo is public: never put a password, key or connection string in it.

- [Build a server](docs/server-setup.md)
- [Move the school store](docs/school-store-move.md)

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

## What is here

| Folder | Holds |
| --- | --- |
| `apps/dev`, `apps/prod` | One file per app: its repo, port and web address |
| `scripts` | `deploy`, and `add-site`, which connects a web address with HTTPS |
| `nginx` | The templates `add-site` fills in |
| `app-workflow` | The build file to copy into each Next.js app's repo |
