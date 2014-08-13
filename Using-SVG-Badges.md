As an issuer, you can use the OBI tools with either PNG or SVG badges. SVG badges offer a range of potential advantages to issuers - for example:

* You can generate SVG badge images dynamically within your site or application code.
* You can generate baked SVG badges dynamically when you award badges to earners.
* Your SVG image files will naturally be small in size and will scale up and down with no loss of quality.
* You can easily bake assertion data for both signed and hosted badges directly into your SVG markup code without relying on tools such as the Mozilla Backpack `baker` or the Open Badges Bakery.
* You can use SVG markup to build templates you can adapt to suit different badges, all within a text editor and without requiring any graphic design tools.
* Your SVG badge images can be presented with animated and/or interactive content, courtesy of HTML5, CSS3 and JavaScript coding all of which runs in the browser.
* Your baked SVG badges will be more readily parsed by displayer implementations as the extraction process is less labor-intensive than with baked PNGs.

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

This is what the result looks like scaled to 100 x 100px:

![daft-svg](https://cloud.githubusercontent.com/assets/6666370/3911443/3439f8d8-2321-11e4-9ed1-6dec9ea7ba57.png)

SVGs can include complex shapes, paths, gradients, text and more - they can also be scaled up and down as required by the display context. See the [SVG](https://developer.mozilla.org/en/docs/Web/SVG) section on Mozilla Developer Network for a detailed guide to creating SVGs.

As you can see from the code, you could write SVGs out dynamically from your application code, defining templates using tag outline structures, tweaking the content in each case.

## Baking SVGs

If you do use SVGs as your badge images, you can create baked badges when you award them to earners using the Open Badges bakery services - however, __you can optionally bake the data into your SVGs within your own application or site__ _with a minimal amount of code_. This is because the process of baking an SVG badge simply involves adding additional markup to the SVG file - so there's no need to rely on external libraries or tools.