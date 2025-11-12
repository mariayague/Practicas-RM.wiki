# Práctica 4: Global Navigation using TeleTaxi
El objetivo de esta práctica es implementar la lógica de un algoritmo de Planificación de Ruta de Gradiente (GPP). Una vez seleccionado un destino, este algoritmo busca el camino más corto hacia él, evitando chocar con los obstáculos. Con esto, es posible que el robot vaya al destino marcado de forma autónoma y siga el camino más corto.

## API de robot
* `WebGUI.showNumpy(numpy)`: muestra el campo de planificación de la ruta de gradiente en la interfaz de usuario. Representa los valores del campo que se han asignado a la matriz pasada como parámetro. Acepta como entrada una matriz numpy uint8 bidimensional cuyos valores pueden variar de 0 a 255 (escala de grises). Para tener una cuadrícula con la misma resolución que el mapa, la matriz debe ser de 400x400.

* `WebGUI.showPath(array)`: muestra un camino en el mapa. El parámetro debe ser una matriz 2D que contenga cada uno de los puntos de la ruta.

* `WebGUI.getTargetPose()`: devuelve x,y coordenadas de la desición elegida en el mundo. El destino se establece haciendo clic en la imagen del mapa.

* `WebGUI.getMap(url)`: devuelve una matriz numpy con los datos de imagen en escala de grises como una matriz de 2 dimensiones. La URL del mapa de navegación global es ‘/resources/exercises/global_navigation/images/cityLargenBin.png’.

* `WebGUI.rowColumn(vector)`: devuelve el índice en coordenadas de mapa correspondientes al vector en coordenadas del mundo pasado como parámetro.

## Mapa
La imagen del mapa tiene una resolución de 400x400 píxeles e indica si hay un obstáculo o no por su color. El mapa en el mundo del Gazebo tiene su centro en [0, 0] y tiene un ancho y una altura de 500 metros. Por lo tanto, cada uno de los píxeles de la imagen del mapa representa una celda en el mundo del Gazebo con un ancho y una altura de 1,25 metros. Además en el mundo gazebo las coordenadas vienen dadas como (y,x). Para poder trabajar en el programa hay que hacer la conversión de coordenadas del mundo a coordenadas del mapa, esto se consigue con la función `WebGUI.rowColumn(vector)`.

## Vídeo implementación


## Conclusión

***
* Autora: María Yagüe Llamas
* Asignatura: Robótica Móvil
