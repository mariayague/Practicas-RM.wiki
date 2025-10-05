# Práctica 1: Basic Vacuum Cleaner
El objetivo de esta práctica es implementar la lógica de un algoritmo de navegación para una aspiradora autónoma. Se busca conseguir cubrir el mayor área posible usando el algoritmo programado.


## Librerías
- Frequency: Utilizada para regular la frecuencia de ejecución del programa con un número de Hz específicos.
- WebGUI y HAL: Contiene las funciones que envían y reciben información del Hardware (Gazebo).
- Time: para medir intervalos temporales.


## Detalles de la práctica
He implementado una lógica de 4 estados: spiral, backward, turn and forward. La lógica es que empiece haciendo espirales hasta que el bumper le mande la señal de que se ha chocado, en ese momento cambia al estado de backward y retrocede un tiempo establecido, gira, avanza un poco de frente y vuelve otra vez a hacer espirales como al principio.


## Algoritmo de cobertura 

En este ejercicio he optado por emplear un movimiento en espiral. Para conseguirlo he usado la fórmula `v = r * w`, siendo v la velocidad lineal, r el radio y w la velocidad angular. Para poder conseguir que el radio cada vez sea mayor y así que la espiral sea creciente he ido aumentado su velcidad lineal progresivamente a la vez que disminuía la angular.

## Estados
* `SPIRAL`: El programa comienza en este estado girando a una velocidad lineal fija que se irá incrementando en cada iteración para que así el radio vaya aumentando simultáneamente mientras que la velocidad angular (w) disminuye lentamente. Cuando el bumper detecta un choque el sistema pasa al siguiente estado, `BACKWARD`.

* `BACKWARD`: Ahora el robot retrocederá durante 2.5 segundos para alejarse del objeto con el que chocó y pasará al estado turn con el fin de cambiar de trayectoria y evitar ese obstáculo.

* `TURN`: El robot gira sobre sí mismo durante un tiempo aleatorio dentro del rango establecido para que al volver a hacer la espiral no impacte de nuevo.

* `FORWARD`: Avanza recto otros 1.5 segundos, reestablece las velocidades como al inicio de la ejecución y pasa al estado `SPIRAL` para seguir limpiando esa zona.


## Vídeo implementación

https://github.com/user-attachments/assets/86be29f4-a783-4cf5-b2f9-a65092c4a4d7


## Imágenes implementaión

<img width="1734" height="996" alt="Screenshot from 2025-10-01 15-46-06" src="https://github.com/user-attachments/assets/2acfa785-2f69-4876-b3bf-a3f4b42eaecd" />


## Conclusión
Este ejercicio demuestra que con una lógica sencilla basada en una máquina de estados se puede conseguir un comportamiento de navegación robusto y aplicable en escenarios reales como el de una aspiradora autónoma. La estrategia de usar un algoritmo basado en espirales permite explorar de forma eficiente, mientras que los estados de retroceso, giro y avance garantizan la recuperación tras un choque.

Este ejercicio se podría haber enfocado de otra manera implementando las funciones del láser, de manera que antes de llegar a chocarse cambiase su dirección de avence.

Lo más interesante es que no hace falta recurrir a algoritmos complejos para obtener un sistema funcional, simplemente hay que coordinar bien elementos más simples. Aun así, este programa es la base para poder diseñar aspiradoras de gama más alta que integren más sensores o combinen otras estrategias de cobertura.


***
* Autora: María Yagüe Llamas
* Asignatura: Robótica Móvil