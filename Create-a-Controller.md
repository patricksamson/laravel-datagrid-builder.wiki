## Add a Route

Add this in your `routes.php` file

```php
Route::controller('/datagrid', 'DatagridController');
```


## Create a Controller

Add this in your `routes.php` file

```php
<?php
namespace App\Http\Controllers;

use App\Http\Controllers\Controller;
use Lykegenes\DatagridBuilder\DatagridBuilder;

class DatagridController extends Controller
{

    public function getIndex(DatagridBuilder $builder)
    {
        $datagrid = $builder->create('App\Datagrids\SampleDatagrid', [
            'method'     => 'GET',
            'url'        => '/datagrid/api-response',
        ]);

        return view('demo-datagrid', compact('datagrid'));
    }

    public function getApiResponse()
    {
        // Return some JSON here
    }

}

```