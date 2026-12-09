# Use Pages CMS with your websites

This repository contains the source code for the Pages CMS editing application. You can use the hosted editor in your browser to manage several websites. Each website keeps its own articles, images and editing configuration in its own repository. [Open the hosted editor](https://app.pagescms.org/)

## Connect a website

1. Sign in to Pages CMS with GitHub. Give the Pages CMS GitHub App access to the website repository you want to edit. If the app is already installed, you can add another repository to its installation.
2. In Pages CMS, search for the website by its GitHub repository name. Open it and select the branch that website publishes from.
3. Open **Configuration**. If the website already has a configuration, the editor will show the forms it defines. For a new site, describe its content fields and image folders and save. Pages CMS stores this configuration as `.pages.yml` at the root of that website’s repository. [Official quick start](https://pagescms.org/docs/quick-start/)
4. Open an existing entry, make an edit and choose **Save**. Pages CMS commits it to the selected website and branch. A website configured to deploy on changes to that branch picks it up on the next build.
5. To switch websites, return to the project list and open another connected repository.

## Reuse the editorial configuration

The editorial example includes fields for posts, pages, navigation and design settings. Copy the pieces that match your website and adjust their paths to point at its content. For example, a background-color field gives you a color setting to save. The website’s build or stylesheet must read that setting for the color to appear on the page. [Example editor configuration](examples/editorial.pages.yml)

## Maintain your copy of the editor

To take updates from the original Pages CMS project, open this fork on GitHub, select **Sync fork**, review the changes and choose **Update branch**. GitHub will offer a pull request if changes need resolving. [GitHub’s fork-sync guide](https://docs.github.com/en/pull-requests/how-tos/work-with-forks/syncing-a-fork)

If you customize the editor application itself and want people to use those changes, deploy your own instance and give editors its address. Both hosted and self-hosted editors use each website’s `.pages.yml`. [Pages CMS self-hosting guide](https://pagescms.org/docs/self-hosting/)
