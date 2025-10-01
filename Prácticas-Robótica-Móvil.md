# Práctica 1: Basic Vacuum Cleaner
El objetivo de esta práctica es implementar la lógica de un algoritmo de navegación para una aspiradora autónoma. Se busca conseguir cubrir el mayor área posible usando el algoritmo programado.

## APIs
- Frequency API: Utilizada para regular la frecuencia de ejecución del programa con un número de Hz específicos.
- HAL API: Contiene las funcionws que envían y reciben información del Hardware (Gazebo).

## Detalles de la práctica
He implementado una lógica de 4 estados: spiral, backward, turn and forward. La lógica es que empiece haciendo espirales hasta que el bumper le mande la señal de que se ha chocado, en ese momento cambia al estado de backward y retrocede un tiempo establecido, gira, avanza un poco de frente y vuelve otra vez a hacer espirales como al principio.

## Algoritmo de cobertura 
En este ejercicio he optado por emplear un movimiento en espiral. Para conseguirlo he usado la fórmula v = r * w, siendo v la velocidad lineal, r el radio y w la velocidad angular. Para poder conseguir que el radio cada vez sea mayor y así que la espiral sea creciente he ido aumentado su velcidad lienal manteniendo constante la angular.

## Estados
* SPIRAL: El programa comienza en este estado girando a una velocidad lineal fija que se irá incrementando en cada iteración para que así el radio vaya aumentando simultáneamente mientras que la velocidad angular (w) se mantiene fija. Cuando el bumper detecta un choque el sistema pasa al siguiente estado, backward.

* BACKWARD: Ahora el robot retrocederá durante un tiempo establecido para alejarse del objeto con el que chocó y pasará al estado turn con el fin de cambiar de trayectoria y evitar ese obstáculo.

* TURN: El robot gira para que al volver a hacer la espiral no impacte de nuevo.

* FORWARD:

[![Implementación aspiradora](preview.gif)](https://github.com/mariayague/Practicas-RM/raw/main/implementacion_aspiradora.mp4)

