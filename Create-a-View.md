## Create a View

The view below is completely standalone. Create it at the root of your views folder and name it `demo-datagrid.blade.php`.

```html
<html>
    <head>
        <link rel="stylesheet" type="text/css" href="https://cdnjs.cloudflare.com/ajax/libs/twitter-bootstrap/3.3.6/css/bootstrap.min.css">
        <link rel="stylesheet" type="text/css" href="https://cdnjs.cloudflare.com/ajax/libs/bootstrap-table/1.10.0/bootstrap-table.min.css">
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

    <script type="text/javascript" src="https://cdnjs.cloudflare.com/ajax/libs/jquery/2.2.0/jquery.min.js"></script>
    <script type="text/javascript" src="https://cdnjs.cloudflare.com/ajax/libs/twitter-bootstrap/3.3.6/js/bootstrap.min.js"></script>
    <script type="text/javascript" src="https://cdnjs.cloudflare.com/ajax/libs/bootstrap-table/1.10.0/bootstrap-table.min.js"></script>
</html>
```

The rendering is done by the blade command `{!! datagrid($datagrid) !!}`, and this is all you need to render a Datagrid (apart from jQuery).