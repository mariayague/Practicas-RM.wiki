# Práctica 6: Marker Based Visual Loc

El objetivo de esta práctica es estimar la posición y orientación de un robot en un espacio 2D mediante la detección y el análisis de marcadores visuales (AprilTags). Para ello, el robot identifica etiquetas colocadas en el entorno y aplica métodos geométricos para calcular su pose a partir de la información visual, utilizando la odometría como respaldo cuando no hay marcadores visibles.

En la visualización:
- El **robot verde** representa la posición real.
- El **robot azul** representa la posición estimada únicamente con odometría (con ruido).
- El **robot rojo** representa la posición estimada mediante visión (y odometría como fallback).


## Algoritmo

El sistema se ejecuta en un bucle continuo que combina **navegación autónoma**, **detección visual de AprilTags**, **estimación de pose mediante PnP** y **actualización por odometría**.

### Marcadores visuales (AprilTags)

Los AprilTags son marcadores fiduciales similares a códigos QR, diseñados para una detección robusta y una estimación precisa de la pose. Cada etiqueta codifica un identificador único y tiene un tamaño físico conocido.


<img width="224" height="224" alt="image" src="https://github.com/user-attachments/assets/b531992f-2749-4e05-a49e-59cfa83658f7" />

En este código:
- Se utiliza la familia `tag36h11`.
- Las posiciones y orientaciones de los tags en el mapa se cargan desde un archivo YAML (`apriltags_poses.yaml`).
- Cada tag tiene asociada su posición `(x, y, z)` y su orientación `yaw` en el sistema de referencia global.

A partir de la imagen de la cámara, el detector devuelve:
- Las esquinas del marcador en píxeles.
- El centro del marcador.
- El identificador del tag.

Estas detecciones se dibujan sobre la imagen para facilitar la depuración visual.


### Navegación

El robot se mueve de forma autónoma mediante un comportamiento de *wander* reactivo basado en el láser:

El robot utiliza un lidar para navegar de forma autónoma y segura, para ello, se ha implementado una máquina de estados: 

* `FORWARD`: El robot avanza en línea recta. Si detecta un AprilTag, realiza un seguimiento visual ajustando su velocidad angular para centrar el tag. Si detecta un obstáculo a menos de 1 metro, cambia al estado `TURN`.

* `TURN`: El robot se detiene y gira un ángulo aleatorio (entre 60º y 120º) antes de volver a avanzar.


### PnP (Perspective-n-Point)
Cuando se detecta al menos un AprilTag visible, se calcula la posición del robot resolviendo el PnP:

1. Se definen las coordenadas 3D de las cuatro esquinas del AprilTag en su sistema de referencia (`OBJECT_POINTS`).

2. Para cada detección, se utilizan las esquinas del tag detectadas en la imagen (`d.corners`).

3. Se construye una matriz intrínseca aproximada a partir del tamaño de la imagen:
   - La distancia focal es igual al ancho de la imagen.
   - El centro óptico está en el centro de la imagen.
   - Se asume que no hay distorsión.

4. Con los puntos 3D del tag y sus proyecciones 2D en la imagen, OpenCV calcula:
   - `rotation_vector`: vector de rotación que expresa la orientación del tag respecto a la cámara.
   - `traslation_vector`: vector de traslación que expresa la posición del tag respecto a la cámara.
   La norma de tvec se usa como estimación de distancia al tag.

5. Si se detectan varios tags, se selecciona el más cercano a la cámara (el de menor norma de `traslation_vector`).

6. A partir de `rotation_vector`, se obtiene la matriz de rotación:
   - `rotation_tag2camera`: rotación del sistema del tag al de la cámara.
   - Se invierte la transformación usando la traspuesta para obtener `rotation_camera2tag`.
   - Se calcula `traslation_camera2tag`, que expresa la posición de la cámara respecto al tag.

7. Se calcula el ángulo relativo a partir de la matriz de rotación de cámara a tag. La orientación global del robot (est_yaw) se obtiene sumando ese ángulo relativo al yaw conocido del tag en el mapa.

8. Se toman las componentes x y z de la traslación de cámara a tag. Estas se proyectan al sistema global usando el yaw del tag conocido en el mapa.

9. Si se detecta un tag válido, la odometría previa se reinicia para evitar acumulación de error. Si no hay ningún tag visible, la pose del robot se actualiza únicamente integrando los incrementos de la odometría.


## Vídeo implementación

https://github.com/user-attachments/assets/6653b892-7acc-41ef-b1b4-4f3c7980f0e3


## Problemas
Surgió un problema cuando los AprilTags se encontraban lejos o no se visualizaban bien, haciendo que la estimación de la pose mediante PnP fuese poco precisa generando errores en la posición y orientación del robot. Para solucionar este problema, se añadió la parte en la que se selecciona solo el tag más cercano, ya que ofrece una estimación más fiable y exacta, en caso de no detectar tag ya es cuando se utiliza la odometría. Así se consiguió tener una localización más estable y coherente.
Además, el Real Time Factor (RTF) en ocasiones era demasiado bajo lo que puede afectar a la ejecución del programa.


## Conclusión

Esta práctica demuestra cómo la localización basada en marcadores visuales permite corregir los errores acumulados de la odometría y obtener una estimación más precisa de la pose del robot. La combinación de navegación reactiva, detección de AprilTags y resolución del problema PnP permite tener un sistema de localización robusto.


***
* Autora: María Yagüe Llamas  
* Asignatura: Robótica Móvil
