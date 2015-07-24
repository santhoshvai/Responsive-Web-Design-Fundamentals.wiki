## Hardware pixels are different than css pixels

**IPHONE-4 example**

* Hw resolution:  640x960
* Device-pixel ratio: 2
* Css resolution: 320x480
* Css pixels refers to the [Device_independent_pixel](http://en.wikipedia.org/wiki/Device_independent_pixel), which is actual physical distance

## Meta tag

A typical mobile-optimized site contains something like the following:
```css
<meta name="viewport" content="width=device-width, initial-scale=1">
```
The width property controls the size of the viewport. It can be set to a specific number of pixels like width=600 or to the special value device-width value which is the width of the screen in CSS pixels at a scale of 100%. (There are corresponding height and device-height values, which may be useful for pages with elements that change size or position based on the viewport height.)

## Prevent overflows
Some elements like images will overflow the container. To prevent it add the following code always to your css.
```css
img,
embed,
object,
video {
    max-width: 100%;
}
```

## Tap targets

An average finger is 48pixels wide so to ensure that add the following, 
```css
nav,
a {
  min-width: 48px;
  min-height: 48px;
}
```css
Simply specifying width/height without min is dangeorus because it doesn’t allow to resize if the content is bigger than the container.

Can also be accomplished by, say,
```css
.nav a {
  padding: 1.5em; /* 1.5 times the font size of the a tag */
}
```
