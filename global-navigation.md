## Introduction

In this practice, we will be programming an autonomous car to reach a pre-selected destination. To achieve this, we will be using gradient descent planning.

Gradient descent planning is a method used in global navigation, where the goal is to generate an efficient route from the starting point to the destination in the presence of obstacles. In this approach, a field is created at the destination's position and propagated like a wave through space, avoiding obstacles. The presence of obstacles increases the value of the field in their proximity. The propagation of this field stops upon reaching the starting point. Subsequently, navigation is performed by following the gradient of this field, meaning the robot approaches the destination while staying away from obstacles, using the field information to determine the optimal direction and avoid collisions. This approach aims to optimize the global trajectory by utilizing the gradient information of the field generated based on the destination and environmental obstacles.

## Programming

The goal was to create a map that transitions progressively from white to black from the original car's coordinates to the target. Additionally, the walls should have a slight incline to prevent the car from moving towards them. We have achieved this:

![image](https://github.com/arantxagb/RoboticaMovil/assets/92941311/eb6fa3ae-ba76-4696-987c-94f0c1effaf6)

To achieve the desired map, we initiate the process by focusing on our target location. Starting from the destination, we incrementally expand our map by iteratively adding values to the grid. The iterative process involves assigning values to each point on the grid based on its distance from the target. As we move away from the destination, the values gradually increase. Additionally, we introduce a slight incline for the walls to discourage the car from moving toward them.

As we expand the map, each iteration contributes to creating a gradient field that encapsulates the spatial information needed for navigation. The field is designed to guide the autonomous car efficiently from its starting point to the predetermined destination, considering the presence of obstacles and the inclination around walls.

Once the map is constructed, the next step involves determining the route for the autonomous car. The car evaluates its surroundings, assessing the values assigned to each point on the grid. It intelligently navigates towards the point with the lowest grid value, ensuring that it follows the descending path of the gradient field. This navigation strategy enables the car to approach the destination while avoiding obstacles and sticking to the optimal route.

The endpoint of this navigation process occurs when the grid value at the car's position reaches zero. At this point, the car has successfully reached its objective, signifying the completion of the planned trajectory.

