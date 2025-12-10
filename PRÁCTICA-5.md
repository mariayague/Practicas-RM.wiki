# PRÁCTICA 5: Laser Mapping
El objetivo de esta práctica es desarrollar un algoritmo de navegación que permita al robot explorar de forma autónoma un entorno de almacén mientras genera un mapa preciso de la zona utilizando datos de sensor LIDAR.

## API de robot
* `HAL.getPose3d().x`: para conseguir la posición x del robot.
* `HAL.getPose3d().y`: para conseguir la posición y del robot.
* `HAL.getPose3d().yaw`: para conseguir la orientación del robot.
* `HAL.getOdom().x`: para obtener la coordenada X aproximada del robot (con ruido).
* `HAL.getOdom().y`: para obtener la coordenada Y aproximada del robot (con ruido).
* `HAL.getOdom().yaw`: para obtener la posición de orientación aproximada del robot (con ruido).
* `HAL.getOdom2().x`: para obtener la coordenada X aproximada del robot (con más ruido que getOdom).
* `HAL.getOdom2().y`: para obtener la coordenada Y aproximada del robot (con más ruido que getOdom).
* `HAL.getOdom2().yaw`: para obtener la posición de orientación aproximada del robot (con más ruido que getOdom).
* `HAL.getOdom3().x`: para obtener la coordenada X aproximada del robot (con aún más ruido que getOdom).
* `HAL.getOdom3().y`: para obtener la coordenada Y aproximada del robot (con aún más ruido que getOdom).
* `HAL.getOdom3().yaw`: para obtener la posición de orientación aproximada del robot (con aún más ruido que getOdom).
* `HAL.getLaserData()`: para obtener los datos del LIDAR. Lo cual consiste en 360 valores.
* `WebGUI.poseToMap(x, y, yaw)`: convierte una posición del sistema de coordenadas del mundo de gazebo a un píxel de mapa.
* `WebGUI.setUserMap(map)`: muestra el mapa construido por el usuario en la interfaz de usuario. Representa los valores del campo que se han asignado a la matriz pasada como parámetro. Acepta como entrada una matriz numpy uint8 bidimensional cuyos valores pueden variar de 0 a 255 (escala de grises). La matriz debe tener 970 píxeles de alto y 1500 píxeles de ancho.


## Navegación

Para la navegación del robot se utiliza un algoritmo de Planificación de Cobertura (Coverage Path Planning) basado en una Máquina de Estados Finitos (FSM). El objetivo es recorrer el almacén utilizando un algoritmo en zig-zag.

**ESTADOS de la FSM:**

* **Orientación inicial** (`STATE_TURN_LEFT_1`): Al iniciar, el robot gira 90º.

* **Barrido Lineal** (`STATE_FORWARD` / `STATE_FORWARD_NEXT`): El robot avanza en línea recta a una velocidad constante (`FORWARD_V`). Monitorea el sensor láser constántemente así si detecta una distancia menor a `OBSTACLE_THRESHOLD`, detiene el robot y pasa a hacer el cambio de dirección (maniobra en U).

* **Maniobra en U:** El robot ejecuta una secuencia de tres pasos para cambiar de carril: 
    * Giro de 90º: Gira hacia la dirección del siguiente carril (`STATE_TURN_`). 
    * Avanza recto 1 metro (`STATE_FORWARD_1M`). 
    * Giro de 90º: Vuelve a girar para quedar paralelo a la trayectoria anterior, pero en sentido opuesto.


Se utiliza un controlador proporcional (P-Controller) para los giros, minimizando el error angular entre la orientación actual (odom.yaw) y el objetivo (target_yaw), así se asegura que haya giros precisos.


## Dibujar mapa

La construcción del mapa se realiza mediante una Rejilla de Ocupación (Occupancy Grid Map). El entorno se discretiza en una matriz de celdas (MAP_HEIGHT x MAP_WIDTH), donde cada celda representa una coordenada del mundo real convertida a índices de matriz.


* Valores de la Rejilla:
    * Gris (127): Espacio desconocido (valor inicial).
    * Blanco (255): Espacio libre (FREE).
    * Negro (0): Obstáculo u ocupado (OCCUPIED).

* Actualización mapa, celdas libres: Para cada haz del láser, se calcula la posición absoluta del robot y el ángulo. Se calcula la distancia detectada por el láser. Se itera paso a paso (cada 1 cm) desde la posición del robot hasta el punto donde el laser ha detectado obstáculo. Todas las celdas que detecta como infinito se marcan como blanco (255). El láser es capaz de detectar objetos en un radio de 3.5 metros, por lo que esté más lejos de esa distancia es lo que marca como infinito.

* Actualización mapa, celdas ocupadas: Se calcula la coordenada exacta (X, Y) donde el láser impactó. Esa celda específica se marca como 0 (negro) en la matriz del mapa.

Para poder convertir las coordenadas se utiliza la función `WebGUI.poseToMap` para transformar las coordenadas del mundo físico a índices de la matriz de imagen, de manera que permite visualizar el mapa en tiempo real en la interfaz.

Video probando el láser y como ir actualizando el mapa:

https://github.com/user-attachments/assets/920963e7-f022-40d2-81c8-058f8e1241bf


## Bayes
Para no confiar plenamente en una sola lectura de los sensores se aplica el teorema probabilístico de Bayes, lo que permite crear un mapa acumulando evidencia matemática para filtrar el ruido de los sensores.

La función `update_map_bayes` proyecta los rayos del láser y resta valor a todas las celdas en las que el rayo NO ha detectado obstáculo y suma valor a la celda donde el rayo impacta, marcándola como obstáculo. Así las celdas van acumulando valores con el tiempo, volviéndose negras (ocupadas) o blancas (libres) cuando la evidencia sea suficiente, manteniéndose los valores dentro de unos límites (`L_MIN` y `L_MAX`) para permitir que el mapa se actualice si el entorno cambia.

La regla original de Bayes utiliza multiplicaciones y divisiones, pero en este caso aplicamos logaritmos para poder simplificar las operaciones a sumas y restas:
``` py
L_FREE = math.log(P_FREE / (1 - P_FREE))  # Probabilidad de libre
L_OCC = math.log(P_OCC / (1 - P_OCC))  # Probabilidad de ocupado
``` 


## Implementaciones
He probrado los siguientes algoritmos de navegación:


* **Zig-zag**: Se obtiene una navegación bastante buena y mapea bien el almacén. 


<img width="673" height="486" alt="horizontal-izq" src="https://github.com/user-attachments/assets/da86800e-c1ca-42b0-aea1-5694fab52efc" />


<img width="673" height="486" alt="horizontal-vert" src="https://github.com/user-attachments/assets/6c192331-082a-4a64-a928-ad805a196072" />


https://github.com/user-attachments/assets/d9c97861-899d-428d-9c4b-a6fe47db850b




* **Aletario entre 90º y -90º**: Una navegación basada en dos estados (`FORWARD` y `TURN`), el robot avanza recto hasta que detecta un obstáculo a menos de 1 metro entonces gira aleatoriamente hacia la derecha o hacia la izquierda.

<img width="673" height="486" alt="random90" src="https://github.com/user-attachments/assets/a18b7f54-4db6-46f7-a1d0-6f10e427a631" />

https://github.com/user-attachments/assets/8076766f-90e6-41da-a19c-832a8ed04ee2




* **Aleatorio**: Una navegación basada en dos estados también (`FORWARD` y `TURN`), el robot avanza recto hasta que detecta un obstáculo a menos de 1 metro entonces gira un ángulo aleatorio. Esto no es una buena técnica ya que se tarda mucho en mapear todo el almacén y además pasa por zonas ya conocidas lo que es poco óptimo.

<img width="473" height="286" alt="random" src="https://github.com/user-attachments/assets/301df58b-ada0-47e7-936e-249c17c4c73c" />

## Odometría
**ODOM 1:**

<img width="473" height="286" alt="image" src="https://github.com/user-attachments/assets/2036bb11-c122-43c3-87b3-fd3b5fc6735d" />


**ODOM 2:** Añade ruido, se ve que no hace los giros bien y acumula error.

<img width="473" height="286" alt="image" src="https://github.com/user-attachments/assets/d38667fc-055e-470b-a774-40a0d2d04857" />


**ODOM 3:** Añade aún más ruido y se acumula más error.

<img width="473" height="286" alt="image" src="https://github.com/user-attachments/assets/13a5a5de-4467-49c1-b8a6-c1ee6930399c" />

## Posibles mejoras
Para una mejor localización se podría implementar una solución SLAM, que corrija la posición del robot usando sus sensores en lugar de confiar en la odometría ya que se ha comprobado que puede añadir mucho ruido. 
El algoritmo podría mejorarse sustituyendo los cáculos del trazado de rayos por operaciones vectoriales utilizando la librería `NumPy`, reduciendo el tiempo de cálculo y haciendo el algoritmo más óptimo. 

## Problemas
A pesar de que el algoritmo de navegación y mapeado son correctos el error acumulativo en la estimación de la posición provoca que, después de algunos giros y desplazamientos, las nuevas lecturas del láser no coincidan perfectamente con el mapa, generando paredes dobles o borrosas, estos efectos se ven aumentados al utilizar `HAL.getOdom2()` y `HAL.getOdom3()`. 
Además, en ocasiones el Real Time Factor (RTF) era demasiado pequeño lo que dificultaba ajustar el comportamiento del robot.

## Conclusiones
Esta práctica permite comprobar la eficacia de métodos probabilísticos (Bayes, en este caso) en la construcción de mapas. La implementación del filtro de Bayes es muy importante para generar un buen mapa capaz de filtrar el ruido y diferenciar claramente entre espacio libre y obstáculos a medida que se acumula evidencia. Además, se ha comprobado que un algoritmo de navegación determinista, como el barrido en zig-zag mediante una Máquina de Estados, es mejor que los algoritmos de movimiento aleatorio en cuanto a la eficiencia de cobertura y tiempo de ejecución, garantizando una exploración de la totalidad del almacén.

***
* Autora: María Yagüe Llamas
* Asignatura: Robótica Móvil

