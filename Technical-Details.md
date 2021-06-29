This page will go over some of the technical details involved with the site itself.

## Component Overview

The Childsplay website uses the following technologies.

- HTML5
    - for structuring templates & building pages
- CSS
    - to provide custom styling of site pages
    - [custom styling for the site in general](https://github.com/ChildsplayOSU/childsplay/blob/main/static/css/childsplay.css)
    - [custom styling for the BoGL mini-repl](https://github.com/ChildsplayOSU/childsplay/blob/main/static/css/mini-editor.css)
- Markdown
    - for writing [content](https://github.com/ChildsplayOSU/childsplay/tree/main/content)
- [Bootstrap CSS](https://getbootstrap.com/)
    - to provide baseline site skeleton
- [BoGL](https://bogl.engr.oregonstate.edu/)
    - Uses the web API to power the BoGL mini-repl
- Git
    - version control of the site
- [Hugo](https://gohugo.io/)
    - static website generator used to build Childsplay from templates & markdown

Although Childsplay does not use the Apache webserver directly, it is worth mentioning that OSU uses this to host all sites, and so we implicitly use it as well. The only aspect this factors into is through the use of a small `.htaccess` file server-side to manage what files can be accessed online. However, you don't need any experience with Apache to work with the rest of this site.

## Top Level Layout

If you are looking to make changes across all pages of the site, this is where you would want to start.

At the highest level, all pages in Childsplay are generated starting from a single template called [baseof.html](https://github.com/ChildsplayOSU/childsplay/blob/main/layouts/_default/baseof.html) (located in the layouts folder). Since we are using Hugo to generate our website, this HTML file is a mix of [HTML5 with variables and functions](https://gohugo.io/templates/introduction/), which stems from the idea of Go Templates. These are written out in a style similar to mustaches or handlebars (for those that are familiar with them).

This core layout file is used to standardize the header information as well as the kinds of tags each page will contain. It also sets up a consistent navbar for all pages. For areas that need to change, such as the site title, variables and functions are used to generalize the value that will ultimately be used on a page.

## Footer Layout

If you are looking to make a change to the footer, this is the right place to look.

The footer is a [partial template](https://gohugo.io/templates/partials/), or a small template that does not constitute enough to build a page on its own. This template is used towards the end of the **baesof.html** file. There are no generalized parts of the footer currently, and so it is the same across every page.

## Shortcodes

If you are looking to modify existing shortcodes, or to add new custom layouts to certain parts of the site, this is probably your best bet.

[Shortcodes are used in Hugo to produce small and easily reusable templates](https://gohugo.io/templates/shortcode-templates/). If you want to create a figure with a caption and align it in a particular way, you're probably going to want to use a shortcode. To write these you will need to read and understand Hugo's shortcode syntax, as well as the general idea of Go Templates and how they work. It is also recommended that you are comfortable with the syntax of HTML as well as CSS. If you want to add custom interactive behaviors, you will also need Javascript.

## Hosting Details

Childsplay is currently hosted under OSU's ENGR servers. If you have access to it, you can directly find the folder at `/nfs/ca/info/research_www/childsplay/` when you are connected to flip or most other servers. To gain access to this, you'll want to reach out to one of the existing project members to have access granted to yourself.

If you plan to be directly working on the server itself it would be beneficial to add a symbolic link to the childsplay folder in your own home.
```bash
ln -s /nfs/ca/info/research_www/childsplay/ ~/childsplay
```

Generally the only reasons you would be doing this are to:
- update directly without using the `update-childsplay` script
- tweak with the server git repo, in case something gets messed up
- update **hugo**

## Hugo

In order to build this site for testing and for production, we use [Hugo](https://gohugo.io/). If you're going to be making changes frequently it's beneficial to have it installed locally and to take advantage of `hugo server -D` to prototype quickly.

Hugo is *not* installed on OSU's servers by default. Instead, we utilize a pre-built Hugo binary that is located in `/nfs/ca/info/research_www/childsplay/.bin/`. If you need to update hugo, find one of Hugo's precompiled binaries for the *appropriate* version of Hugo you have been prototyping with (not just the newest), and replace the old copy on the server. 

*As a side note, I can't recall exactly, but my memory suggests that building Hugo on OSU's servers is not possible due to some limitations they have imposed (but I may be wrong). Feel free to try this out yourself if you're curious.*

## Final Notes

There are no server-side components packaged with this website, so most of the work you will be doing will be free of server-related issues. However, it is helpful to keep in mind that this site is built and deploys to a specific **public** directory on the server. Through the `.htaccess` file in this project, Apache will not serve anything outside the **public** directory. If you find yourself needing to access something outside, consider trying to move it into the public folder first.