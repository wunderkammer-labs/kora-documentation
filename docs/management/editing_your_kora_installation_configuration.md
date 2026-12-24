---
title: Editing your Kora Installation Configuration
---

# Editing your Kora Installation Configuration

The Kora Configuration File page controls who can register for your Kora site and holds the keys for reCAPTCHA and GitLab. You do not need deep server knowledge, but take a quick backup before you start.

## Before you change settings

1. Sign in as an installation administrator.
2. Let teammates know you will save changes. It only takes a few minutes, but it is best if no one else is editing.
3. Save a copy of your current `.env` file if you can. In cPanel you can download it with File Manager. Over SSH you can run `cp .env .env.backup`.

## Open the configuration page

1. Sign in to Kora.
2. Click the menu icon in the top right corner of the page.
3. Click **Management** at the bottom of the side menu, then click **Kora Configuration File**.

    <img style="display:block;margin:auto;max-width:100%" src="../management-img/editing_your_kora_installation_configuration_1_annotated.png" alt="Kora dashboard with the side menu open. The menu icon at the top right, the Management heading and the Kora Configuration File link are boxed.">

## Update the settings

<img style="display:block;margin:auto;max-width:100%" src="../management-img/editing_your_kora_installation_configuration_2_annotated.png" alt="Kora Configuration File page, with the Allow Public Registration checkbox and text boxes for the reCAPTCHA and GitLab settings. The Update Configuration File button is boxed.">

- **Allow Public Registration?**  
  Leave this checked if anyone may sign up for an account on your site. Uncheck it if people should only join by invitation.

- **Recaptcha Public Key and Recaptcha Private Key**  
  Paste the public and private keys you created in the Google reCAPTCHA console. Make sure the keys match the domain of your Kora site.

- **Gitlab Client, Gitlab Client ID and Gitlab Client Secret**  
  Fill these in only if people sign in to your Kora site with GitLab. They cannot contain spaces. See [Advanced Configuration of Kora](../getting-started/advanced_configuration.md) for how to get these values.

!!! note
    The site address, email server and upload size are not on this page. Older versions of Kora showed email settings here. Upload size is set in PHP: use `upload_max_filesize` and `post_max_size` in your hosting control panel, or see [Advanced Configuration of Kora](../getting-started/advanced_configuration.md). API tokens have [their own page](managing_api_tokens.md).

## Save and apply

1. When you finish editing, click **Update Configuration File** at the bottom of the page.
2. Wait for the success message. If you see an error, check for typos and try again.

## If something goes wrong

- If the site stops loading after a change, restore the `.env` backup you made and try again.
- If you see a cache warning, clear it with `php artisan config:clear` over SSH, then reload the site.

Keep a short note of what you changed and when. It will help you and other administrators later.
