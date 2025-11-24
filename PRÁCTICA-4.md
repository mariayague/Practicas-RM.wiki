# Práctica 4: Global Navigation using TeleTaxi
El objetivo de esta práctica es implementar la lógica de un algoritmo de Planificación de Ruta de Gradiente (GPP). Una vez seleccionado un destino, este algoritmo busca el camino más corto hacia él, evitando chocar con los obstáculos. Con esto, es posible que el robot vaya al destino marcado de forma autónoma y siga el camino más corto.


## API de robot
* `WebGUI.showNumpy(numpy)`: muestra el campo de planificación de la ruta de gradiente en la interfaz de usuario. Representa los valores del campo que se han asignado a la matriz pasada como parámetro. Acepta como entrada una matriz numpy uint8 bidimensional cuyos valores pueden variar de 0 a 255 (escala de grises). Para tener una cuadrícula con la misma resolución que el mapa, la matriz debe ser de 400x400.

* `WebGUI.showPath(array)`: muestra un camino en el mapa. El parámetro debe ser una matriz 2D que contenga cada uno de los puntos de la ruta.

* `WebGUI.getTargetPose()`: devuelve x,y coordenadas de la desición elegida en el mundo. El destino se establece haciendo clic en la imagen del mapa.

* `WebGUI.getMap(url)`: devuelve una matriz numpy con los datos de imagen en escala de grises como una matriz de 2 dimensiones. La URL del mapa de navegación global es ‘/resources/exercises/global_navigation/images/cityLargenBin.png’.

* `WebGUI.rowColumn(vector)`: devuelve el índice en coordenadas de mapa correspondientes al vector en coordenadas del mundo pasado como parámetro.

## Mapa y expansión
La imagen del mapa tiene una resolución de 400x400 píxeles e indica si hay un obstáculo o no por su color. El mapa en el mundo del Gazebo tiene su centro en [0, 0] y tiene un ancho y una altura de 500 metros. Por lo tanto, cada uno de los píxeles de la imagen del mapa representa una celda en el mundo del Gazebo con un ancho y una altura de 1,25 metros. Además, en el mundo Gazebo las coordenadas vienen dadas como (y,x). Para poder trabajar en el programa hay que hacer la conversión de coordenadas del mundo a coordenadas del mapa, esto se consigue con la función `WebGUI.rowColumn(vector)`.

El primer paso es generar un mapa de expansión que vaya desde el objetivo hasta el coche. El cálculo comienza cuando se coloca un objetivo sobre el mapa: la posición marcada se convierte en la celda con coste cero y el programa inicia una expansión que recorre todas las celdas adyacentes, tanto en sus perpendiculares como diagonales, asignando a cada una un coste equivalente a la distancia acumulada desde la meta. La expansión se realiza tipo BFS, pero considerando que moverse en diagonal es más alto, de manera que la onda de expansión no es simétrica. Esta propagación se detiene cuando alcanza la celda donde se encuentra el coche, momento en el cual el campo de pesos ya contiene la información necesaria para reconstruir la ruta más óptima.

En la siguiente imagen se muestra como se han asignado los costes a cada celda:

![](https://jderobot.github.io/RoboticsAcademy/assets/images/exercises/global_navigation/weights.png)

Video expansión del mapa:

https://github.com/user-attachments/assets/2e86b1ab-2c3d-47cd-a64a-632cd760bdad

## Penalización muros
Una vez calculado el mapa de costes y este se ha expandido se añade una penalización a las celdas adyacentes a obstáculos. Para conseguir esto, se calcula un mapa que añade un coste extra a modo de penalización a esas celdas que sean adyacentes a celdas de color negro, es decir, tienen valor de 0. Con esto se consigue un mapa que bordea las carreteras con un linea más blanca que es la penalización que se suma al coste que ya tiene la celda.
Esta técnica es útil para evitar chocar con los obstáculos ya que las celdas adyacentes a estos tendrán un coste notablemente mayor y a la hora de planificar la ruta en la medida de lo posible no serán visitadas. También ayuda a que el robot vaya lo más centrado posible por las carreteras.
Así se crea una especie de zona de repulsión que desincentiva que el robot circule pegado a las paredes, empujándolo de forma natural hacia zonas más amplias y seguras. Este coste inflado se suma al campo de costes original, de forma que la ruta óptima resultante no solo minimiza la distancia, sino también el riesgo de acercarse demasiado a los límites del entorno.

En la siguiente imagen se muestra como se carga el mapa con penalización en todos sus muros:

<img width="756" height="218" alt="Screenshot from 2025-11-17 21-21-53" src="https://github.com/user-attachments/assets/786d3efe-e2e8-4914-9de9-f114ac7165ff" />

Video expansión muros: 

https://github.com/user-attachments/assets/359df807-2ec1-4132-88d4-516b90ba27da


## Navegación
El proceso por el que el robot elige su ruta y navega hacia el objetivo se basa en transformar el mapa en un campo de costes que indica, para cada celda, lo “caro” que es alcanzarla desde el objetivo. Este algoritmo de navegación permite que el robot vaya “atrayéndose” hacia la meta siguiendo un gradiente descendente. 

Una vez finalizada la expansión y sumada esa inflación o penalización de obstáculos el robot está listo para reconstruir la ruta. Este proceso parte desde la celda donde se encuentra el coche, se examinan todas las celdas vecinas y se selecciona aquella cuyo coste es menor. Esa celda representa el siguiente paso hacia la meta. Repitiendo este proceso celda a celda, el robot obtiene una secuencia de puntos que componen el camino más barato según el campo generado. Esta reconstrucción avanza siempre en descenso en el mapa de pesos que culmina en el objetivo. 
El programa está diseñado de tal manera que el robot va eligiendo la dirección a la que se moverá en cada iteración, es decir, ve sus celdas adayacentes, escoge la que tenga menor coste y se mueve hacia ella, de esta manera va avanzando al objetivo. Se calcula "paso a paso" y no una ruta completa para permitir que si se cambia el objetivo antes de llegar a este, el robot se pare, se vuelva a expandir el mapa con el nuevo objetivo y cambie su rumbo hacia el nuevo objetivo.

La navegación utiliza un seguimiento sencillo de la ruta: el coche elige un punto adelantado de la trayectoria y ajusta su velocidad angular para orientarse hacia él. La velocidad lineal permanece estable mientras el robot corrige su rumbo suavemente, avanzando tramo a tramo y recalculando continuamente la dirección adecuada. Cuando la ruta se agota, lo que significa que el robot ha alcanzado la meta, las velocidades se anulan y el sistema confirma que el destino ha sido alcanzado. 


## Vídeo implementación

https://github.com/user-attachments/assets/089be2db-9dfe-4b72-982a-a5730ccbb18e

https://github.com/user-attachments/assets/ad90dbd0-202a-4013-a530-3b4a26b58240

* Vídeo doble destino

https://github.com/user-attachments/assets/7ebd05db-557f-4a21-9ce7-6e0a16c71b31

* Vídeo destino lejano

https://github.com/user-attachments/assets/9fc44241-55d5-4fbc-b228-322e961ad576





## Problemas
A la hora de realizar la práctica encontré problemas con la suma de la penalización alrededor de los objetos. Planteé la lógica de la suma de la penalización al coste de la celda como: `new_cost = current_cost + cost + penalty`. Para calcular los costes de cada celda a la hora de expandir el mapa sí que es correcto aplicar `new_cost = current_cost + cost` pero en cuanto se expandiese el mapa y llegase a una celda pegada a un objeto y se le sumase la penalización el `current_cost` se dispararía en la siguiente iteración y "arrastraría" la penalización a celdas que no son adyacentes a obstáculos. Para solucionar el problema opté por calcular por separados los mapas de expansión de costes y el de penalizaciones y sumarlos después de expandir. 

Otro punto que me complicó el desarrollo de la práctica fue entender como trabajaba el mapa, que era capz de interpretar y como lo hacía, puesto que las coordenadas que devuelve `WebGUI.rowColumn()` son al revés de lo que me esperaba, devuelve (column, row) y a la hora de pasarle las coordenadas al mapa se debe hacer como `mapa[row, column]` y estos cambios de coordenadas en algunos momentos me supuso algún error en el código.

## Conclusión
Trabajando todos estos aspectos, el robot combina planificación global, seguridad en la distancia a obstáculos y control de movimiento en un proceso fluido que lo guía desde cualquier punto del mapa hasta la posición indicada por el usuario. 

***
* Autora: María Yagüe Llamas
* Asignatura: Robótica Móvil
