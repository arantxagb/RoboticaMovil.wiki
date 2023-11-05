The main goal of this practice is to implement a navigation algorithm using VFF (Visual Force Field) to complete a lap around a circuit while avoiding all obstacles and passing through a series of key points.

VFF is a local navigation technique that generates two vectors from the robot (one for repulsion and another for attraction). These two vectors are added to obtain the resulting movement vector for the robot. If the robot is very close to an obstacle, the repulsion vector will be large, causing the robot to move away from it. Meanwhile, the attraction vector will indicate the direction in which the robot should move to reach the next target.

The first thing I did was to research how to extract the repulsion vector using the laser. For this, I used two functions that had already been provided to us: parse_laser_data and laser_vector. With these, I obtained a vector that represented the sum of the repulsion forces from all obstacles.

Having the repulsion force, I then had to work on the attractive force. For this, I first took the next target point on the map and used the function absolute2relative to determine the direction in which the car should actually move. I also had to put a distance to the target from where I decided the target was reached. The distance to the target chosen was 1.5. If the car is in less than 1.5 meters to the target, it calculates the attractive force of the next target.

Furthermore, I wanted to set limits on how large the forces could be, so I created a function called escalate_vector that was dedicated to ensuring they stayed below a certain limit. This way, my car wouldn't accelerate to a speed of, for example, 100m/s when the next target was far away.

On the next step, the two forces are added to obtain the resulting force, though with different weights, for example, giving much more importance to the repulsive force for the velocity W. In that way, we can ensure that the car will heed the necessary force.

To add some velocity, I implemented an option that if the repulsive force is smaller than a previously calculated number, the resulting force is multiplied by 3.

```
if (abs(fuerza_repulsiva_x) < 0.29) and (abs(fuerza_repulsiva_y) < 0.09):
      fuerza_resultante_x = fuerza_resultante_x * 3
```

[Screencast from 05-11-23 12:19:35.webm](https://github.com/arantxagb/RoboticaMovil/assets/92941311/e3f7b839-f837-47dc-ae61-3f173750efa0)