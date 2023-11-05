The main goal of this practice is to implement a navigation algorithm using VFF (Visual Force Field) to complete a lap around a circuit while avoiding all obstacles and passing through a series of key points.

VFF is a local navigation technique that generates two vectors from the robot (one for repulsion and another for attraction). These two vectors are added to obtain the resulting movement vector for the robot. If the robot is very close to an obstacle, the repulsion vector will be large, causing the robot to move away from it. Meanwhile, the attraction vector will indicate the direction in which the robot should move to reach the next target.

To begin, I researched methods for extracting the repulsion vector using the laser. I utilized two provided functions, 'parse_laser_data' and 'laser_vector', to compute a vector representing the aggregate repulsion forces from all obstacles.

```
medidas= parse_laser_data()
fuerza_repulsiva= laser_vector(medidas)
```

I also enhanced the magnitude of the repulsion as the car approached an obstacle. I achieved this by multiplying the repulsive vector by (1 / distance), ensuring that the repulsion grew stronger as the car got closer to the obstacle.

```
def laser_vector(laser):
    laser_vectorized = []
    for d,a in laser:
        # (4.2.1) laser into GUI reference system
        x =  (1 / d) * math.cos(a) * -1
        y = (1 / d) * math.sin(a) * -1
        v = (x,y)
        laser_vectorized += [v]

    laser_mean = np.mean(laser_vectorized, axis=0)
    return laser_mean
```

After obtaining the repulsion force, I focused on calculating the attractive force. Initially, I identified the subsequent target point on the map and employed the 'absolute2relative' function to ascertain the direction the car should move. I also determined a target distance of 1.5 meters, considering the target reached if the car is within this range.

```
target_abs = [currentTarget.getPose().x, currentTarget.getPose().y]
target_rel = absolute2relative(target_abs[0], target_abs[1], car_x, car_y, car_yaw)
```

To control the magnitude of the forces, I developed an 'escalate_force' function to ensure they remained within a specific limit. This was essential to prevent the car from accelerating excessively, particularly when the next target was at a considerable distance.

```
def escalate_force(force, escalar, limite):
    while(abs(force) > limite):
        force = force * escalar
    return force
```

Subsequently, I combined the two forces, assigning different weights to each. For example, I accorded greater significance to the repulsive force for the velocity W. This approach ensures that the car responds appropriately to the required force.

```
fuerza_resultante_x = 0.95 * fuerza_repulsiva_x + fuerza_atractiva_x
fuerza_resultante_y = 1.5 * fuerza_repulsiva_y + 0.15 * fuerza_atractiva_y
```

Furthermore, to introduce additional velocity, I incorporated a condition that multiplies the resultant force by 3 if the repulsive force is below a pre-defined threshold. This enables the car to accelerate when there is a straightforward path ahead.

```
if (abs(fuerza_repulsiva_x) < 0.29) and (abs(fuerza_repulsiva_y) < 0.09):
      fuerza_resultante_x = fuerza_resultante_x * 3
```

Simultaneously, if the repulsive and attractive forces are equal, I implemented a mechanism to alter the forces, resulting in the car not coming to a halt:

```
if (fuerza_resultante_x < 0.1):
        HAL.setV(2)
        HAL.setW(1)
```

With all of the information above, we can now provide a demonstration of our car’s movement:

[Screencast from 05-11-23 12:19:35.webm](https://github.com/arantxagb/RoboticaMovil/assets/92941311/e3f7b839-f837-47dc-ae61-3f173750efa0)