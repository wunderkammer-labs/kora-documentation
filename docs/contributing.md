---
title: How to Contribute to this Guide
---

# Contribute to this Guide

This documentation website is designed to allow for input from readers and contributing to it is a fairly straightforward process.

GitHub, the website on which this documentation is built, is built using Git, a version control system that tracks file changes over time and allows multiple users to make alterations to files and present those alterations to the owners for review and acceptance or rejection. In the case of this guide, any suggested alterations will be sent to the Kora documentation team for consideration prior to being officially added to this documentation website.

To contribute, you will need to [sign up for a GitHub account](https://github.com/join). (If using an educational email address, you may also consider [signing up for a GitHub Education account](https://education.github.com/), which will give you access to a number of useful tools.) Once you have completed the process for creating an account – including verifying your email address via the link that will be emailed to you – you will be able to make changes to this documentation and submit them for review.

The kinds of contributions that readers can make fall into two broad categories. The first would be any changes related to grammar, syntax, very minor page layout changes (such as splitting one paragraph into two), or other small-scale copy-edits. The second would be suggestions to include any new reference images or data files, entirely new guide entries, or significant rewrites of existing guide entries.

## Copy-Editing and Other Minor Changes

When making minor changes to pages in this documentation website, please keep the changes for each page within its own pull request. To add additional edits to the same page, when the pull request has already been created, please see the sub-section, "[Additional Minor Edits to the Same Page](#additional-minor-edits-to-the-same-page)" below.

Pull requests remain open until a documentation team member is able to review it for inclusion, rejection, or make requests for alterations. Please watch the email address associated with your GitHub account for notifications of messages from the documentation team, which may ask you to adjust your proposed changes before they will be accepted.

### First-Time Page Edit

1. Sign in to GitHub, then open the page you want to change. If you are reading this guide on its own website, click "Edit on GitHub" in the top-right of the page. Otherwise, open the [docs folder of the kora-documentation repository](https://github.com/wunderkammer-labs/kora-documentation/tree/main/docs) and find the file there. Do this for each separate page to be edited.

2. If you see the finished page rather than an editor, click the pencil icon ("Edit this file") above the text, on the right.

    <img style="display:block;margin:auto;max-width:100%" src="../contributing-img/contributing_1_annotated.png" alt="A page of this guide on GitHub, with the pencil icon for editing the file boxed at the top right of the text.">

    The first time you do this, GitHub will tell you that you need to "fork" the kora-documentation repository before you can suggest edits. Click "Fork this repository."

    !!! note
        In Git nomenclature, "fork" is both a noun and a verb: a fork is a copy of another account's repository; and to make that copy is to fork it. You have control over your fork. The version control system tracks the differences between your repository, the repository from which you forked, and any other forks that are traced back to the original repository. Your fork is identical to the repository from which you forked it only until either you change your fork, or the originating repository is changed.

3. The page that loads will be the Markdown code for the page you are intending to edit. You are editing the copy in your fork, not the original one managed by the wunderkammer-labs GitHub account. When you save your changes, GitHub will create a new "branch," from which you can send a "pull request" to the main kora-documentation repository for review by the documentation team.

    !!! note
        Within a repository, there is at least one "branch," or version, of the repository code. Many repositories have multiple branches, which the owners use to keep track of different versions of their projects. This term is used for both Git and GitHub.

4. In the GitHub page that has opened, find the parts of the page you wish to edit and make your changes. The Kora Documentation pages are written in a plain-text syntax system called "Markdown," which is meant for use on the internet. Many find it intuitive to use. To learn how to use Markdown syntax to style your edits appropriately, please consult [this Markdown style guide](https://www.markdownguide.org/basic-syntax/).

    One acceptable addition to a page that you might find useful would be an admonition, also called a call-out, to highlight a key explanation of some concept or idea. These look like this:

    !!! note
        This is a note admonition.

    !!! tip
        This is a tip admonition.

    !!! caution
        This is a caution admonition.

    !!! warning
        This is a warning admonition.

    <!-- see bottom of this file for example of admonition with icon/title line suppressed entirely and including a code box -->

    To insert an admonition, follow this code example:

        !!! [admonition type]
            This is the descriptive paragraph for the admonition

            This is a second paragraph inside the same admonition

    In this example code, replace the bracketed portion – including the brackets themselves – with one of the four types noted above. To change the admonition's default title, add the new title in quotations next to the admonition type:

        !!! [admonition type] "[Example Title]"
            Descriptive paragraph.

5. To see how your changes will look, click the "Preview" tab above the editor. When you are happy with them, click the green "Commit changes..." button at the top right.

6. A window will open. In the first text box, give a short summary of your proposed changes (this is basically a "title" for them). In the second, larger box, describe your changes in more detail. The summary matters: if it is too long or too vague, the documentation team may not understand what you are suggesting and may reject it. The longer description is a good place to explain anything that does not fit in the summary.

    Once you have filled in at least the first box (and hopefully the second), click "Propose changes" to complete the editing for this page.

7. GitHub will then take you to a page to create a "pull request" from the newly-created branch in your forked repository to the main kora-documentation repository.

    !!! note
        In GitHub nomenclature, a "pull request" (known as a "request-pull" in Git) is a request to bring content TO a particular branch FROM another particular branch. As long as the branches are within the same system of connected repositories, then anyone who has one of those repositories can make a pull request for content from one branch to another (even two forked repositories). Though anyone can create the pull request, only the owner of the repository where the content is going TO can accept the request.

    Near the top of the page, GitHub shows the repository and branch your changes are going TO (wunderkammer-labs/kora-documentation and `main`), then an arrow, then the repository and branch they are coming FROM (your own fork and its new branch, which usually has a name like `patch-1`).

    Click the green "Create pull request" button.

8. GitHub will show a form with a title and a description for the pull request. Check them, and fix any typos.

    Click the green "Create pull request" button below these boxes. This officially creates the pull request in the main kora-documentation repository, for the documentation team to review.

### Additional Minor Edits to the Same Page

1. If, after creating a pull request, you decide you wish to make further edits to the *same* page, you will need to find your [pull request in the kora-documentation repository](https://github.com/wunderkammer-labs/kora-documentation/pulls).

    When viewing the list of pull requests, you can filter them by author, and select your own account from the list.

    <img style="display:block;margin:auto;max-width:100%" src="../contributing-img/contributing_8_annotated.png" alt="Pull requests page of the kora-documentation repository, with the Author filter above the list boxed.">

2. Once you find your pull request and click on it, its page will open. Click on the "Files changed" tab.

    The view will change to show a summary of the edits you previously made for this page's file. To reopen this file and add more edits, click on the three-dot menu icon at the top right of the file, then select "Edit file."

3. Make any desired additional changes, then click "Commit changes..." and write a summary and description for this "commit." Leave the option to commit directly to your existing branch (such as `patch-1`) selected, which will add your changes to your already-opened pull request.

    Click the green "Commit changes" button to finish adding it.

    !!! note
        In Git (and GitHub) nomenclature, a "commit" is the smallest version of change tracked in the system.

Doing this will add one's changes to the already-existing pull request for this page.

## Major Edit or New File Proposals

In cases where you would like to suggest new documentation pages, images, or data files, you will need to submit these requests via GitHub's "Issues" feature; if submitted as a pull request, they will likely be rejected. To open a new Issue for the kora-documentation, visit [the repository's Issues page](https://github.com/wunderkammer-labs/kora-documentation/issues).

On this page, click the green "New issue" button on the right-hand side of the page.

<img style="display:block;margin:auto;max-width:100%" src="../contributing-img/contributing_12_annotated.png" alt="Issues page of the kora-documentation repository, with the New issue button boxed at the top right.">

If you are not signed in, GitHub will ask you to sign in first. It will then show a list of templates for proposing your changes.

Click the template that matches the changes you would like to suggest, and fill in the requested information. When complete, click the green button at the bottom of the form to create the issue.

!!! tip
    When suggesting a new page, write your page's code using the following template:

        # [Page Title]

        introductory text

        ## [First Page Section Title]

        section text

        ## [Second Page Section Title]

        section text

Someone from the Kora documentation team will review your suggestions and take appropriate action, including through comments. Please continue to watch your GitHub-associated email for any such comments.

<!--
!!! note ""
    This note admonition has its title and icon line suppressed and includes a code box.

        extra_css: [extra.css]

    To suppress only the title, add a space between the two quotations
-->
