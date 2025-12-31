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

- **FORWARD**: el robot avanza recto mientras no haya un obstáculo cercano.
- **BACKWARD**: si detecta un obstáculo frontal a menos de 0.8 m, retrocede durante un tiempo fijo.
- **TURNING**: tras retroceder, gira sobre sí mismo para cambiar de dirección.

Este comportamiento permite recorrer el entorno y aumentar la probabilidad de detectar marcadores visuales sin necesidad de planificación global.


### PnP (Perspective-n-Point)

Cuando se detecta al menos un AprilTag visible, se estima la pose del robot usando el problema **PnP**:

1. **Modelo geométrico del tag**  
   Se definen las coordenadas 3D de las cuatro esquinas del AprilTag en su propio sistema de referencia, usando el tamaño real del marcador.

2. **Puntos 2D en la imagen**  
   Se utilizan las esquinas detectadas del tag en la imagen.

3. **Matriz de la cámara**  
   Se construye una matriz intrínseca aproximada a partir del tamaño de la imagen (focal proporcional al ancho).

4. **solvePnP**  
   OpenCV calcula:
   - `tvec`: posición del tag respecto a la cámara.
   - `rvec`: orientación del tag respecto a la cámara.

5. **Transformación al sistema global**  
   Conociendo la pose del tag en el mapa:
   - Se calcula la posición del robot en el sistema global aplicando una rotación según el `yaw` del tag.
   - La orientación del robot se obtiene combinando el `yaw` del tag con la rotación estimada por PnP.

El tag seleccionado es el más cercano (el de mayor tamaño aparente), ya que proporciona una estimación más fiable.


### Odometría como fallback

Si en un ciclo no se detecta ningún AprilTag:
- La estimación de la pose se actualiza usando únicamente la diferencia de odometría respecto al instante anterior.
- Esto permite mantener una estimación continua, aunque con acumulación de error, hasta volver a detectar un marcador.

Cuando reaparece un tag, la estimación visual corrige el error acumulado de la odometría.


## Vídeo implementación

https://github.com/user-attachments/assets/6653b892-7acc-41ef-b1b4-4f3c7980f0e3




## Conclusión

Esta práctica demuestra cómo la localización basada en marcadores visuales permite corregir los errores acumulados de la odometría y obtener una estimación más precisa de la pose del robot. La combinación de navegación reactiva, detección de AprilTags y resolución del problema PnP proporciona un sistema de localización robusto en entornos conocidos y etiquetados.


***
* Autora: María Yagüe Llamas  
* Asignatura: Robótica Móvil
