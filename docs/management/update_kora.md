---
title: Updating your Kora Installation
---

# Updating your Kora Installation

Updating Kora keeps your site secure and gives you bug fixes and new features. You do not need to be a server expert, but you should set aside a short maintenance window and follow the steps in order.

## Before you start

1. **Check compatibility.** Confirm your server still meets the current [System Requirements](../getting-started/system_requirements.md), especially your PHP version and required extensions.
2. **Back up everything.** Save a copy of the database and the whole `kora` folder (be sure `.env` and `storage/` are included). In cPanel, use the built‑in backups; over SSH you can use `mysqldump` plus `tar`.
3. **Plan a short downtime.** Let users know the site may be unavailable for a few minutes.
4. **Check whether an update is waiting.** Sign in with the first administrator account, the one created when Kora was installed. Click the menu icon in the top right corner, then **Management**, then **Update Kora Installation**. Other administrators do not see this link.

    <img style="display:block;margin:auto;max-width:100%" src="../management-img/update_kora_1_annotated.png" alt="Kora dashboard with the side menu open. The menu icon at the top right, the Management heading and the Update Kora Installation link are boxed.">

    The page tells you whether Kora is up to date or a new update is available, and lists what changed.

    <img style="display:block;margin:auto;max-width:100%" src="../management-img/update_kora_2_annotated.png" alt="Update page with the heading kora is Up-to-date! boxed, above the version number and the update notes.">

## Choose your update method

Pick the path that matches how you installed Kora. If you installed with Git, use Method A. If you uploaded a zip or used cPanel/File Manager, use Method B.

### Method A: Update with Git (for Git installs)

1. SSH into your server and go to the Kora install directory (commonly `/var/www/kora` or `~/kora`).
2. Put the site in maintenance mode:
   ```bash
   php artisan down
   ```
3. Download the latest version of Kora:
   ```bash
   git pull
   ```
4. Install the PHP dependencies and finish the update:
   ```bash
   composer install --no-dev --optimize-autoloader
   php artisan migrate --force
   php artisan kora:update
   php artisan route:cache
   php artisan view:cache
   ```
5. If you have changed Kora's own files, such as its styles, check that your changes are still in place. If not, skip to the next step.
6. Bring the site back online:
   ```bash
   php artisan up
   ```

### Method B: Update from a zip file (cPanel/File Manager)

1. Go to the [Kora repository on GitHub](https://github.com/matrix-msu/kora). Click the green **Code** button, then click **Download ZIP**.
2. In cPanel (or your host’s file manager), upload the zip to a temporary folder (e.g., `kora_update/`) outside your live site.
3. Extract the zip. You should see a folder named `kora-master` with the application files inside. Rename it to `kora`.
4. Copy your existing `.env` file and `storage/` directory from the live site into the new extracted folder so configuration and uploads are preserved.
5. Put the live site into maintenance mode:
   ```bash
   php artisan down
   ```
6. Replace the live application files with the new ones:
   - **cPanel File Manager:** rename the current `kora` directory to `kora_old`, then move the new `kora` folder into its place.
   - **SSH:** move the new files over the old directory, making sure `.env` and `storage/` stay in place.
7. From inside the new `kora` directory, run:
   ```bash
   composer install --no-dev --optimize-autoloader
   php artisan migrate --force
   php artisan kora:update
   php artisan route:cache
   php artisan view:cache
   ```
   If you do not have SSH, ask your host to run these commands for you because they are required to complete the update.
8. Turn maintenance mode off:
   ```bash
   php artisan up
   ```
9. Once you verify the site, delete the old `kora_old` directory to recover space.

## After the update

1. **Smoke test:** Log in, load the dashboard, view a project, create a test record, and run a search.
2. **Check logs:** Review `storage/logs/laravel.log` for any errors.
3. **Re-enable scheduled tasks:** If you paused cron jobs or queue workers, start them again.
4. **Back up again:** Take a fresh backup now that the update is complete.

## Troubleshooting tips

- If `composer install` fails, confirm PHP memory limit is sufficient and required extensions are enabled.
- If migrations fail, restore your database backup, resolve the error noted in the console, and rerun `php artisan migrate --force`.
- If pages serve cached errors, clear caches with `php artisan config:clear && php artisan cache:clear`.

Keeping a simple changelog of versions and dates applied at your institution will make future updates faster and safer.
