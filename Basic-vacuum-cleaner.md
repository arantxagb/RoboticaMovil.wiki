Today we will be programming a basic vacuum cleaner, with its principal problem, which is that it doesn´t know where it is. What a human problem! 

At first, I wanted to make de program as easy as possible, so I started by reciving the info of the bumper, and going back everytime it collided with a wall. This, surprisingly, did very well. But it wasn´t a robust solution for the problem, so I searched for other options.

At this point I decided to implement a state machine, but with only two states: forward and turn. In this case, if the vacuum cleaner bumped into a wall, it would made a turn and go back to state forward.

From now on I had to make the program more intelligent and random, so I created the emergency state and made the turn state to be random. If, by doing random turns, the vacuum couldn´t find a possible route, it would go to an emergency state that made the machine turn slowly until a possible route was found.

I realized that the bumper wasn´t the optimal solution having a 180 grades laser, so I implemented it. In that way, the vacuum would never touch the wall.

Then, by giving it some time, we had this:

![image](https://github.com/arantxagb/RoboticaMovil/assets/92941311/5bf9aed4-a24d-4894-8fd0-e81b5da880b5)


[Screencast from 09-28-2023 10:53:48 AM.webm](https://github.com/arantxagb/RoboticaMovil/assets/92941311/9b2bbfa7-3b12-4459-9c32-61647410e5ec)


