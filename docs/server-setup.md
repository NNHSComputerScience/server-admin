# Build a server

Use these steps to build the development server and the production server. Do the whole page once for each.

Nothing here touches the current servers. Lines in `<angle brackets>` are yours to replace. Keep secrets, key files and connection strings out of this repo.

| Setting | Development | Production |
| --- | --- | --- |
| Name | `se-dev` | `se-prod` |
| Type | `t3.small` | `t3.medium` |
| Disk | 20 GB, gp3 | 20 GB, gp3 |
| System | Ubuntu Server 24.04 LTS, 64-bit (x86) | the same |

## 1. Record what the current server does

Run this on the **current** server, before building its replacement. It only reads.

```sh
echo "== system"; lsb_release -ds; node -v; timedatectl | grep "Time zone"; free -h; df -h /
echo "== pm2 lists"; ps -eo user,args | grep "[G]od Daemon"
echo "== apps"; sudo pm2 jlist 2>/dev/null | tail -n 1 | node -e '
const a=JSON.parse(require("fs").readFileSync(0,"utf8"));
for(const p of a){const e=p.pm2_env;console.log([p.name,"pid "+p.pid,e.status,"restarts "+e.restart_time,Math.round(p.monit.memory/1048576)+"MB",e.pm_cwd,"watch "+Boolean(e.watch)].join(" | "))}'
echo "== code"; for d in ~/*/; do [ -d "$d/.git" ] && echo "$d $(git -C "$d" remote get-url origin | sed 's#//[^/@]*@#//#') $(git -C "$d" log -1 --format='%h %cs') $(git -C "$d" branch --show-current) changed:$(git -C "$d" status --porcelain | wc -l)"; done
echo "== ports"; sudo ss -ltnp | awk '{print $4,$6}'
echo "== nginx"; sudo grep -rnE "^[^#]*(server_name|proxy_pass|Upgrade)" /etc/nginx/sites-enabled
echo "== cron"; crontab -l; sudo crontab -l
```

Save the output somewhere private. It is the starting point for the app list. Check three things:

- **Time zone.** New Ubuntu servers use UTC. The bus app clears each day's changes at 6:00 *server time*, which is midnight in Naperville only if the server is on UTC. If the current server shows something else, tell whoever is moving the bus app.
- **pm2 lists.** The "pm2 lists" part should show one line, for `root`. A second line for `ubuntu` means some apps are managed separately and are missing from the output.
- **Cron jobs.** Each app's `git pull` line should appear at the end of the output.

## 2. Launch the instance (AWS console)

1. Open EC2 in the region the current servers use, and choose **Launch instance**.
2. Enter the name, system, type and disk from the table above.
3. Key pair: create a new one for these servers. Store the `.pem` file where the school keeps shared credentials, not only on one laptop.
4. Security group, inbound rules:
   - SSH (22): only the addresses you work from, such as school and home
   - HTTP (80) and HTTPS (443): anywhere

   Open no other ports. Apps are reached only through nginx.
5. **Advanced details**, **Credit specification**: choose **Standard**. The default, Unlimited, can bill extra when an app uses the processor heavily for a long time. Standard slows the server down instead.
6. Launch it.

## 3. Give it a permanent address

1. EC2, **Elastic IPs**, **Allocate**.
2. Select the new address, **Actions**, **Associate**, and pick the instance.
3. Record the address in the app list.

The address now stays the same when the server is stopped or resized. Don't change any app's DNS yet. That happens when each app moves.

Connect from your computer:

```sh
chmod 400 <key>.pem
ssh -i <key>.pem ubuntu@<elastic IP>
```

## 4. Install the software

```sh
sudo apt update && sudo apt upgrade -y

# Node 24
curl -fsSL https://deb.nodesource.com/setup_24.x | sudo -E bash -
sudo apt install -y nodejs nginx certbot git unattended-upgrades bind9-dnsutils

# pm2 keeps the apps running; logrotate keeps logs from filling the disk
sudo npm install -g pm2
pm2 install pm2-logrotate
pm2 set pm2-logrotate:max_size 10M
pm2 set pm2-logrotate:retain 7
```

**From here on, never type `sudo pm2`.** Apps run as `ubuntu`, so a bug in a student's app can't act as root. `sudo pm2` would start a second, separate list.

Make pm2 start after a reboot:

```sh
pm2 startup systemd
```

It prints one command that begins with `sudo env PATH=`. Copy that command, run it, and then run:

```sh
pm2 save --force
```

## 5. Add swap

Swap is disk space the server uses when memory runs out. It is slow, but it keeps one hungry app from getting others killed.

```sh
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

Run this block only once: the last line adds to a file each time.

## 6. Make the app folders

```sh
sudo mkdir -p /srv/apps /srv/sites
sudo chown ubuntu:ubuntu /srv/apps /srv/sites
```

Each app gets its own folder in `/srv/apps`, with its versions, its settings and any files it saves kept apart. `/srv/sites` holds sites that are only files, such as `class.nnhsse.org`.

## 7. Give the second teacher access

Ask for his or her **public** key (the file ending in `.pub`), and add it as one line:

```sh
echo '<the public key>' >> ~/.ssh/authorized_keys
```

Each teacher uses a separate key, so one can be removed without affecting the other. Add the address she or he works from to the security group too.

## 8. Set a spending alert (once per AWS account)

AWS console, **Billing and Cost Management**, **Budgets**: create a monthly cost budget for the agreed amount, with an email at 80%.

## 9. Check it

```sh
node -v                          # v24 and something
free -h                          # Swap: 2.0Gi
systemctl is-active nginx        # active
systemctl is-enabled pm2-ubuntu  # enabled
```

Open `http://<elastic IP>` in a browser. You should see the nginx welcome page.

Then restart the server with `sudo reboot`, wait a minute, connect again, and rerun the four checks. The server is ready when they all still pass.

## 10. Install the deployment commands

This needs the `server-admin` repo to be on GitHub. Use `dev` or `prod` on the first line:

```sh
echo dev > /srv/apps/server-name
git clone https://github.com/NNHSComputerScience/server-admin.git ~/server-admin
sudo ln -s ~/server-admin/scripts/deploy ~/server-admin/scripts/add-site /usr/local/bin/
deploy --status
```

`deploy --status` lists this server's apps. They say NOT ANSWERING until each one is deployed.
