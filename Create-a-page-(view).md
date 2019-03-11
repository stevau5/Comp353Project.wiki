To create a page simply create a php file in `app/views/`. We will call our page `test.php`. Your php page should contain the following code:
```html
<head>
    <!-- link and script tags that should be added to all pages -->
    <?php include 'components/head.php' ?>
    <!-- link and script tags with the same name as this view --> 
    <?php include 'components/view_includes.php' ?>
    <title>test</title>
</head>
<body>
    <!-- html for the header content --> 
    <?php include 'components/header.php' ?>
    <main>
        <!-- page content here ... -->
    </main>
    <!-- html for the footer content -->
    <?php include 'components/footer.php' ?>
</body>
```
Save the file and you can now navigate to the page in your browser by going to `localhost/COMP353Project/test`. The page should be blank with only the header(navigation bar) displayed at the top.

The `components/head.php` include is just meta, link, and script tags that should be included in every page (ex: bootstrap, JQuery, app.css, etc..). You can view the file directly by navigating to `app/views/components/head.php`.

The `components/view_includes.php` include is more dynamic. In short, it will add link and style tags that match the dierctory and filename of this view relative to the js and css directories in `public/`. What does this mean? It means that if you create a view like 'app/views/a/b/c/test_view.php' and then create a js file in `public/js/a/b/c/test_view.js` , the app will automatically link the js file via script tag to your view. If you wish to see the magic yourself you can have a look at `app/views/components/view_includes.php`.

**IMPORTANT:** Try not to use directory/view names that match `components/*`, `core/*`, or `lib/*` as these might clash with the some of the files in those directories. So for example, **DO NOT** create a view called `app/views/core/app.php` as it conflicts with names in `public/js/core` and `public/css/core`.

---

## Adding some content
Next we will add some content to the page. Edit `app/views/test.php` with the following:
```html
<head>
    <!-- link and script tags that should be added to all pages -->
    <?php include 'components/head.php' ?>

    <!-- link and script tags for highlight js library -->
    <link rel="stylesheet" href="./public/css/lib/highlight/custom.css" />
    <script type="text/javascript" src="./public/js/lib/highlight/highlight.pack.js"></script>

    <!-- link and script tags with the same name as this view --> 
    <?php include 'components/view_includes.php' ?>
    <title>test</title>
</head>
<body>
    <!-- html for the header content --> 
    <?php include 'components/header.php' ?>
    <main>
        <!-- page content here ... -->
        <h1>It Works! <i class="far fa-smile"></i></h1>
        <pre><code class="php"><?php echo "\$view = '" . $view . "'\n" . "\$data = "; print_r($data); ?></code></pre>
    </main>
    <!-- html for the footer content -->
    <?php include 'components/footer.php' ?>
</body>
```
Save the file and you can now navigate to the page in your browser by going to `localhost/COMP353Project/test`. The page should have the header at the top of the page with a message saying `It Works!`. Only it doesn't, not completely. highlight.js is not applying syntax highlighting to our code block. In order to get highlight.js to work we need to initialize it. Create the file `public/js/test.js` and add the following:
```js
// initialize highlight.js
hljs.initHighlightingOnLoad();

$(document).ready(() => {
    // code to execute after DOM is fully loaded...
});
```
Now if you reload the page you will see highlight.js syntax highlighting applied.

Now you may be wondering, what is `$view` and `$data`? These variables are available within every view you create. `$view` is the name of the view, in our case `test`. `$data` is an [associative array](http://php.net/manual/en/language.types.array.php) containing the [query string](https://en.wikipedia.org/wiki/Query_string) parameters. So for example, if you change the url to `localhost/COMP353Project/test?id=1&name=bob&friends[]=dot&friends[]=enzo&friends[]=frisket&friends[]=phong` you should get the following output in the code block:
![create-a-page-(view)_1.png](https://github.com/stevau5/Comp353Project/blob/master/wiki/assets/create-a-page-(view)_1.png)

Next see:
- [Database Objects (model)](https://github.com/stevau5/Comp353Project/wiki/Creating-Data-Objects-(Model))