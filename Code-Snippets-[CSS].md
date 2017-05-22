### SVG with Sass in CSS
```scss
.block {
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' height='210' width='160'%3E%3Cpolygon points='0,0 0,210 160,210' style='fill:%23" + str-slice(#{$c-a}, 2, str-length(#{$c-a})) + ";' /%3E%3C/svg%3E"); // replace '#' to '%23' for firefox
}
```