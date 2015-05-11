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
@media screen and (min-width: 450px) {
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