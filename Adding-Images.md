## How to add assets (images/pdfs/etc.)

Images, PDFS, and other assets can be added to the site by putting them into the [static](https://github.com/montymxb/childsplay/tree/main/static) folder. In here you can find a separate folder, **img**, that you can add images to. If you would like to link a pdf, you can add it underneath static by itself.

When you are adding images to the site, make sure that the size of the file and the dimensions of the image are appropriate. Adding a 10mb image with a very large 4096x4096 image would be like trying to fit a billboard on a postcard. It will *kinda* work, but the image may be adjusted to fit the page resulting in a partially cropped appearance, and the image may take some time to load in. To address this, try to keep your images under 1mb when possible (using JPGs with about 90% quality is helpful here).

Depending on the type of image you are uploading, you will want to use a minimum size requirement as well:
- cover image (ideally 1000x300 or 2000x600)
- center image (maximum 600 width with any height)

Depending on the quality of the image you are uploading, you may need to tweak these values, but they serve as generally helpful benchmarks. If you don't have any image manipulation software, and you don't want to buy something, try out [GIMP, the GNU Image Manipulation Program](https://www.gimp.org/). It's free and it works very well on a wide variety of platforms.

Anything you put in static will be accessible under the url `research.engr.oregonstate.edu/childsplay/...`. For an image, this would be something like `research.engr.oregonstate.edu/childsplay/img/bogl.jpg`. When you add an image to the site, you can usually write `../img/ABC.jpg` to reference that image on a given page. This is used throughout most pages to reference the cover image, as seen in the snippet below:
```markdown
---
title: "Personnel"
date: 2021-04-06T19:06:29-07:00
draft: true
coverimage: "../img/personnel.jpg"
---
```

You can also reference an image directly using the `childsplay` folder.
```markdown
---
title: "Childsplay"
date: 2021-04-06T20:37:58-07:00
draft: true
coverimage: "/childsplay/img/home.jpg"
---
```

Either way will work, but only so long as your image is located in the **img** folder.