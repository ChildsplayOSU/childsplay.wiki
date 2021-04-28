# Childsplay Wiki

This is the repository for the childsplay website, https://research.engr.oregonstate.edu/childsplay/. To make changes please see the sections below.

## How to add content on a page

All the content for this site is in the [content](https://github.com/montymxb/childsplay/tree/main/content) folder. The files in here correspond to the pages on the website. The **_index.md** file is a special case, it corresponds to the home page.

These files are written markdown, so you can make changes to them by editing the page on github, or you can clone it locally to work on it there.

If you need to add an image you can use the familiar way of doing it in markdown as follows:
```markdown
![A Sentence to Describe My Image](../img/IMG_HERE.png)
```

If you want something a bit more custom, you can write the following: `{{< center-img src="../img/IMG_HERE.png" width="600" >}}`. 

For either of these, all you need is to make sure the name of the image matches what exists in the assets (see the section below on how to add images to the assets). You can leave the width alone, unless you want to make the image slightly larger or smaller.

## How to add assets (images/pdfs/etc.)

All assets are added to the [static](https://github.com/montymxb/childsplay/tree/main/static) folder. In here you can find a separate folder for adding images. If you would like to link a pdf, you can add it underneath static by itself. Anything you put in static will be accessible under the url `research.engr.oregonstate.edu/childsplay/...`. For an image, this would be something like `research.engr.oregonstate.edu/childsplay/img/bogl.jpg`. Using the example of how to add an image above, you can usually write `../img/ABC.jpg` to reference an image that you've added here.

## How to update the website itself

In order to be able to do this you must have access to the childsplay website on flip. If you don't (or you're not sure) ask Ben to double check to add you to it. If you don't have access, you won't be able to update the site.

1. SSH onto OSU's flip, whatever method you use to do this is fine so long as you have a shell.
2. If you haven't already, run the following to add the childsplay **bin** folder to your path. This gives you access to **hugo** (the tool that builds the website) and **update-childsplay** (a short script that automatically does everything for you), and updates your session so you can use these immediately.
```bash
$ echo "export PATH=/nfs/ca/info/research_www/childsplay/.bin/:\$PATH" >> ~/.bash_profile && source ~/.bash_profile
```
3. Once your changes have been added to the **main** branch, run the following command to update the website.
```bash
$ update-childsplay
```
4. And you're done! You can check [the childsplay website](https://research.engr.oregonstate.edu/childsplay/) to verify your changes were applied correctly.

## Questions?

If something in here is unclear, or if you just have a question, feel free to reach out to one of us (Erick and Ben). If you think there's an extra detail or clarification you would like to add, you can also edit this wiki to help everyone else out too.