---
title: Managing your API Tokens
---

# Managing your API Tokens

A token is a key that lets another website or program work with your Kora records through the Kora API. Each token is limited to the actions and projects you choose for it. Only installation administrators can manage tokens.

To learn how to use a token once you have one, see the [Kora API documentation](https://learn.wunderkammer.dev/documentation/kora-api/).

## Open the Token Management page

1. Sign in to Kora as an installation administrator.
2. Click the menu icon in the top right corner of the page.
3. Click **Management** at the bottom of the side menu, then click **Token Management**.

    <img style="display:block;margin:auto;max-width:100%" src="../management-img/managing_api_tokens_1_annotated.png" alt="Kora dashboard with the side menu open. The menu icon at the top right, the Management heading and the Token Management link are boxed.">

## Create a token

1. Click **Create New Token**.

    <img style="display:block;margin:auto;max-width:100%" src="../management-img/managing_api_tokens_2_annotated.png" alt="Token Management page with the Create New Token button boxed. The page says that no tokens exist yet.">

2. Fill in the form:

    * **Token Name**: a name of at least three characters that tells you what the token is for.
    * **Select Token Type(s)**: what the token is allowed to do. The choices are **Search**, **Create**, **Edit** and **Delete**. Choose at least one, and only choose what the other website or program needs.
    * **Select Project(s)**: the projects the token can be used with.

3. Click **Create Token**.

    <img style="display:block;margin:auto;max-width:100%" src="../management-img/managing_api_tokens_3_annotated.png" alt="Create New Token form. The Token Name, Select Token Type(s) and Select Project(s) fields and the Create Token button are boxed.">

4. The new token appears in the list. Copy its **Unique Token Key** into the website or program that needs it.

    <img style="display:block;margin:auto;max-width:100%" src="../management-img/managing_api_tokens_4_annotated.png" alt="A token named Exhibit website in the token list, with its Unique Token Key boxed.">

!!! caution
    Treat a token key like a password. Anyone who has it can do whatever the token allows. Do not put a key that can create, edit or delete records in a public web page or a public code repository.

## Change or delete a token

Click a token in the list to open it. From there you can:

* Click **Edit Token** to change its name or type.
* Click **Add Project(s) to Token** to let it work with more projects.
* Click the icon next to a project's name to remove that project from the token.
* Click the red trash icon to delete the token. Any website or program that uses it will stop working with Kora.

<img style="display:block;margin:auto;max-width:100%" src="../management-img/managing_api_tokens_5_annotated.png" alt="An open token. The icon for removing a project, the trash icon, Edit Token and Add Project(s) to Token are boxed.">

## Replace a token that has been exposed

You cannot change the key of an existing token. If a key becomes public by mistake:

1. Create a new token with the same types and projects.
2. Put the new key into every website or program that used the old one.
3. Delete the old token.
