# Funcionalidades Interesantes

## Descargar un documento pdf de la Orden

## Filtrar cervezas por precio mínimo y precio máximo 
Nuestra página de cervezas principal permite el filtrado de las cervezas según su precio mínimo y su precio máximo. el controlador asociado es `User/BeerController` y su método inicia en la linea 14, este método hace uso dede un scope de filtrado, el cual, se encuentra en el modelo `Beer` e inicia en la linea 227. los siguientes textos resaltados son un [link al código del controlador](https://github.com/sanhidalgoo/heap-group/blob/main/app/Http/Controllers/User/BeerController.php):

<img width="416" alt="image" src="https://user-images.githubusercontent.com/52968645/160847710-c953a8fb-7cee-4a0b-bd96-6c84f26e8b3a.png">

 y un [link al código del modelo](https://github.com/sanhidalgoo/heap-group/blob/main/app/Models/Beer.php):

<img width="362" alt="image" src="https://user-images.githubusercontent.com/52968645/160847618-85f69e1a-aded-48df-b0fe-11341323e5d3.png">

Su vista asociada es `resources/views/userspace/beers/index.blade.php`. Una imágen de los filtros siendo aplicados:

<img width="946" alt="image" src="https://user-images.githubusercontent.com/52968645/160848491-1b259098-b63f-4b12-830e-8bf91669ea8a.png">



## Ranking por rating de cervezas

A través de una sección de ranking, se permite ver el top 10 de cervezas con mejores promedios de calificaciones. el controlador asociado es `User/BeerController` y su método inicia en la linea 39. el siguiente texto resaltado es un [link al código del controlador](https://github.com/sanhidalgoo/heap-group/blob/main/app/Http/Controllers/User/BeerController.php):

<img width="430" alt="image" src="https://user-images.githubusercontent.com/52968645/160849184-ce58d028-91f8-4134-bdcd-0ab22ca6548e.png">


Su vista asociada es `resources/views/userspace/beers/ranking.blade.php`. Una imágen del ranking mostrando las primeras posiciones:
<img width="956" alt="image" src="https://user-images.githubusercontent.com/52968645/160848285-fbae8834-1063-4384-86f1-9d4cad8f6dcb.png">


## Página personalizada de error 404