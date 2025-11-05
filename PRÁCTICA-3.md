# Práctica 3: Obstacle avoidance
El objetivo de esta práctica es aplicar el algoritmo de navegación VFF (Virtual Force Field), su objetivo es permitir que un robot se desplace hacia una meta evitando los obstáculos del entorno de forma autónoma y continua.

Se basa en los siguientes principios:

- Cada obstáculo genera una fuerza de repulsión, que empuja al robot alejándolo del objeto.
- El objetivo ejerce una fuerza de atracción, que tira del robot hacia la meta.

El robot combina estas fuerzas atractivas y repulsivas calculando su vector resultante, que define la dirección y velocidad de movimiento en cada instante. Así, se consigue que el robot avance de manera fluida hacia el objetivo, ajustando su trayectoria para esquivar obstáculos sin necesidad de un mapa previo del entorno.

En esta práctica, el objetivo es implementar la lógica del algoritmo VFF, integrando los sensores láser del robot para detectar obstáculos, calcular las fuerzas correspondientes y determinar el movimiento resultante que guíe al robot hasta su destino de forma segura y eficiente.

## Algoritmo
### Vector atractivo
Para obtener el vector atractivo hacia el objetivo, saco las coordenadas del robot y del objetivo respecto al sistema absoluto. Después haciendo uso de la función `absolute2relative` paso estas coordenadas al sistema relativo del robot, de manera que este estará "mirando" hacia el obstáculo. 

### Vector repulsivo
En el caso del vector repulsivo, leo los datos del laser, este devuelve un array con 180 mediciones que son las distancias que detecta. Para tener solo en cuenta lo que tiene el robot delante y evitar que detecte las paredes como los obstáculos limito ese campo de visión a 120º, por lo que el array de medidas detectadas irá desde los 30º a los 150º. Dentro de ese rango de 120 mediciones extraigo la más pequeña, es decir, la que me devuelve la distancia al obstáculo más cercano. Una vez tengo esa medida, extraigo su índice del array lo que me indicará su ángulo en grados sexagesimales que posteriormente convertiré a polares.
Como el vector que quiero es el repulsivo al objeto tengo que sumarle 180º al obtenido anteriormente, como el robot inicia en -90º solo hay que sumarle 90º (o pi/2 radianes) y calculo el modulo del vector que es inversamente proporcional a la distancia obtenida ya que si estoy muy cerca del objeto quiero que el vector repulsivo sea más grande para que el robot se aleje y no chocar. 
Por último saco x, y multiplicando el módulo por el coseno y seno del ángulo respectivamente.

### Vector resultante
Para el vector resultante se sigue la siguiente fórmula `V_resultante = alpha*V_atractiva + beta*V_repulsiva`. Alpha y beta han sido regulados de manera experimental.

### Establecer velocidades


## Vídeo implementación
## Conclusión


***
* Autora: María Yagüe Llamas
* Asignatura: Robótica Móvil
