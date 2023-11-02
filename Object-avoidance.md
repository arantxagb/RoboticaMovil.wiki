El objetivo principal de esta práctica es implementar un algoritmo de navegación usando VFF para terminar una vuelta a un circuito evitando todos los obstáculos y pasando por una serie de puntos claves.

VFF (Visual Force Field) es una técnica de navegación local que genera dos vectores a partir del robot (uno de repulsión y otro de atracción). Estos dos vectores se suman para obtener el vector de movimiento resultante para el robot. Si el robot está muy cerca de un obstáculo, el vector de repulsión será tan grande que hará que el robot quiera alejarse de él. Mientras tanto, el vector de atracción indicará al robot hacia dónde dirigirse para acercarse al siguiente objetivo.

Lo primero que hice fue investigar como sacar el vector de repulsión a través del láser. Para ello, usé dos funciones que ya se nos habían proporcionado: parse_laser_data y laser_vector. Con ellas, sacaba un vector que representaba la suma de las fuerzas de repulsión de todos los obstaculos.

Teniendo la fuerza de repulsion tenía que ponerme ahora con la fuerza atractiva. Para ello, primero se coge el siguiente punto que hay que buscar en el mapa (next target) y, con la función absolute2relative se saca realmente hacia donde se debe dirijir el coche.

Además, quería poner límite a cuán grandes podían ser las fuerzas, así que creé una función llamada escalate_vector que se dedica a obligarlas a ser menores de un límite que les pones. Así, mi coche no saldría a una velocidad de 100m/s cuando el siguiente objetivo se encontrara a mucha distancia

Finalmente, se suman ambas fuerzas para obtener la fuerza resultante, aunque dandoles distintos pesos para, por ejemplo, darle mucha mas importancia a la repulsiva para la velocidad W.
