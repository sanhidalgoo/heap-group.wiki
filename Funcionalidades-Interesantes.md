# Funcionalidades Interesantes

## Descargar un documento pdf de la Orden

## Filtrar cervezas por precio mínimo y precio máximo 
Nuestra página de cervezas principal permite el filtrado de las cervezas según su precio mínimo y su precio máximo. el controlador asociado es `User/BeerController` y su método inicia en la linea 14, este método hace uso dede un scope de filtrado, el cual, se encuentra en el modelo `Beer` e inicia en la linea 227. los siguientes textos resaltados son un [link al código del controlador](https://github.com/sanhidalgoo/heap-group/blob/main/app/Http/Controllers/User/BeerController.php):
<img width="416" alt="image" src="https://user-images.githubusercontent.com/52968645/160847710-c953a8fb-7cee-4a0b-bd96-6c84f26e8b3a.png">

 y un [link al código del modelo](https://github.com/sanhidalgoo/heap-group/blob/main/app/Models/Beer.php):
<img width="362" alt="image" src="https://user-images.githubusercontent.com/52968645/160847618-85f69e1a-aded-48df-b0fe-11341323e5d3.png">


## Ranking por rating de cervezas

## Página personalizada de error 404