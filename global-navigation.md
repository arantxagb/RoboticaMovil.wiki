## Introducción

En esta practica estaremos programando un coche autónomo para llegar a un destino elegido previamente. Para ello, usaremos la planificacion por descenso de gradiente.

La planificación por descenso del gradiente es un método utilizado en la navegación global, donde se busca generar una ruta eficiente desde el punto de partida hasta el destino en presencia de obstáculos. En este enfoque, se crea un campo en la posición del destino y se propaga como una onda a lo largo del espacio, evitando atravesar obstáculos. La presencia de obstáculos aumenta el valor del campo en su cercanía. La propagación de este campo se detiene al llegar al punto de partida. Posteriormente, la navegación se realiza siguiendo el gradiente de este campo, lo que significa que el robot se acerca al destino mientras se mantiene alejado de los obstáculos, utilizando la información del campo para determinar la dirección óptima y evitar colisiones. Este enfoque busca optimizar la trayectoria global al utilizar la información del gradiente del campo generado en función del destino y los obstáculos del entorno.

## Programación

![image](https://github.com/arantxagb/RoboticaMovil/assets/92941311/eb6fa3ae-ba76-4696-987c-94f0c1effaf6)
