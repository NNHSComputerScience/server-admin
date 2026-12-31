# Move peer tutoring to the new servers

Peer tutoring is being rebuilt in Next.js, and it's moving off the old development server. Until the cutover, the Express app keeps serving leads and tutors at its current address:

| App | Server | Address | Data | When |
| --- | --- | --- | --- | --- |
| `peer-tutor`, the test site | `se-dev` | `peertutornextdev.nnhsse.org` | placeholder data, in the development Atlas project | [Part 1](#part-1-the-test-site), now |
| `peer-tutor-legacy`, the Express app | old development server, then `se-prod` | `peertutordev.nnhsse.org` | `test`, the live data | [Part 2](#part-2-move-the-legacy-app), with the other apps |
| `peer-tutor`, the live app | `se-prod` | `peertutor.nnhsse.org` | `peer-tutor`, copied from `test` | [Part 3](#part-3-cutover), when the team is ready |

- **Part 1** doesn't touch the legacy app.
- **Part 2** takes the legacy app offline for a few minutes while DNS changes.
- **Part 3** replaces it, but leaves it installed so you can switch back.

This page has the server steps. How the builds work, what each setting means and how the migration works are in `docs/next-port/deployment.md` and `docs/next-port/data-model.md` in the peer-tutor repo.

## Part 1: the test site

Every merge into `next-port` is installed here within about five minutes, with made-up data, so you and the team can try each feature before cutover.

**Before you start:** `se-dev` is finished, including step 10 of [Build a server](server-setup.md).

### 1. Web address

In DreamHost, add an **A** record for `peertutornextdev` with `se-dev`'s Elastic IP, or a **CNAME** to `se-dev.nnhsse.org`. The name is new, so nothing else changes. It takes effect while you do the next steps.

### 2. Google sign-in

In the Google Cloud console, open the new peer tutor's OAuth client: the one your laptop's `.env.local` uses, not the legacy app's.

- The redirect addresses include `https://peertutornextdev.nnhsse.org/api/auth/callback/google`.
- On the consent screen, the audience is **Internal**, or the publishing status is **In production**. While it says Testing, students are refused.

### 3. Database access

In Atlas, open the **development** project: the one with your `peer-tutor-next-dev` database, not the one with the live `test` database.

1. Under **Network Access**, add `se-dev`'s Elastic IP.
2. Under **Database Access**, add a user for the test site. Under **Specific Privileges**, give it `readWrite` on `peer-tutor-next-dev-testsite` only.

Don't add `se-dev` to the production project. The test site never needs real data.

### 4. Settings

On `se-dev`:

```sh
mkdir -p /srv/apps/peer-tutor/shared
nano /srv/apps/peer-tutor/shared/settings.env
```

```sh
# The user from step 3, the development project's cluster, and peer-tutor-next-dev-testsite after the host
MONGODB_URI=mongodb+srv://<user>:<password>@<cluster host>/peer-tutor-next-dev-testsite?retryWrites=true&w=majority
# openssl rand -base64 32
AUTH_SECRET=
# From the OAuth client in step 2
AUTH_GOOGLE_ID=
AUTH_GOOGLE_SECRET=
AUTH_TRUST_HOST=true
# Without this line, Google sign-in tries to come back to "localhost" and fails
AUTH_URL=https://peertutornextdev.nnhsse.org
# log prints emails instead of sending them. Keep it: the test site has no email account.
EMAIL_MODE=log
```

### 5. Install it and add the placeholder data

```sh
git -C ~/server-admin pull
deploy peer-tutor
```

It should end with "is running". Now load the made-up tutors, sessions and requests, and make yourself a developer, so you can hand out roles. (`/seed` is turned off on servers.)

```sh
cd /srv/apps/peer-tutor/current
npx tsx scripts/seed.ts --developer <your district email>
npx tsx scripts/check-production.ts
```

Fix anything marked PROBLEM. A warning that `EMAIL_MODE` is `log` is expected. The seed refuses any database whose name doesn't start with `peer-tutor-next-dev`, so it can't touch real data.

### 6. Turn on HTTPS

```sh
add-site peer-tutor
```

If DNS hasn't changed yet, it says so and stops. Wait, and run it again.

### 7. Automatic updates

```sh
crontab -l | grep 'deploy --auto'
```

If that prints nothing, run `crontab -e` and add this line. It's the same line the school store's move adds in its step 9; one copy serves every app on the server whose config says `AUTO=yes`.

```
*/5 * * * * /usr/local/bin/deploy --auto >> /srv/apps/deploy.log 2>&1
```

### 8. Try it

At `https://peertutornextdev.nnhsse.org`:

- [ ] Sign in with your district account. You're a developer: the leaderboard shows the placeholder tutors, and every page opens.
- [ ] A student signs in with their district account. Student Home opens.
- [ ] Merge a small pull request into `next-port`. Within about five minutes of its build finishing, `deploy --status` shows the new build.

Then give the team the roles they need on **User Roles**. Everything here is made up, so an admin role on the test site exposes nothing real. To start the data over, run `seed.ts` again.

**To take it down:** `pm2 stop peer-tutor && pm2 save`. Nothing else uses it.

## Part 2: move the legacy app

[Move the apps to the new production server](move-production.md) moves `peer-tutor-legacy` with the other apps (row 7). For peer tutoring:

- Leads take attendance at lunch, so move it after school.
- Its settings come from `~/peer-tutor/.env` on the old development server (step 5 copies them).
- `se-prod` needs access to the **production** Atlas project, where `test` is (step 2).
- Until the cutover, the root of `main` is still the Express app, so its config doesn't need `WORKDIR`.

**Fixes to the legacy app** go to `main` as usual. Until this part is done, install them on the old development server the way you always have. Afterwards, run `deploy peer-tutor-legacy` on `se-prod`.

## Part 3: cutover

**When:** you decide, based on the team's progress. Do it after school, when no lunch period's attendance is in progress.

**Before you start:**
- `se-prod` is finished, and part 2 is done.
- `add-site` can turn an address into a redirect. It can't yet. Without that, the old address shows an error once the legacy app stops.

**What stays untouched, so you can switch back:** the legacy app's installed version (it's only stopped), and the `test` database (the migration only reads it).

### Days before

1. **Web address.** In DreamHost, add an **A** record for `peertutor` with `se-prod`'s Elastic IP, or a **CNAME** to `se-prod.nnhsse.org`. The name is new, so this changes nothing for current users.
2. **Google sign-in.** The OAuth client's redirect addresses include `https://peertutor.nnhsse.org/api/auth/callback/google`.
3. **Rehearse on `se-prod`** with a fresh copy of the real data:
   1. On your laptop, in the peer-tutor repo, run the migration into `peer-tutor-rehearsal` with `--force`, as you did in phase 1.
   2. On `se-prod`, write `/srv/apps/peer-tutor/shared/settings.env` as in part 1, with these changes:
      - `MONGODB_URI`: the legacy app's `MONGO_URI` (in `/srv/apps/peer-tutor-legacy/shared/settings.env`), with `peer-tutor-rehearsal` after the host.
      - `AUTH_SECRET`: a new one.
      - `AUTH_URL=https://peertutor.nnhsse.org`.
      - `EMAIL_USER` and `EMAIL_PASSWORD`: from the legacy app's settings.
      - `EMAIL_MODE`: still `log`.
   3. Install a build the team has already tried on the test site, and turn on HTTPS:

      ```sh
      git -C ~/server-admin pull
      deploy peer-tutor build-N
      add-site peer-tutor
      ```

   4. At `https://peertutor.nnhsse.org`, work through the checklists of phases 3 to 5 in `docs/next-port/phases.md`. Nothing entered here is kept.
   5. Stop it again, so nobody uses the rehearsal by mistake: `pm2 stop peer-tutor && pm2 save`.
4. **Choose the semester start** for `--semester-start`: the first day whose absences count toward days missed, usually the first day of tutoring that semester.
5. **Write the announcement:** the new address, and that the old one forwards to it.

### Cutover day

1. **On GitHub,** in the peer-tutor repo:
   1. Merge `next-port` into `main` with **Create a merge commit**, not squash, so the phase commits that the repo's docs link to stay in `main`'s history. In the same pull request, change `.github/workflows/build.yml` back to `branches: [main]`.
   2. When the build is green, note its number on **Releases** (`build-N`). About five minutes later, the test site runs it.
   3. Under **Settings → Rules**, change the Build rule's target from `next-port` to `main`.
2. **Write down** the legacy leaderboard's top 3, and export the legacy tutor table. Its Absences column is the old days-missed number.
3. **Stop the legacy app.** On `se-prod`:

   ```sh
   pm2 stop peer-tutor-legacy
   pm2 save
   ```

4. **Back up `test`** with an Atlas snapshot or `mongodump`.
5. **Install the build** from step 1, and copy the data:

   ```sh
   deploy peer-tutor build-N
   cd /srv/apps/peer-tutor/current
   npx tsx scripts/migrate-from-legacy.ts --from test --to peer-tutor --semester-start <date> --developer <your district email> --dry-run
   ```

   The dry run writes nothing. If its report looks right, run it for real. The verification must show 0 mismatches. If an earlier attempt already wrote to `peer-tutor`, it refuses: add `--force`.

   ```sh
   npx tsx scripts/migrate-from-legacy.ts --from test --to peer-tutor --semester-start <date> --developer <your district email>
   ```

6. **Switch the database.** In `settings.env`, change `peer-tutor-rehearsal` to `peer-tutor` in `MONGODB_URI`, and `EMAIL_MODE` to `send`. Then:

   ```sh
   pm2 restart peer-tutor
   npx tsx scripts/check-production.ts
   ```

   There should be no PROBLEM and no WARNING.
7. **Try it** at `https://peertutor.nnhsse.org`:
   - [ ] Sign in as yourself, a lead and a student.
   - [ ] The leaderboard's top 3 match what you wrote down.
   - [ ] The tutor table's Absences match the export, except for the tutors the migration report lists under "Days missed that change at cutover".
   - [ ] Save attendance for one lunch period.
   - [ ] Claim a test request. The email reaches the test student.
8. **Fix days missed.** For each tutor on that list, compare the new number with your attendance sheet. Where the sheet is right, fix that day on **Admin Attendance**, and the number follows.
9. **Redirect the old address** `peertutordev.nnhsse.org` to `https://peertutor.nnhsse.org`, and check that it lands there.
10. **Send the announcement.**

### Going back

On `se-prod`:

```sh
pm2 stop peer-tutor
pm2 start peer-tutor-legacy
pm2 save
```

Then point `peertutordev.nnhsse.org` at the legacy app again instead of the redirect. The `test` database was never changed. Anything entered in the new app since the cutover isn't in the legacy one, so re-enter real records by hand.

After the merge, don't run `deploy peer-tutor-legacy`: the root of `main` is now the Next.js app. If the legacy app ever has to be installed again, add `WORKDIR=legacy` to its config first.

### Two weeks later

If nothing has gone wrong:

1. On `se-prod`:

   ```sh
   pm2 delete peer-tutor-legacy
   pm2 save
   rm -rf /srv/apps/peer-tutor-legacy
   ```

2. In this repo, delete `apps/prod/peer-tutor-legacy.conf` and its row in the README's app table, and change the `peer-tutor` row's server to plain "production".
3. In Atlas, delete the `peer-tutor-rehearsal` database.
4. Keep the redirect until the end of the school year. Then delete its nginx site and the `peertutordev` DNS record.

The peer-tutor repo's own cleanup is phase 6 in `docs/next-port/phases.md`.
