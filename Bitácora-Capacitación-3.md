# Lo que faltó
Lo que faltó en la bitácora anterior
## Actividad práctica semana anterior
Para la actividad práctica previa se debió implementar un nodo _subscriber_ que escuchase los controles del joystick y los enviara linealmente a algún rango definido. Además, el botón B debía funcionar como "freno de emergencia".
# Pre-capacitación

[Noticia de la semana](https://spectrum.ieee.org/robot-outperforms-a-surgeon-in-a-precision-training-task)

# Capacitación
Se habló nuevamente sobre el sistema _publisher-subscriber_ de ROS, explicando los pasos para implementar la tarea de la actividad práctica.

# Actividad práctica
La actividad práctica consistió en un test de manejo del duckiebot, donde se debió utilizar el trabajo de la capacitación anterior como base para implementar un nodo _subscriber-publisher_ que escuchase los controles del joystick y publicase indicaciones de movimiento (dirección lineal y angular). Además, cuando se apretase el botón B, se debían devolver a 0 todos los controles.

Adicionalmente, implementamos una versión adicional donde los controles funcionaban de manera cuadrática respecto a las entradas desde el joystick.