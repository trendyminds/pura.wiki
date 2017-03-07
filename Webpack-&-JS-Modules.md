One of the benefits of Webpack is creating code "splits". Rather than loading all of your JavaScript on the very first page (in an app.js file) it's more optimal to only load the code necessary for that page. Webpack allows us to do this in a simple ways. Some example scenarios are detailed here.

## Example 1: Header.js (a frequently used module)
Modules like headers, footers, and navigations are used very frequently and should be loaded directly in the main App.js file.

**App.js:**
```js
/**
 * Frequently used modules
 */
import Header from './Header'
import Footer from './Footer'

new Header();
new Footer();
```

"Splitting" these modules doesn't provide a benefit because most (if not all) parts of the site will require these.

## Example 2: Accordion.js (an infrequently used module)
Accordions, tooltips, and similar modules are used infrequently. They might exist on several pages, but they don't exist on most or all pages. In cases like these, you'll see a large benefit in asynchronously loading these modules. This allows the App.js file to remain small, and infrequently used modules will be loaded asynchronously when a specified DOM element exists on the page.

**App.js:**
```js
/**
 * Asynchronously load in infrequently used modules
 */
if (document.querySelectorAll('[data-tooltip]').length) {
  System.import('./Tooltip').then(module => new module.default());
};

if (document.querySelectorAll('[data-accordion]').length) {
  System.import('./Accordion').then(module => new module.default());
};
```

## Example 3: FindADoctor.js (a complex section of a site)
There are cases where you need to create a singular, complex part of a site. This might be a blog, a job board, or something like Find A Doctor for IU Health.

Say you decide to use React for the blog of a website. You can optimally load this in by doing the following:

**App.js:**
```js
// If a DOM element with a data-blog attribute exists, load the blog application
if (document.querySelectorAll('[data-blog]').length) {
  System.import('./BlogApp');
};
```

**BlogApp/index.js**
```js
import BlogPagination from './BlogPagination'
import BlogPost from './BlogPost'

new BlogPagination();
new BlogPost();
```

For even more control, use Example 2 to asynchronously load infrequently used blog modules:

**BlogApp/index.js**
```js
import BlogPagination from './BlogPagination'
import BlogPost from './BlogPost'

new BlogPagination();
new BlogPost();

if (document.querySelectorAll('[data-blog-tags]').length) {
  System.import('./BlogTags').then(module => new module.default());
};
```