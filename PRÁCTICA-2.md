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

https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.researchgate.net%2Ffigure%2FHSV-color-space-and-RGB-color-transformation_fig4_312678134&psig=AOvVaw19jAh22R4ECEUtkG5Xvb8T&ust=1760780719480000&source=images&cd=vfe&opi=89978449&ved=0CBUQjRxqFwoTCPjE6875qpADFQAAAAAdAAAAABAy

## PID
## Video implementación
## Conclusión


***
* Autora: María Yagüe Llamas
* Asignatura: Robótica Móvil
