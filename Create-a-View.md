## Create a View

The view below is completely standalone. Create it at the root of your views folder and name it `demo-datagrid.blade.php`.

```html
<html>
    <head>
        <link rel="stylesheet" type="text/css" href="//cdnjs.cloudflare.com/ajax/libs/twitter-bootstrap/3.3.5/css/bootstrap.min.css">
    </head>

    <body>
        <section id="container">
            <section id="main-content">
                <section class="wrapper">
                <div class="row">
                    <div class="col-lg-8 col-lg-offset-2">
                        {!! datagrid($datagrid) !!}
                    </div>
                </div>
                </section>
            </section>
        </section>
    </body>

    <script type="text/javascript" src="//cdnjs.cloudflare.com/ajax/libs/jquery/2.1.4/jquery.min.js"></script>
    <script type="text/javascript" src="//cdnjs.cloudflare.com/ajax/libs/twitter-bootstrap/3.3.5/js/bootstrap.min.js"></script>
</html>
```

The rendering is done by the blade command `{!! datagrid($datagrid) !!}`, and this is all you need to render a Datagrid (apart from jQuery).