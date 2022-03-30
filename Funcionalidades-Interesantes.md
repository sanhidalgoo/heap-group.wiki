# Funcionalidades Interesantes

## Descargar un documento pdf de la Orden
En la página se pueden descargar las órdenes de los usuarios como PDF una vez se ingresa a ver el detalle de cada una.
![image](https://user-images.githubusercontent.com/52968530/160851994-7f2ab0aa-5282-44f6-ade6-a995d2d4e848.png)
![image](https://user-images.githubusercontent.com/52968530/160852117-36bc4f64-29d7-445a-90a9-1598578924a5.png)

Esto se implementó gracias a [este tutorial](https://www.itsolutionstuff.com/post/laravel-8-pdf-laravel-8-generate-pdf-file-using-dompdfexample.html) donde se utiliza la librería `barryvdh/laravel-dompdf` de Packagist. Generando así una ruta y un método de descarga en el controlador de órdenes.

```php
    public function download($id)
    {
        $order = Order::findOrFail($id);
        $viewData = [];
        $viewData["subtitle"] =  $order->getId();
        $viewData["order"] = $order;
        $viewData["orderItems"] = $order->orderItems()->get();
        $pdf = PDF::loadView('userspace.orders.pdf', $viewData);

        return $pdf->download($id . '-order.pdf');
    }
```


## Filtrar cervezas por precio mínimo y precio máximo 
Nuestra página de cervezas principal permite el filtrado de las cervezas según su precio mínimo y su precio máximo. el controlador asociado es `User/BeerController` y su método inicia en la linea 14, este método hace uso dede un scope de filtrado, el cual, se encuentra en el modelo `Beer` e inicia en la linea 227. los siguientes textos resaltados son un [link al código del controlador](https://github.com/sanhidalgoo/heap-group/blob/main/app/Http/Controllers/User/BeerController.php):

```php
public function index(Request $request)
    {
        $viewData = [];
        $beers = Beer::filter()->get();
        $viewData["beers"] = $beers;
        $viewData["beersInCart"] = session()->get("beers") ?? [];
        $viewData = array_merge($viewData, $request->all());
        return view('userspace.beers.index')->with("viewData", $viewData);
    }
```

 y un [link al código del modelo](https://github.com/sanhidalgoo/heap-group/blob/main/app/Models/Beer.php):

```php
public function scopeFilter($query)
    {
        if (request('price_min')) {
            $query->where('price', '>=', request('price_min'));
        }
        if (request('price_max')) {
            $query->where('price', '<=', request('price_max'));
        }
        return $query;
    }
```

Su vista asociada es `resources/views/userspace/beers/index.blade.php`. Una imágen de los filtros siendo aplicados:

<img width="946" alt="image" src="https://user-images.githubusercontent.com/52968645/160848491-1b259098-b63f-4b12-830e-8bf91669ea8a.png">



## Ranking por rating de cervezas

A través de una sección de ranking, se permite ver el top 10 de cervezas con mejores promedios de calificaciones. el controlador asociado es `User/BeerController` y su método inicia en la linea 39. el siguiente texto resaltado es un [link al código del controlador](https://github.com/sanhidalgoo/heap-group/blob/main/app/Http/Controllers/User/BeerController.php):

```php
public function ranking()
    {
        $beers = Beer::all();
        $beers = $beers->sortBy(function ($beer) {
            return $beer->getRating();
        }, 0, true);

        $viewData = [];
        $viewData["beers"] = $beers;
        $viewData["beersInCart"] = session()->get("beers") ?? [];
        return view('userspace.beers.ranking')->with("viewData", $viewData);
    }
```


Su vista asociada es `resources/views/userspace/beers/ranking.blade.php`. Una imágen del ranking mostrando las primeras posiciones:
<img width="956" alt="image" src="https://user-images.githubusercontent.com/52968645/160848285-fbae8834-1063-4384-86f1-9d4cad8f6dcb.png">


## Página personalizada de error 404
En caso de ingresar a un recurso inexistente, aparece la página 404:
![image](https://user-images.githubusercontent.com/52968530/160853224-354d845b-b4fd-4975-b9ef-2aaa9f538738.png)

En Laravel, la implementación de esto es tan simple como tener una carpeta `errors` en las vistas, donde se agregan los archivos por código que representan cada uno de los errores (403.blade.php, 404.blade.php, etc).

Agregamos en el layouts general un layout para los errores llamado `error.blade.php`.