## Next Steps

Now, if you go to `http://localhost/datagrid` in your browser, you should see an empty Datagrid!

But you probably want to add some data to it. Currently, the `GetApiResponse()` function in the `DatagridController` isn't returning anything. Replace it with this : 

```php
public function getApiResponse()
{
    return response()->json([
        'data' => [
            ['id' => 1, 'name' => 'Declan Kihn', 'email' => 'qschmitt@yahoo.com', 'created_at' => '2001-12-11T03:20:32+00:00'],
            ['id' => 2, 'name' => 'Kamron Carter', 'email' => 'orolfson@gmail.com', 'created_at' => '1999-01-11T03:20:32+00:00'],
            ['id' => 3, 'name' => 'Declan Huel', 'email' => 'ihansen@yahoo.com', 'created_at' => '2004-12-22T03:20:32+00:00'],
        ],
    ]);
}
```

Refresh the page in your browser and you should see the data.

I recommend another of my packages, [Laravel Api Response](https://github.com/Lykegenes/laravel-api-response), along with a great package from The PHP League named [Fractal](https://github.com/thephpleague/fractal) to easily build and manage your API. 