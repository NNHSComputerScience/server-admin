# Move the school store to the new development server

This puts the new Next.js store at `https://schoolstoredev.nnhsse.org`, with the legacy store's items, orders and staff list. It replaces the server steps in the store's own `docs/next-port/cutover.md`.

The legacy store's database is only read, never changed. To go back, see the end of this page.

**Before you start:** the new development server is finished, including step 10 of [Build a server](server-setup.md).

## 1. Get a build on GitHub

In the `school-store` repo:

1. Merge pull request #81 into `next-port`. It adds `.github/workflows/build.yml`, a copy of `app-workflow/build.yml` from this repo that builds `next-port` instead of `main`. When `next-port` merges into `main`, change that line back to `branches: [main]`.
2. Open the repo's **Actions** tab. When the build is green, **Releases** shows `build-1`.

## 2. Google sign-in

In the Google Cloud console, open the new store's OAuth client:

- Add this redirect address: `https://schoolstoredev.nnhsse.org/api/auth/callback/google`
- On the consent screen, the publishing status must be **In production**. While it says Testing, students are refused.

## 3. Database access

In Atlas, open the store's project, **Network Access**, and add the new server's Elastic IP.

## 4. Settings

On the new development server:

```sh
mkdir -p /srv/apps/school-store/shared
nano /srv/apps/school-store/shared/settings.env
```

```sh
# The legacy MONGO_URI, with the new database name, school-store, after the host
MONGODB_URI=mongodb+srv://<user>:<password>@<cluster host>/school-store?retryWrites=true&w=majority
# openssl rand -base64 32
AUTH_SECRET=
AUTH_GOOGLE_ID=
AUTH_GOOGLE_SECRET=
AUTH_TRUST_HOST=true
# Without this line, Google sign-in tries to come back to "localhost" and fails
AUTH_URL=https://schoolstoredev.nnhsse.org
EMAIL_USER=napervillenorthschoolstore@gmail.com
# The 16-character Gmail app password
EMAIL_PASSWORD=
# log prints emails instead of sending them. Step 8 changes it.
EMAIL_MODE=log
# openssl rand -hex 24
CRON_SECRET=
```

## 5. Stop the legacy store

On the **old** development server, where pm2 does need `sudo`:

```sh
sudo pm2 stop schoolStoreDev
sudo pm2 save
```

This also stops its reminder emails, so students can't get two.

## 6. Install the new store and copy the data

On the new server:

```sh
deploy school-store
cd /srv/apps/school-store/current
npx tsx scripts/migrate-from-legacy.ts --from test --to school-store --dry-run
```

The dry run writes nothing. If its totals look right, run it for real and check the result:

```sh
npx tsx scripts/migrate-from-legacy.ts --from test --to school-store
npx tsx scripts/check-production.ts
```

Fix anything marked PROBLEM. A warning that `EMAIL_MODE` is `log` is expected for now.

## 7. Switch the web address

1. In DreamHost, delete the `schoolstoredev` record. Add an **A** record with the new server's Elastic IP, or a **CNAME** to a name that has it, such as `se-dev.nnhsse.org`. A CNAME's value must be a name, never an IP address, and the CNAME can't share its name with any other record.
2. Wait a few minutes, then on the new server:

   ```sh
   add-site school-store
   ```

   If DNS hasn't changed yet, it says so and stops. Wait, and run it again.

## 8. Try it

At `https://schoolstoredev.nnhsse.org`:

- [ ] Sign in with Google as an admin. The dashboard opens.
- [ ] Items and orders match the migration report.
- [ ] Add a pickup time in **Dashboard → Pickup times**. The legacy store had none, so checkout has no times to offer until you do.
- [ ] Place an order, check it off, and see the stock drop.
- [ ] Upload an item photo from a phone.

Then turn on email. Change `EMAIL_MODE` to `send` in `settings.env`, and:

```sh
pm2 restart school-store
```

- [ ] Place another order. The confirmation email arrives.
- [ ] Delete the test orders.

## 9. Schedule the reminders and automatic updates

```sh
( umask 077; grep '^CRON_SECRET=' /srv/apps/school-store/shared/settings.env |
  sed 's/^CRON_SECRET=/Authorization: Bearer /' > ~/.school-store-cron-header )
crontab -e
```

Add these two lines:

```
*/5 * * * * curl -fsS -X POST -H @$HOME/.school-store-cron-header http://127.0.0.1:8087/api/cron/pickup-reminders > /dev/null
*/5 * * * * /usr/local/bin/deploy --auto >> /srv/apps/deploy.log 2>&1
```

Test the reminders once by hand. It should print something like `{"checked":0,"sent":0}`:

```sh
curl -fsS -X POST -H @$HOME/.school-store-cron-header http://127.0.0.1:8087/api/cron/pickup-reminders
```

From now on, a merge into `next-port` reaches the server within about five minutes of its build finishing.

## Going back

1. In DreamHost, point `schoolstoredev` at the old server again.
2. On the old server: `sudo pm2 start schoolStoreDev && sudo pm2 save`
3. On the new server, remove the reminder line with `crontab -e`, and run `pm2 stop school-store && pm2 save`.

Orders placed in the new store aren't in the legacy one, so re-enter any real ones by hand.
