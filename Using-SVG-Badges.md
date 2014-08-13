As an issuer, you can use the OBI tools with either PNG or SVG badges. SVG badges offer a range of potential advantages to issuers - for example:

* ability to **generate SVG badge images dynamically**
 * within your site or application code
* ability to **generate _baked_ SVG badges dynamically** 
 * when you award badges to earners
* typically **small file sizes** for your badge images
* badge images will **scale** up and down _**with no loss of quality**_
* ability to **bake assertion data** for both signed and hosted badges _**directly into your SVG markup**_ code 
 * _without relying on tools_ such as the Mozilla Backpack `baker` or the Open Badges Bakery
* ability to use SVG structures to build **templates** you can **_adapt_** to suit different badges
 * within markup (using a text editor or in code) and without requiring graphic design tools or image manipulation code
* potential for your SVG badge images to be presented with _animated_ and/or _interactive_ content
 * courtesy of HTML5, CSS3 and JavaScript coding, all of which runs in the browser
* baked SVG badges will be more readily parsed by displayer implementations as the _extraction process_ is _less labor-intensive_ than with baked PNGs

## SVG Basics

If you're new to SVGs, you can pick up the basics really quickly as long as you have experience of using a markup language such as HTML or XML. SVGs are XML-structured, so you can define the shapes and visual appearance of your badge image all using tags. Check out the following simple example:

```xml
<svg version="1.1"
	baseProfile="full"
	width="100%" height="100%"
	viewBox="0 0 100 100"
	xmlns="http://www.w3.org/2000/svg">

	<rect width="100%" height="100%" fill="#ffff99" />

	<circle cx="50" cy="35" r="30" fill="#ff0000" fill-opacity="0.5" />
	<circle cx="35" cy="65" r="30" fill="#00ff00" fill-opacity="0.5" />
	<circle cx="65" cy="65" r="30" fill="#0000ff" fill-opacity="0.5" />
</svg>
```

When included in a Web page, this would occupy whatever space its containing element was given.

This is what the result looks like scaled to 100 x 100px:

![daft-svg](https://cloud.githubusercontent.com/assets/6666370/3911443/3439f8d8-2321-11e4-9ed1-6dec9ea7ba57.png)

SVGs can include complex shapes, paths, gradients, text and more - they can also be scaled up and down as required by the display context. See the [SVG](https://developer.mozilla.org/en/docs/Web/SVG) section on Mozilla Developer Network for a detailed guide to creating SVGs.

As you can see from the code, you could write SVGs out dynamically from your application code, defining templates using tag structures as outlines, tweaking the content to suit each badge.

## Baking SVGs

If you do use SVGs as your badge images, you can create baked badges when you award them to earners as with PNG badges. However, with SVGs you can carry out the baking process without relying on the Open Badges bakery services (although they do handle SVGs).

With a minimal amount of code, you can bake the data for an issued badge (whether the assertion is signed or hosted) into your SVGs within your own application or site code. This is because the process of baking an SVG badge simply involves including additional markup in the SVG file - so there's no need to rely on external libraries or tools.

_Examples and more guidance coming soon..._

See also the [Baking Specification](https://github.com/mozilla/openbadges-specification/blob/master/Badge-Baking/latest.md).