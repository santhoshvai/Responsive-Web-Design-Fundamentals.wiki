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