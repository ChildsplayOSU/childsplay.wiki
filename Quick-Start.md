This quick start guide is intended to get you quickly editing and updating the pages on the Childsplay site. You can also watch the [quick start video](https://media.oregonstate.edu/media/t/1_t7zp27z8).

### Overview

All the pages for this site are located in the [content](https://github.com/montymxb/childsplay/tree/main/content) folder. The Markdown files in that folder correspond to each page on the website. The one exception is the **_index.md** file, which corresponds to the home page. 

If you are not familiar with Markdown, or just need a refresher, you can check out [Github's Markdown cheatsheet](https://guides.github.com/features/mastering-markdown/).

Each of these Markdown files is used to build a given page on the site, so you can make changes to each page by editing these markdown pages on github, or you can clone them to make changes locally.

When you're making changes to the website, you will be doing the following:

1. Finding the markdown file for the page you want to change.
2. Updating the content in that markdown file.
3. Committing your change here.
4. Logging onto OSU's engr servers, and running `update-childsplay` to update the site.

### Updating the Content

As an example, consider the beginning of the **programming.md** file. This markdown file is used to generate the [programming page](https://research.engr.oregonstate.edu/childsplay/public/programming/) on the Childsplay website.
```markdown
---
title: "Programming"
date: 2021-04-06T19:06:33-07:00
draft: true
coverimage: "../img/programming.jpg"
---

### Introduction

In this curriculum,...page content...
```

The first part of the page between the two `---` sequences is meta-data that describes the content on the page. The most important parts being the title that will be shown on the website, and the cover image that will be shown at the top of the page.

The rest of the file is Markdown that is used to generate the page on the website. If you're looking to add or update some information on a page, this is where you would do it.

If you need to add an image you can use the familiar way of doing it in markdown as follows:
```markdown
![A Sentence to Describe My Image](../img/IMG_HERE.png)
```

If you want something a bit more custom, you can write the following: `{{< center-img src="../img/IMG_HERE.png" caption="A caption for this image." >}}`. This is a special sequence that allows us to add a centered image with a caption, and fixes the size so it's not too large. Any image will work, so long as the image exists on the site.

## Updating the Website

In order to be able to do this you must have access to the childsplay folder on OSU's engr servers. If you don't (or you're not sure) ask Ben to double check to add you to it. If you don't have access, you won't be able to update the site.

Once you have access, you can follow these steps to setup `update-childsplay`, which is a script that updates the site.

1. SSH onto OSU's flip, whatever method you use to do this is fine so long as you have a shell.
2. If you haven't already, run the following to add the childsplay **bin** folder to your path. This gives you access to **update-childsplay** (a short script that updates the Childsplay site for you), and updates your session so you can use this script immediately.
```bash
$ echo "export PATH=/nfs/ca/info/research_www/childsplay/.bin/:\$PATH" >> ~/.bash_profile && source ~/.bash_profile
```
3. Once your changes have been added to the **main** branch, run the following command to update the website.
```bash
$ update-childsplay
```
4. And you're done! You can check [the childsplay website](https://research.engr.oregonstate.edu/childsplay/) to verify your changes were applied correctly. In most cases this is instant, but sometimes it may take a minute.

## Questions?

If something in here is unclear, or if you just have a question, feel free to reach out to one of us (Erick and Ben). If you think there's an extra detail or clarification you would like to add, you can also edit this wiki to help everyone else out too.