This page will talk about adding custom structure to web pages by using existing **shortcodes**. Shortcodes are small snippets that are used inside the markdown files to add in custom templates.

We use shortcodes because markdown primarily gives us control over describing the content we want to show on our web pages, but not the layout itself. In cases where we want to adjust the layout, such as to change how images are shown, or how text is displayed or aligned, we can use shortcodes to add our custom layouts into our markdown files.

The syntax for shortcodes is distinct from that of Markdown, and it allows them to be easily identified. Most shortcodes will have the following style.
```javascript
{{< code-name key1="value1" key2="value2" ... >}}
```
All shortcodes have a `code-name` that indicates which shortcode this is, and a series of key-value pairs that are used to give content to the shortcode.

There are only a few shortcodes we have added, and we will list them here.

## Center Image

```javascript
{{< center-img src="../img/MyImg.jpg" caption="A caption for my image." >}}
```

You may have already seen this shortcode before, as it's common on several pages. It adds an image that is spatially centered on the page, with a caption. The caption is optional if you do not wish to have it present.

## BoGL Repl
```javascript
{{< bogl-repl >}}
-- an example BoGL program!
game Example

type Msg = {Lets_Use_BoGL}

-- type 'getMsg' and hit enter
-- on the right ->
getMsg : Msg
getMsg = Lets_Use_BoGL
{{< /bogl-repl >}}
```

This shortcode is used to generate an miniature BoGL editor complete with a small REPL and a prepopulated code snippet. This shortcode is more in line with the style of most markup languages, such as HTML or XML. The shortcode itself has no key-value pairs, but is instead used to wrap around a multi-line BoGL program that will be evaluated.

## Figure
```javascript
{{< figure src="../img/picture.jpg" alt="Image description" width="200" height="200" class="top-16" >}}
```

The figure shortcode allows inserting an image with a given width and height, as well as giving the ability to add a CSS class to further style the figure. We use this shortcode to generate the personnel images.

## Adding New Shortcodes

If you are interested and want to write your own shortcode, and have the time, you can [read about the technical information behind shortcodes on Hugo](https://gohugo.io/content-management/shortcodes/), which is the tool used to build the Childsplay website. Many shortcodes are built-in by default, but any custom ones are added into **layouts/shortcodes**.