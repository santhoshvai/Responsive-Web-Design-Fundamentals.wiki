## Use media queries to selectively apply styles depending on browser width

```css
body {
    background-color: red;
}
@media screen and (min-width: 401px) {
    body {
        background-color: green;
    }
}
@media screen and (min-width: 600px) {
    body {
        background-color: blue;
    }
}
```

*Make breakpoints based on content and not on what devices are popular on the market right now. Basically you must breakpoints based on content, not a predetermined device based usage*

## Fluid grid system

A design pattern for making responsive designs. In which say for example for wider screens there are 3 columns, for smaller screens there is only only 1 column.
* see [example already done](http://www.responsivegridsystem.com/)

## [Flex Box](https://css-tricks.com/snippets/css/a-guide-to-flexbox/)
```css
{
/* for parent */
display: flex;
flex-wrap: wrap;
/* for child */
 order: 5;
/* and many more! */
}
```
* Super awesome tool to make responsive layouts
* Be sure to add vendor prefixes!

**BONUS:** [FlexBox in 5 minutes](http://flexboxin5.com/)