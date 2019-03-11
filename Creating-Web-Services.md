> **Prior Assumption:** I assume that you have read and understood [Create a page (view)](https://github.com/stevau5/Comp353Project/wiki/Create-a-page-(view)) and [Create Data Objects (model)](https://github.com/stevau5/Comp353Project/wiki/Creating-Data-Objects-(Model)) and that you have created the files described in those articles.

A <a href="https://en.wikipedia.org/wiki/Web_service" target="_blank">Web Service</a> is any piece of software that makes itself available to other applications/systems and communicates over the internet. Most sites will make these services available via an [API](https://en.wikipedia.org/wiki/Application_programming_interface). We will do the same for our app. Note that the web services in our app will return (echo) and receive (through PUT and POST requests) data in JSON format.

## Creating a web service
We will create a new web service. Create the file `api/example.php` and add the following:
```php
<?php
// require the WebService base class
require_once __DIR__.'/../app/core/web_service.php';
// require any models that we need here, in this case it's only our model object that we created in the last article
require_once __DIR__.'/../app/models/m_employee.php';

class WSExample extends WebService
{
    // this function is overridden and called from the constructor of the WebService base class
    // here $request is a dynamic object that is constructed based on the type of request
    protected function serviceRequest($request)
    {
        // create an instance of our employee model
        $m_employee = new EmployeeModel;

        // if we receive a get request then we answer with a list of all employees (returns JSON)
        if($request->method == 'GET')
            $this->answer($m_employee->readAll());
    }
}

// create an instance of WSExample, this will call the constructor of WebService and kick things off ;)
new WSExample;

?>
```
I will try to explain what's going on in WebService class, specifically the `$request` object passed to `serviceRequest()` and the `answer()` method. If you feel like you could understand more by looking at the code then take a look at `app/core/web_service.php`.

**WebService class functions:**
```php
final protected function answer($data, $ok = true, $http_status_code = 500)
```
This function is used by a child class to easily provide a standard web service answer in JSON format. Here `$data` is the data that will json encoded, `$ok` is a flag that determines if anything went wrong with the request, and `$http_status_code` is an number that is used if something did go wrong with the request (this number should try to reflect the problem [link](https://www.restapitutorial.com/httpstatuscodes.html)). Usually, 200 means everything is ok and most other numbers mean there was a problem. For example, 500 just means that there was some kind of an error on the server side.

```php
private function _createRequestObject()
```
This function is called by the constructor and it creates the `$request` object that is passed to the `serviceRequest()` function. The $request object has the following structure:
```php
$data = Array
(
    [method] => $_SERVER['REQUEST_METHOD'] // The request method was used to access the page; i.e. 'GET', 'DELETE', 'POST', 'PUT'
    [name] => $_SERVER['REQUEST_URI'] // The URI which was given in order to access this page
    [params] => [] // associative array containing query string parameters for GET and DELETE requests
    [body] => [] // associative array containing the JSON decoded body for POST and PUT requests
)
```

---

## Using our Web Service
So now that we made a web service let's use it. Open the file `app/views/test.php` and replace with the following code:
```html
<head>
    <?php include 'components/head.php' ?>
    <link rel="stylesheet" href="./public/css/lib/highlight/custom.css" />
    <script type="text/javascript" src="./public/js/lib/highlight/highlight.pack.js"></script>

    <!-- This code was added -->
    <script type="text/javascript" src="./public/js/lib/axios/axios.min.js"></script>
    <!-- end -->

    <?php include 'components/view_includes.php' ?>
    <title>test</title>
</head>
<body>
    <?php include 'components/header.php' ?>
    <main>
        <div class="container">
            <h1>It Works! <i class="far fa-smile"></i></h1>
            <pre><code class="php"><?php echo "\$view = '" . $view . "'\n" . "\$data = "; print_r($data); ?></code></pre>
            
            <!-- This code was added -->
            <h4>API request to '/api/example.php'</h4>
            <pre><code id="output" class="json"></code></pre>
            <!-- end -->

        </div>
    </main>
    <?php include 'components/footer.php' ?>
</body>
```
Now we have a container with id `#output` to load the data for our request into. We will use axios to perform ajax requests to the server.
Modify the file `public/js/test.js` with the following:
```javascript
// initialize highlight.js
hljs.initHighlightingOnLoad();

$(document).ready(() => {
    try {
        // perform asynchronous GET request to '/Comp353Project/api/example.php'
        axios.get(App.root_dir+'/api/example.php').then(res => {
            if (res.data && res.data.status == 200) {
                var response = res.data;
                // stringify response JSON and insert it into our container with id '#output'
                $('#output').html(JSON.stringify(response, null, 2));
            }
        })
        .catch(error => {
            console.log(error);
        })
    }
    catch(error) {
        console.error(error);
    }
});
```
Now save the files and reload the page. You should get something that looks like the following:
![creating-web-services_1.png](https://github.com/stevau5/Comp353Project/blob/master/wiki/assets/creating-web-services_1.png)
