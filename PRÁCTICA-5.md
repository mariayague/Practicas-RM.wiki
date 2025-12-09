# PRÁCTICA 5: Laser Mapping
El objetivo de esta práctica es desarrollar un algoritmo de navegación que permita al robot explorar de forma autónoma un entorno de almacén mientras genera un mapa preciso de la zona utilizando datos de sensor LIDAR.

## API de robot
* HAL.getPose3d().x: para conseguir la posición x del robot.
* HAL.getPose3d().y: para conseguir la posición y del robot.
* HAL.getPose3d().yaw: para conseguir la orientación del robot.
* HAL.getOdom().x: para obtener la coordenada X aproximada del robot (con ruido).
* HAL.getOdom().y: para obtener la coordenada Y aproximada del robot (con ruido).
* HAL.getOdom().yaw: para obtener la posición de orientación aproximada del robot (con ruido).
* HAL.getOdom2().x: para obtener la coordenada X aproximada del robot (con más ruido que getOdom).
* HAL.getOdom2().y: para obtener la coordenada Y aproximada del robot (con más ruido que getOdom).
* HAL.getOdom2().yaw: para obtener la posición de orientación aproximada del robot (con más ruido que getOdom).
* HAL.getOdom3().x: para obtener la coordenada X aproximada del robot (con aún más ruido que getOdom).
* HAL.getOdom3().y: para obtener la coordenada Y aproximada del robot (con aún más ruido que getOdom).
* HAL.getOdom3().yaw: para obtener la posición de orientación aproximada del robot (con aún más ruido que getOdom).
* HAL.setW(): para establecer la velocidad angular.
* HAL.setV(): para establecer la velocidad lineal.
* HAL.getLaserData(): para obtener los datos del LIDAR. Lo cual consiste en 360 valores.
* WebGUI.poseToMap(x, y, yaw): convierte una posición del sistema de coordenadas del mundo de gazebo a un píxel de mapa.
* WebGUI.setUserMap(map): muestra el mapa construido por el usuario en la interfaz de usuario. Representa los valores del campo que se han asignado a la matriz pasada como parámetro. Acepta como entrada una matriz numpy uint8 bidimensional cuyos valores pueden variar de 0 a 255 (escala de grises). La matriz debe tener 970 píxeles de alto y 1500 píxeles de ancho.

## Navegación
El robot utiliza un algoritmo de Planificación de Cobertura (Coverage Path Planning) basado en una Máquina de Estados Finitos (FSM). El objetivo es recorrer el entorno desconocido realizando un barrido en "zigzag" para cubrir la mayor área posible.
Funcionamiento de la FSM:

* Orientación Inicial (STATE_TURN_LEFT_1): Al iniciar, el robot realiza un giro de 90º para alinearse con el eje de barrido deseado (generalmente Norte/Vertical).

* Barrido Lineal (STATE_FORWARD / STATE_FORWARD_NEXT): El robot avanza en línea recta a una velocidad constante (FORWARD_V). Monitorea continuamente el sensor láser frontal. Si detecta un obstáculo a una distancia menor a OBSTACLE_THRESHOLD (1.2m), detiene el avance y activa la secuencia de cambio de carril.

* Maniobra en U: Cuando se termina una línea de barrido, el robot ejecuta una secuencia de tres pasos para posicionarse en la siguiente línea paralela: 
> Giro de 90º: Gira hacia la dirección del siguiente carril (STATE_TURN_...). 
> Desplazamiento Lateral (STATE_FORWARD_1M): Avanza una distancia fija (1 metro) para separar las líneas de barrido. 
> Giro de 90º: Vuelve a girar para quedar paralelo a la trayectoria anterior, pero en sentido opuesto.

* Control de Giro: Se utiliza un controlador proporcional (P-Controller) para los giros, minimizando el error angular entre la orientación actual (odom.yaw) y el objetivo (target_yaw), asegurando giros precisos.


## Dibujar mapa
La construcción del mapa se realiza mediante una Rejilla de Ocupación (Occupancy Grid Map). El entorno se discretiza en una matriz de celdas (MAP_HEIGHT x MAP_WIDTH), donde cada celda representa una coordenada del mundo real convertida a índices de matriz.


* Valores de la Rejilla:

        Gris (127): Espacio desconocido (valor inicial).

        Blanco (255): Espacio libre (FREE).

        Negro (0): Obstáculo u ocupado (OCCUPIED).

* Proceso de Actualización: Para cada haz del láser, se calcula la posición absoluta del robot y el ángulo de incidencia: Se calcula la distancia detectada por el láser. Se itera paso a paso (cada 1 cm) desde la posición del robot hasta el punto de impacto. Todas las celdas intermedias atravesadas por el rayo se marcan como BLANCO (255), ya que el láser ha podido pasar a través de ellas sin chocar.

* Marcado de Obstáculos (Occupied Space): Se calcula la coordenada exacta (X, Y) donde el láser impactó (la punta del rayo). Esa celda específica se marca como NEGRO (0) en la matriz.

* Conversión de Coordenadas: Se utiliza la función WebGUI.poseToMap para transformar las coordenadas del mundo físico (metros) a índices de la matriz de imagen (píxeles), permitiendo visualizar el mapa en tiempo real en la interfaz.

## Video implementación

https://github.com/user-attachments/assets/d9c97861-899d-428d-9c4b-a6fe47db850b



## Problemas

## Conclusiones


***
* Autora: María Yagüe Llamas
* Asignatura: Robótica Móvil

