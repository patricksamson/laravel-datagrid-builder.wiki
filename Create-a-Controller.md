## Add a Route

Add this in your `routes.php` file

```php
Route::controller('/datagrid', 'DatagridController');
```


## Create a Controller

```php
<?php
namespace App\Http\Controllers;

use App\Http\Controllers\Controller;
use Lykegenes\DatagridBuilder\DatagridBuilder;

class DatagridController extends Controller
{

    public function getIndex(DatagridBuilder $builder)
    {
        $datagrid = $builder->create('App\Datagrids\UsersDatagrid')
            ->setUrl('/datagrid/api-response');

        return view('demo-datagrid', compact('datagrid'));
    }

    public function getApiResponse()
    {
        // Return some JSON here.
        // We will add it later in this tutorial.
    }

}

```