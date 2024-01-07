## Monte Carlo Localization (MCL) in Robotics

Monte Carlo Localization, often referred to as Particle Filter, is a probabilistic localization method used in robotics. This approach leverages Monte Carlo methods to estimate the position of a mobile object in uncertain environments.

### Key Steps

1. **Particle Generation:**
   - Create a set of particles representing potential locations of the object.
   - Initially distribute particles randomly across the search area.

2. **Position Prediction:**
   - Move or update each particle based on the object's motion model.
   - Simulate how the object's position is expected to change in the next time step.

3. **Correction (Update) with Sensor Measurements:**
   - Obtain environment measurements using sensors (e.g., cameras, lasers).
   - Evaluate each particle based on how well its simulated position aligns with observed measurements.
   - Weigh particles according to their alignment with observations.

4. **Re-sampling:**
   - Select new particles from the original set based on particle weights.
   - More probable particles have a higher chance of being selected, ensuring a better representation of likely positions.

5. **Iteration:**
   - Repeat the process at each time step to continually refine the object's estimated position with accumulating data.

Monte Carlo Localization is particularly valuable in scenarios with high uncertainty and dynamic environments. It finds applications in robotics, specifically in real-time position estimation for mobile robots navigating unknown or changing surroundings.

## Demostration

https://github.com/arantxagb/RoboticaMovil/assets/92941311/4336296e-04a8-4ab2-8390-622ece4751c8

![Screenshot from 2024-01-04 13-12-25](https://github.com/arantxagb/RoboticaMovil/assets/92941311/2d0f42cb-a856-4bc3-8466-e114f00c5135)
![Screenshot from 2024-01-04 13-12-43](https://github.com/arantxagb/RoboticaMovil/assets/92941311/efe5990a-99fe-4e34-8d70-93fcd9420bd3)

![Screenshot from 2024-01-04 13-13-08](https://github.com/arantxagb/RoboticaMovil/assets/92941311/d0c1eb80-dfa6-4ffd-9ff4-3219cafcd71e)

![Screenshot from 2024-01-04 13-13-17](https://github.com/arantxagb/RoboticaMovil/assets/92941311/52a321e4-c599-439f-8a2a-2bf3298f5729)
