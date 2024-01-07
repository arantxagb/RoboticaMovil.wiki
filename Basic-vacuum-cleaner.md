# Robotic Vacuum Cleaner: Intelligent Navigation

## Initial Challenge: Lack of Location Awareness

In our quest to create a basic yet efficient vacuum cleaner, we faced a fundamental challenge—no ability to determine its location. The traditional route planning approach proved impractical, leading us to explore innovative solutions.

## Bumper-Based Navigation

The first attempt involved utilizing information from bumpers, causing the vacuum cleaner to retreat upon collision with a wall. Although effective, this method lacked robustness.

## State Machine Integration

To enhance navigation, we implemented a basic state machine with "forward" and "turn" states. Upon encountering a wall, the vacuum cleaner transitions to the "turn" state before resuming forward movement.

## Adding Intelligence and Randomness

To introduce variability, an "emergency" state and random turns during the "turn" state were incorporated. If no viable route was identified, the vacuum cleaner entered the "emergency" state, turning slowly until a potential route was found.

## Laser Upgrade for Precise Navigation

Acknowledging the limitations of bumpers, we upgraded the system by adding a 180-degree laser. This ensured the vacuum cleaner never physically touched the wall, enhancing overall navigation.

## Protective "Backward" State

A crucial challenge surfaced: potential damage near walls during rotation. To address this, we introduced a protective "backward" state. The vacuum enters this state upon sensing an obstacle, preventing any potential damage.

## The Intelligent State Machine

The state machine now includes "forward," "turn," "emergency," and "backward" states, providing a comprehensive solution to navigate effectively and avoid collisions.

## Evolution in Action

Over time, the vacuum cleaner evolved, combining information from bumpers and lasers. The intelligent state machine, with its dynamic states, showcased a robust and efficient navigation system.

**View the State Machine:**
![State Machine](https://github.com/arantxagb/RoboticaMovil/assets/92941311/4394d9ed-e3dd-4bbe-8240-8d4240e87ae9)

**Snapshot of Evolution:**
![Evolution](https://github.com/arantxagb/RoboticaMovil/assets/92941311/5bf9aed4-a24d-4894-8fd0-e81b5da880b5)

**Watch the Evolution in Action:**
[Screencast](https://github.com/arantxagb/RoboticaMovil/assets/92941311/c9a307c1-8f6f-44d8-ae70-d32121ed67a5)
