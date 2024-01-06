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

## Implementation

[videoArantxa.webm](https://github.com/arantxagb/RoboticaMovil/assets/92941311/f71f9e34-c92c-4e90-97d9-150bfd773028)

