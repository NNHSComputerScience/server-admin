# Move the apps to the new production server

Move one app at a time, and finish it before starting the next. Each address is offline for a few minutes while DNS changes, so do this when school is out.

To go back at any point, point that app's DNS record at the old server and run `sudo pm2 start <old name>` there.

**Before you start:** the new production server is finished, including step 10 of [Build a server](server-setup.md).

| Order | App | Old server | Old pm2 name | Address |
| --- | --- | --- | --- | --- |
| 1 | `class` | production | none (files only) | `class.nnhsse.org` |
| 2 | `classroom-leds` | production | `classroomLEDsNode` | `classroomleds.nnhsse.org` |
| 3 | `music-server` | production | `musicServer` | `musicserver.nnhsse.org` |
| 4 | `intelligent-grouping` | production | `intelligentGrouping` | `intelligentgrouping.nnhsse.org` |
| 5 | `half-caf` | production | `halfCaf` | `nnhshalfcaf.com` |
| 6 | `busapp` | production | `busapp` | `busapp.nnhsse.org` |
| 7 | `peer-tutor-legacy` | development | `peerTutorDev` | `peertutordev.nnhsse.org` |

## 1. Fix two apps on GitHub

**Music server.** A fresh install no longer compiles, because one package moved on without it. In the `music-server` repo:

1. Run `npm install --save-dev @types/node@18`.
2. Delete the `package-lock.json` line from `.gitignore`, so everyone gets the same packages.
3. Commit `package.json`, `package-lock.json` and `.gitignore` to `main`.

**Intelligent grouping.** It prints its database password to the log each time it starts. In `index.js`, delete this line and commit to `main`:

```js
console.log(connectionStr);
```

## 2. Let the new server reach the databases

In Atlas, open the project for each app that has a database (music server, intelligent grouping, Half Caf, bus app, peer tutor). Under **Network Access**, add the new server's Elastic IP. Leave the old address there for now.

## 3. Check Half Caf's addresses

On the old production server:

```sh
sed -n 1,8p /etc/nginx/sites-enabled/halfCaf
```

If `server_name` lists a second address, such as `www.nnhshalfcaf.com`, add it to `apps/prod/half-caf.conf` in this repo, and then update the copy on the new server with `git -C ~/server-admin pull`:

```sh
ALIASES="www.nnhshalfcaf.com"
```

## 4. Name the servers on your computer

This lets you copy settings straight from one server to the other, without saving secrets on your computer. Add this to `~/.ssh/config` on your Mac:

```
Host se-old-prod
  HostName <old production address>
  User ubuntu
  IdentityFile <path to the old key>
Host se-old-dev
  HostName <old development address>
  User ubuntu
  IdentityFile <path to the old key>
Host se-prod
  HostName <new production Elastic IP>
  User ubuntu
  IdentityFile <path to the new key>
```

For the old servers, use the public IP addresses from the AWS console, because the web addresses are about to change. Connect to each one once, such as `ssh se-prod`, to check it.

## 5. Copy the settings and files

In a terminal on your Mac:

```sh
copy_settings() {
  ssh "$1" "cat ~/$2/.env" | ssh se-prod "mkdir -p /srv/apps/$3/shared && umask 077 && cat > /srv/apps/$3/shared/settings.env && wc -l /srv/apps/$3/shared/settings.env"
}
copy_settings se-old-prod music-server music-server
copy_settings se-old-prod intelligent-grouping intelligent-grouping
copy_settings se-old-prod half-caf half-caf
copy_settings se-old-prod busapp busapp
copy_settings se-old-dev peer-tutor peer-tutor-legacy
```

Each line should report at least a few lines copied, never 0. Then the class pages and the LED scenes:

```sh
ssh se-old-prod 'tar czf - -C ~ class' | ssh se-prod 'tar xzf - -C /srv/sites && chmod -R a+rX /srv/sites/class'
ssh se-old-prod 'cd ~/classroomLEDs/server/routes && tar czf - leds*' | ssh se-prod 'mkdir -p /srv/apps/classroom-leds/shared/routes && tar xzf - -C /srv/apps/classroom-leds/shared/routes'
```

Don't change LED scenes on the old server after this. If someone does, run the last line again before step 6.

## 6. Move each app

`class` has no app to deploy: do only parts 3-5 for it.

1. **New server:** `deploy <app>`. It should end with "is running". If it doesn't, stop here; the old app is still serving everyone.
2. **Old server:** `sudo pm2 stop <old pm2 name>`.
3. **DreamHost:** delete the address's record. Add an **A** record with the new server's Elastic IP, or a **CNAME** to a name that has it, such as `se-prod.nnhsse.org`. A CNAME's value must be a name, never an IP address, and the CNAME can't share its name with any other record.
4. **New server**, a few minutes later: `add-site <app>`. If DNS hasn't changed yet, it says so. Wait, and run it again.
5. **Check it** with the list below before starting the next app.

- [ ] **Class:** the page opens.
- [ ] **Classroom LEDs:** `https://classroomleds.nnhsse.org/leds` shows the current scenes. Run `pm2 logs classroom-leds --lines 20 --nostream` for errors, and see that the lights still follow the schedule.
- [ ] **Music server:** sign in, open a class, and play a song.
- [ ] **Intelligent grouping:** sign in, and a class and its groups appear.
- [ ] **Half Caf:** sign in, place an order, and see it appear on the barista page without reloading.
- [ ] **Bus app:** open it in two windows, change a bus as an admin, and see the other window update without reloading. Change it back.
- [ ] **Peer tutor:** sign in as a lead, and open the attendance page.

## 7. After the last app

On both old servers, save the list so the stopped apps stay stopped after a reboot:

```sh
sudo pm2 save
```

Then **change intelligent grouping's database password**, since old logs contain it. In Atlas, edit the database user's password. On the new server, update `DBPASS` in `/srv/apps/intelligent-grouping/shared/settings.env`, and run `pm2 restart intelligent-grouping`.

To change the LED scenes from now on, copy the one you want over the live file:

```sh
cd /srv/apps/classroom-leds/shared/routes
cp leds.finals leds.json
```

## 8. Two weeks later

If nothing has gone wrong:

1. Save the current graduation ticketing app's two settings files somewhere private, in case the rewrite isn't ready: `~/graduation-ticketing/.env` and, if it exists, `~/graduation-ticketing/receivescan/.env` on the old development server.
2. In the AWS console, **stop** both old servers. Wait a few more days, and then **terminate** them. A stopped server still costs a little for its disk.
3. In Atlas, remove the old servers' addresses.
4. In DreamHost, delete the records nothing uses: `devlogs`, `busappdev`, `flldev`, `deptscheduledev`, `gradticketdev`, `gradticketadmindev`, `ctecertificates` and `dev.nnhshalfcaf.com`.
