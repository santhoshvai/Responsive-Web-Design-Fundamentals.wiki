# Column drop pattern
![Column drop pattern image](http://i.imgur.com/fOjFbOE.png)
* At narrowest viewport, each element simply stacks vertically
* As viewport gets wider, the first two elements are side by side (At first breakpoint)

### HTML
```html
<div class="container">
  <div class="box dark_blue"></div>
  <div class="box light_blue"></div>
  <div class="box green"></div>
</div>
```
### CSS
```css
.container {
    display: flex;
    flex-wrap: wrap;
}
.box {
    width: 100%;
}
@media screen and (min-width: 450px) {
    .dark_blue {
        width: 25%;
    }
    .light_blue {
        width: 75%;
    }
}
@media screen and (min-width: 450px) {
    .dark_blue,
    .green {
        width: 25%;
    }
    .light_blue {
        width: 50%;
    }
}
```
# Mostly Fluid
![Imgur](http://i.imgur.com/TbG4iWn.png)
* At narrowest viewport, each element simply stacks vertically
* As the layout gets wider, the grid pattern starts to appear
* Once layout hits its widest viewport, margins are added to the left and right, instead of expanding things out

### HTML
```html
<div class="container">
  <div class="box dark_blue"></div>
  <div class="box light_blue"></div>
  <div class="box green"></div>
  <div class="box red"></div>
  <div class="box orange"></div>
</div>
```
### CSS
```css
.container {
    display: flex;
    flex-wrap: wrap;
}
.box {
    width: 100%;
}
@media screen and (min-width: 450px) {
    .light_blue,
    .green {
        width: 50%;
    }
}
@media screen and (min-width: 550px) {
    .dark_blue,
    .light_blue {
        width: 50%;
    }
    .green,
    .red,
    .orange {
        width: 33.33333%;
    }
}
@media screen and (min-width: 700px) {
    .container {
        width: 700px;
        margin-left: auto;
        margin-right: auto;
    }
}
```
# Layout Shifter
![Imgur](http://i.imgur.com/xn7j3sf.png)
* Probably the most responsive pattern with multiple breakpoints across several different screen widths
* The key to this layout is the way that content moves about, instead of reflowing and dropping below other columns

### HTML
```html
<div class="container">
  <div class="box dark_blue"></div>
  <div class="container" id="container2"> 
    <div class="box light_blue"></div>
    <div class="box green"></div>
  </div>
  <div class="box red"></div>
</div>
```
### css
```css
.container {
    width: 100%;
    display: flex;
    flex-wrap: wrap;
}
.box {
    width: 100%;
}
@media screen and (min-width: 500px) {
    .dark_blue {
        width: 50%;
    }
    #container2 {
        width: 50%;
    }
}
@media screen and (min-width: 600px) {
    .dark_blue {
        width: 50%;
        order: 1; /* appear last, default value is 0*/
    }
    #container2 {
        width: 50%;
    }
    .red {
        width: 50%;
        order: -1; /* appear first, default value is 0*/
    }
}
```
# Off Canvas
![Off Canvas](http://i.imgur.com/KiGeFW1.png)
* Places less frequently used content like navigation, app-menus off screen
* only if the screen is large enough then the nav/app-menu is shown
* on smaller screens the app is *typically* shown when the user clicks on the hamburger icon

### HTML
```html
<nav id="drawer" class="dark_blue">
</nav>
<main class="light_blue">
</main>
```
### CSS
```css
html,
body,
main {
    width: 100%;
    height: 100%;
}
nav {
    width: 300px;
    height: 100%;
    position: absolute;
    transform: translate(-300px, 0);
    transition: transform 0.3s ease;
}
nav.open {
    transform: translate(0, 0);
}
/* breakpoint that repositions everything back to its normal spot */
@media screen and (min-width: 600px) {
    nav {
        position: relative;
        transform: translate(0, 0);
    }
    body {
        display: flex;
        flex-flow: row nowrap;
    }
    main {
        width: auto;
        flex-grow: 1;/* Allows the element to grow and take up the full remaining width of the viewport*/
    }
}
```
### JS
```js
menu.addEventListener('click', function(e) {
    drawer.classList.toggle('open');
    e.stopPropagation();
})
```