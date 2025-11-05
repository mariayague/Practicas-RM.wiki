# Práctica 3: Obstacle avoidance
El objetivo de esta práctica es aplicar el algoritmo de navegación VFF (Virtual Force Field), su objetivo es permitir que un robot se desplace hacia una meta evitando los obstáculos del entorno de forma autónoma y continua.

Se basa en los siguientes principios:

- Cada obstáculo genera una fuerza de repulsión, que empuja al robot alejándolo del objeto.
- El objetivo ejerce una fuerza de atracción, que tira del robot hacia la meta.

El robot combina estas fuerzas atractivas y repulsivas calculando su vector resultante, que define la dirección y velocidad de movimiento en cada instante. Así, se consigue que el robot avance de manera fluida hacia el objetivo, ajustando su trayectoria para esquivar obstáculos sin necesidad de un mapa previo del entorno.

En esta práctica, el objetivo es implementar la lógica del algoritmo VFF, integrando los sensores láser del robot para detectar obstáculos, calcular las fuerzas correspondientes y determinar el movimiento resultante que guíe al robot hasta su destino de forma segura y eficiente.

<img width="787" height="332" alt="image" src="https://github.com/user-attachments/assets/e44416eb-ba31-4156-a56a-6a7b4567840f" />


## Algoritmo
### Vector atractivo
Para obtener el vector atractivo hacia el objetivo, saco las coordenadas del robot y del objetivo respecto al sistema absoluto. Después haciendo uso de la función `absolute2relative` paso estas coordenadas al sistema relativo del robot, de manera que este estará "mirando" hacia el obstáculo. Además, he limitado la magnitud del vector para evitar que la fuerza sea excesiva.

### Vector repulsivo
En el caso del vector repulsivo, leo los datos del laser, este devuelve un array con 180 mediciones que son las distancias que detecta. Para tener solo en cuenta lo que tiene el robot delante y cerrar un poco su campo de visión limito ese campo de visión a 140º, por lo que el array de medidas detectadas irá desde los 20º a los 160º. Dentro de ese rango de 140 mediciones extraigo la media de las 20 más pequeñas, es decir. Una vez tengo estas medidas, extraigo sus índices del array lo que me indicará su ángulo en grados sexagesimales que posteriormente convertiré a polares.

Como el vector que quiero es el repulsivo al objeto tengo que sumarle 180º al obtenido anteriormente, como el robot inicia en -90º solo hay que sumarle 90º o pi/2 radianes y calculo el modulo del vector que es inversamente proporcional a la distancia obtenida ya que si estoy muy cerca del objeto quiero que el vector repulsivo sea más grande para que el robot se aleje y no chocar. 
Por último saco las coordenadas x, y multiplicando el módulo por el coseno y seno del ángulo respectivamente. Además, estas son multiplicadas por un factor que es mayor cuanto más defrente tengo el obstáculo de manera que el robot tenga un vector repulsivo más grande y lo esquive mejor.

### Vector resultante
Para el vector resultante los vectores atractivo y repulsivo se combinan con pesos (alpha y beta) siguiendo la siguiente fórmula `V_resultante = alpha*V_atractiva + beta*V_repulsiva`. En este caso alpha y beta han sido regulados de manera experimental teniendo en cuenta lo siguiente:

* Un alpha alto hace que el robot priorice alcanzar el objetivo.
* Un beta alto hace que sea más conservador frente a obstáculos.

El resultado es un vector que indica hacia dónde debe moverse el robot en ese instante.

### Establecer velocidades
- **Velocidad lineal:** se regula según la distancia que hay al obstaculo.
* Cuanto más cerca esté de los obstáculos, más pequeño debe ser v
* Cuanto más libre esté el entorno, más rápido puede avanzar el robot.

En el cálculo de la velocidad lienal he usado una función sigmoidal que permite regular la velocidad evitando cambios bruscos y mantiene esta velocidad dentro de unos límites permitiendo un mejor control sobre el sistema. 

Para sacar la medida en la que se considera que hay algún "peligro" he multiplicado el módulo del vector repulsivo (magnitud del vector repulsivo, es decir, una medida de cuánta fuerza está ejerciendo el entorno sobre el robot para que se aparte de los obstáculos) por kw que se usa para escalar el valor.
Cuanto más grande sea el módulo del vector repulsivo, más rodeado o más cerca de obstáculos está el robot entonces esa zona de "peligro" crece.


- **Velocidad angular:** indica cuánto debe girar el robot para orientarse en la dirección del vector resultante.
Primero se obtiene el ángulo del vector con `atan2`, ajustando 90° para corregir el desfase entre ejes. Luego se convierte ese ángulo a radianes y se multiplica por la ganancia `kw` para escalar la velocidad. Por último, se invierte el signo para corregir el sentido del giro.

## Vídeo implementación

https://github.com/user-attachments/assets/994fa2aa-7ee7-41f1-a0ff-c2f8dfd04dbf


## Conclusión
En esta práctica se combina programación, matemáticas y control de robots para lograr un comportamiento reactivo del robot. Durante la realización de esta me he encontrado con algunas dificultades en ciertos objetivos que se encontraban fuera del circuito y atraían mucho al robot de manera que se chocaba con las paredes. He podido ir corrigiendo estos errores a base de ajustar el rango del láser así como las constantes que utilizo durante el programa tanto para fuerzas como para velocidades.


***
* Autora: María Yagüe Llamas
* Asignatura: Robótica Móvil
