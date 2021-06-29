Here we'll explain how to add or remove pages from the Childsplay website.

## Adding a Page

- First navigate to the **content** folder in the [Childsplay repository on Github](https://github.com/ChildsplayOSU/childsplay/tree/main/content).
- Create a new markdown file with the name of the page you want to add. An example would be adding **demo.md** to create a **demo** page on the website.
- Add in the following preface at the top of the new file, substituting in your page title and cover image. If you don't have a cover image yet, you can use an existing one from another page.
```markdown
---
title: "ADD PAGE TITLE HERE"
draft: true
coverimage: "../img/YOUR_COVER_IMAGE.jpg"
---
```
- Add in the rest of your page content using Markdown.
- Commit your changes to the repository.

When you update the site on the server using `update-childsplay`, it will automatically incorporate the new page into the site. Keep in mind you may need to update other pages to link to your new page, otherwise it may be hard to find.

## Removing a Page
To remove a page from the site you only need to delete the corresponding markdown file. Using the same example above, deleting **demo.md** and updating the site via `update-childsplay` will delete the page on the website. If you had links going to this page from before, be sure to remove or update them so users don't end up following broken links!