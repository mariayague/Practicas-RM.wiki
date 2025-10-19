# Práctica 2: Visual Follow Line
El objetivo de esta práctica es diseñar un PID de manera que un coche de Formula1 sea capaz de completar un circuito en el menor tiempo posible siguiendo la linea roja con las menores oscilaciones.

## Librerías
* Frequency: Utilizada para regular la frecuencia de ejecución del programa con un número de Hz específicos.
* WebGUI y HAL: Contiene las funciones que envían y reciben información del Hardware (Gazebo).
* Numpy: Permite manejar matrices y realizar operaciones numéricas de forma eficiente. Las imágenes se procesan como matrices de píxeles, por lo que NumPy resulta esencial.
* cv: procesamiento de imágenes y visión. Se encarga de convertir espacios de color, aplicar filtros, crear máscaras y dibujar elementos en las imágenes.

## Detalles de la práctica
He implementado dos controladores PD, uno para las curvas y otro par las rectas ya que el coche debe comportarse de manera diferente. De esta manera se consigue que en las rectas se estabilice más, pudiendo alcanzar velocidades más altas y en las curvas va más lento para poder controlar mejor las oscilaciones.

## Algoritmo
### Filtrado del color rojo
Detecta los píxeles rojos de la linea que debe seguir. Para esto, se convierte la imagen que captura a HSV para que sea más fácil trabajar con ella y separar los colores. 
* Hue (Tono): indica el tipo de color (rojo, verde, azul, etc.) y se mide en grados sobre una rueda de color. Va de 0 a 180.
* Saturation (Saturación): mide la intensidad o pureza del color. Un valor bajo indica colores apagados o grises, y un valor alto significa colores más vivos. Su rango es 0 a 255.
* Value (Valor o brillo): representa la luminosidad del color, es decir, qué tan claro u oscuro es. También va de 0 a 255.

A diferencia del modelo RGB, donde los tres canales (rojo, verde y azul) dependen mucho de la luz, en HSV el tono del color (H) se mantiene más estable aunque cambie la iluminación. Por eso, HSV es mejor para detectar colores en aplicaciones de visión artificial, como el seguimiento de líneas o el reconocimiento de objetos.

He aplicado dos rangos de color para poder abarcar todo el espectro del color rojo ya que este se encuentra en ambos extremos del rango de la matriz H en HSV.

<img width="550" height="304" alt="HSV-color-space-and-RGB-color-transformation" src="https://github.com/user-attachments/assets/2e55a914-8ac9-4fa3-8434-838fb1b19fb9" />

Después de transformarlas a HSV, saco dos máscaras que se combinan mediante una operación OR y les aplico operaciones de dilatación y erosión con el fin de eliminar ruido y que la detección sea mejor y más precisa.

### Cálculo del centroide
Una vez que se tiene la máscara binaria de la línea, se calculan los momentos geométricos, que describen cómo están distribuidos los píxeles blancos (los pertenecientes a la línea). Si hay sufientes píxeles blancos, es decir, el área de la zona blanca es diferente de 0 calculo el centroide de la linea que irá marcado con un círculo verde, este representa el centro de la línea detectada en la imagen.

### Cálculo del error
El error es la diferencia horizontal que hay entre el centro de la imagen y el centroide calculado. 
Si el centroide está a la izquierda (error positivo) → el robot gira hacia la izquierda.
Si el centroide está a la derecha (error negativo) → el robot gira hacia la derecha.

### Controlador PID

El controlador busca mantener una variable dentro de un valor deseado, ajustando continuamente la salida del sistema en función del error entre lo que se quiere y lo que realmente ocurre. Es decir, busca corregir la diferencia (error) entre una entrada y una salida.

En esta práctica, el robot intenta mantener el centroide de la línea roja alineado con el centro de la imagen. Para que el robot corrija su trayectoria de manera suave, se ha aplicado un controlador PD que ajusta la velocidad angular w en función del error actual y su cambio en el tiempo (derivada del error): `w=Kp⋅error+Kd⋅(error−last_error)`​

* Control Proporcional (P): Reacciona directamente al tamaño del error. Cuanto mayor sea el error, mayor será la corrección aplicada. Si Kp es muy alta, el sistema reacciona rápido pero puede oscilar y si es muy baja, la respuesta será lenta y el sistema tardará en corregirse.
En esta práctica, Kp ajusta cómo de fuerte debe girar según qué tan lejos esté del centro de la línea roja.


* Control Integral (I): Corrige errores acumulados a lo largo del tiempo. Si el sistema mantiene un pequeño error constante este término lo compensa poco a poco hasta conseguir eliminarlo. En este ejercicio, no se ha usado el término integral, ya que puede causar inestabilidad cuando la imagen cambia rápidamente.


* Control Derivativo (D): Predice cómo evolucionará el error y suaviza la respuesta del sistema. Si el error cambia muy rápido, el término derivativo actúa para frenar la corrección y evitar sobreoscilaciones. En este caso, Kd sirve para que los giros sean más suaves y evitar así movimientos bruscos cuando el centroide cambia de posición rápidamente.


![](https://jderobot.github.io/RoboticsAcademy/assets/images/exercises/follow_line/PID.png)

Para esta práctica se ha utilizado un control PD, es decir, solo las partes Proporcional y Derivativa, ya que es suficiente para tareas de seguimiento de líneas, donde el error debe corregirse rápido y suavemente sin necesidad de acumular valores pasados.

Además, la velocidad lineal v se ajusta dinámicamente según el tamaño del error, si el error es pequeño, la velocidad es más alta. En cambio si es muy grande la velocidad será más baja para poder corregir mejor la trayectoria y evitar que el coche se salga de la linea.

## Controladores
En esta práctica se han implementado dos controladores PD con diferentes constantes de control. El sistema de control se basa en el cálculo del error entre el centro de la imagen y el centroide de la línea roja detectada, este error indica cuánto debe girar el robot para mantenerse sobre la trayectoria, es decir, cuánto se ha desviado del centro de la linea roja. Dependiendo del tamaño del error, el comportamiento del robot varía, y es ahí donde se aplica un controlador u otro.

* Controlador lineal: Cuando el error es pequeño, significa que el robot está bien alineado con la línea y se seguramente esté en una zona recta o en una curva ligera. En este caso, se aplica un controlador PD lineal, con constantes más suaves (Kp_lineal y Kd_lineal), que permiten mantener un movimiento estable y rápido, evitando correcciones bruscas. De manera que le da al coche más velocidad y fluidez en los tramos rectos, optimizando el tiempo de recorrido.

* Controlador angular: Cuando el error es grande, es porque el coche se encuentra desalineado respecto al centro de la línea posiblemente porque esté en una curva pronunciada. En esta situación, se utiliza un controlador PD angular, con valores más altos de Kp_angular y Kd_angular, que permiten realizar giros más bruscos y precisos para corregir la desviación lo más rápido posible.

CONTROLADOR PD: `w=Kp​⋅error+Kd​⋅(error−last_error)`

## Video implementación
[Screencast from 2025-10-19 14-23-22.webm](https://github.com/user-attachments/assets/80bb9463-49f8-419c-a824-29d6811733d6)

Como se observa en la parte de abajo del vídeo, el Real Time Factor (RTF) se mantiene en valores comprendidos aproximadamente en 0.5, por lo que el tiempo de simulación es más lento que el tiempo real. Esto significa que el simulador no se ejecuta a velocidad real (ya que RTF < 1), por lo que el cronómetro mostrado en la parte superior derecha no refleja el tiempo que el vehículo tardaría realmente en completar el recorrido.

El RTF indica la relación entre el tiempo real y el tiempo de simulación. Un valor de 1 implicaría que el simulador se ejecuta en tiempo real, mientras que un valor inferior a 1 muestra que el proceso se está ejecutando más lentamente.

En este caso, si el vehículo completa el recorrido en torno a 140 segundos según el simulador, para estimar el tiempo real equivalente se debe multiplicar ese valor por el RTF. Así, el tiempo real sería aproximadamente: 140×0.5= 70 segundos
Lo que representa una ejecución más rápida en condiciones reales que la mostrada en la simulación. Además he podido observar que el tiempo de simulación se ve afectado si está en uso la grabadora de pantalla, haciendo que sea mayor.

Otro punto a tener en cuenta es que si el RTF cambia y se sitúa en valores cercanos a 1 la simulación podría variar afectando a las oscilaciones la manera de control del sistema.

## Conclusión
Esta práctica demuestra cómo la integración entre visión, control automático y simulación robótica permite desarrollar sistemas autónomos eficientes y precisos. Usando el procesamiento de imágenes, el robot es capaz de identificar la línea roja, calcular su posición y ajustar su trayectoria en tiempo real mediante un controlador PD, lo que le da al sistema un comportamiento dinámico y estable.

Consiguiendo que sea capaz de seguir una ruta de forma autónoma, adaptándose a curvas, variaciones de iluminación y pequeñas imperfecciones del entorno. Este tipo de sistemas son el primer paso hacia el diseño de vehículos inteligentes y sistemas de navegación autónoma, donde la percepción visual y el control se deben combinar para poder obtener el resultado esperado de manera segura y eficiente.

***
* Autora: María Yagüe Llamas
* Asignatura: Robótica Móvil
