To add icons to the spritesheet do the following:

1. Drop an SVG file in assets/images/icons/
2. Use `<div class="icon icon--FILENAME"></div>` or...
3. Use `@mixin icon--FILENAME` on a `::before` or `::after` pseudo selector
4. An SVG sprite will be created for you as well as the PNG fallback for browsers without SVG support.