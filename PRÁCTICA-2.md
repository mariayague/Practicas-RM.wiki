# Práctica 2: Visual Follow Line
El objetivo de esta práctica es diseñar un PID de manera que un coche de Formula1 sea capaz de completar un circuito en el menor tiempo posible siguiendo la linea roja con las menores oscilaciones posibles.

## Librerías
* Frequency: Utilizada para regular la frecuencia de ejecución del programa con un número de Hz específicos.
* WebGUI y HAL: Contiene las funciones que envían y reciben información del Hardware (Gazebo).
* Numpy: Permite manejar matrices y realizar operaciones numéricas de forma eficiente. Las imágenes se procesan como matrices de píxeles, por lo que NumPy resulta esencial.
* cv: procesamiento de imágenes y visión. Se encarga de convertir espacios de color, aplicar filtros, crear máscaras y dibujar elementos en las imágenes.

## Detalles de la práctica
He implementado dos controladores PD, uno para las curvas y otro par las rectas ya que el coche debe comportarse de manera diferente. De esta manera se consigue que en las rectas se estabilice más, pudiendo alcanzar velocidades más altas y en las curvas va más lento para poder controlar mejor las oscilaciones.

## Algoritmo
### Filtrado del color rojo
Detecta los píxeles rojos de la linea que debe seguir. Para esto, se convierte la imagen que captura a HSV para que sea más fácil trabajar con ella y separar los colores. He aplicado dos rangos de color para poder abarcar todo el espectro del color rojo ya que el rojo se encuentra en ambos extremos del rango de la matriz H en HSV.

<img width="550" height="304" alt="HSV-color-space-and-RGB-color-transformation" src="https://github.com/user-attachments/assets/2e55a914-8ac9-4fa3-8434-838fb1b19fb9" />

Después de transformarlas a HSV, saco dos máscaras que se combinan mediante una operación OR y les aplico operaciones de dilatación y erosión con el fin de eliminar ruido y que la detección sea mejor y más precisa.

### Cálculo del centroide
Una vez que se tiene la máscara binaria de la línea, se calculan los momentos geométricos, que describen cómo están distribuidos los píxeles blancos (los pertenecientes a la línea). Si hay sufientes píxeles blancos, es decir, el área de la zona blanca es diferente de 0 calculo el centroide de la linea que irá marcado con un círculo verde, este representa el centro de la línea detectada en la imagen.

### Cálculo del error
El error es la diferencia horizontal que hay entre el centro de la imagen y el centroide calculado. 
Si el centroide está a la izquierda (error positivo) → el robot gira hacia la izquierda.
Si el centroide está a la derecha (error negativo) → el robot gira hacia la derecha.

### Controlador PD



## Video implementación

## Conclusión
Esta práctica demuestra cómo la integración entre visión por computadora, control automático y simulación robótica permite desarrollar sistemas autónomos eficientes y precisos.
A través del procesamiento de imágenes, el robot es capaz de identificar una línea roja, calcular su posición y ajustar su trayectoria en tiempo real mediante un controlador PD, lo que le otorga un comportamiento dinámico y estable.

El resultado es un robot capaz de seguir una ruta de forma autónoma, adaptándose a curvas, variaciones de iluminación y pequeñas imperfecciones del entorno. Este tipo de implementación representa un paso importante hacia el diseño de vehículos inteligentes y sistemas de navegación autónoma, donde la percepción visual y el control se combinan para lograr un desplazamiento seguro y eficiente.

***
* Autora: María Yagüe Llamas
* Asignatura: Robótica Móvil
