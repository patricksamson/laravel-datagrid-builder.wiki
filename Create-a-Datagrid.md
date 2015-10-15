## Create a Datagrid

You could create a folder to keep your Datagrid classes organized. Something like `/app/Datagrids`.
Create the `UsersDatagrid.php` file below.

```php
<?php
namespace App\Datagrids;

use Lykegenes\DatagridBuilder\Datagrid;

class UsersDatagrid extends Datagrid
{
    public function buildDatagrid()
    {
        $this->add('name', [
                 'label'      => 'Full Name',
             ])
             ->add('email')
             ->add('phone')
             ->add('created_at', [
                 'label'     => 'Created At',
                 'converter' => 'datetime',
             ])
             ->add('commands', [
                 'formatter'  => 'commands',
                 'sortable'   => false,
                 'searchable' => false,
             ]);
    }
}

```