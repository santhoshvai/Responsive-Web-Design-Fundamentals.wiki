# Images
* Images play an integral part of any website
* Images take up nearly 65% of every website
* A common way: Standard image for a laptop and a 2x resolution image for higher dpi displays like chromebook pixel
  * with Source set attribute on an image tag the browser will choose which file it wants and only download that one
* Another case: we want different crop of an image based on viewports
  * This is called art-direction. This is where the picture element comes in.

[Follow this course for more](https://www.udacity.com/course/responsive-images--ud882)

# Tables
* can be tricky
* If there are more columns, overflow can happen forcing users to scroll horizontally

[Nice article on css-tricks](https://css-tricks.com/responsive-data-table-roundup/)

**Some options,**
* Hidden columns
* No more tables
* Contained tables

### Hidden columns
* Essentially hides columns when viewport gets smaller. ( using display: none; )
* Disadvantage: User doesnt see data when viewport is small

### No more tables
* As viewport shrinks the table collapses, example: every column can essentially become a row
```css
/* Below this width dont act like a table anymore */

@media screen and (max-width: 500px) {
    table,
    thead,
    tbody,
    th,
    tr,
    td {
        display: block;
    }
    /* Hide table header 
  " Using display none can cause accessiblity issues for people using screen-readers because the browser wont tell them the column headers "
  */
    
    thead tr {
        position: absolute;
        top: -9999px;
        left: -9999px;
    }
    /* Make room for header */
    
    td {
        position: relative;
        padding-left: 50%;
    }
    /* Add row labels */    
    td:before {
        position: absolute;
        left: 6px;
        /* label for row */        
        content: attr(data-th);
        font-weight: bold;
    }
}
``` 
###  Contained Scrolling
Instead of breaking out of the viewport, the table will now flow out of the viewport. The table will now take the same width and scroll within the viewport.
```css
div.contained_table {
    width: 100%;
    overflow-x: auto;
}
```
```html
<div class=contained_table>
   <table>
      <!-- The table !-->
   </table>
</div>
```