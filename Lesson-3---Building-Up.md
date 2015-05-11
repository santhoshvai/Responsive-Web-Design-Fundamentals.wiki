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