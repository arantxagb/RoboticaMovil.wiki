Hey, good to see you here again, let me introduce you to our new challenge: Follow Line!. This time we have a F1 car that needs to race folowing a red line. 

The first problem we have here is how to see where the red line is, which is the base of the movement of our car. For this, I am searching info in opencv blogs.

After one hour programming I can say this solution went horribly wrong. I tried to make an easy state machine with no controller yet but, as we can see in the video, was not a good solution:

[Screencast from 10-04-2023 06:28:34 PM.webm](https://github.com/arantxagb/RoboticaMovil/assets/92941311/d0c9b274-9c34-4874-afd8-dabe7b389975)

By this moment I realized that I needed a controller, so I implemented a P controller to start easy. As I am showing you in the video, for slow races it did a pretty good job. Not what we needed as a solution, but a good start:


[Screencast from 10-04-2023 06:55:16 PM.webm](https://github.com/arantxagb/RoboticaMovil/assets/92941311/6de0a81b-f2e5-4824-afb4-dcc4c6ace34f)
