Hey, good to see you here again, let me introduce you to our new challenge: Follow Line!. This time we have a F1 car that needs to race folowing a red line. 

The first problem we have here is how to see where the red line is, which is the base of the movement of our car. For this, I am searching info in opencv blogs.

After figuring out how to detect the line (you can see in the videos below that I put the image in white and black) I'm starting to calculate how to do a controller.

One hour programming later I can say the solution I thought went horribly wrong. I tried to make an easy state machine with no controller yet but, as we can see in the video, it was not a good solution:

[Screencast from 10-04-2023 06:28:34 PM.webm](https://github.com/arantxagb/RoboticaMovil/assets/92941311/d0c9b274-9c34-4874-afd8-dabe7b389975)

By this moment I realized that I needed a controller, so I implemented a P controller to start easy. As I am showing you in the video, for slow races it did a pretty good job. Not what we needed as a solution, but a good start:

[Screencast from 10-04-2023 06:55:16 PM.webm](https://github.com/arantxagb/RoboticaMovil/assets/92941311/6de0a81b-f2e5-4824-afb4-dcc4c6ace34f)

I then implemented a PD controller and was at ease with the result. (At the start I did the derivative control bad because I didn't do anything with the time)

I calculated the error by counting all the white pixels on a line and keeping them in a dupla. In that way i could go to the middle of the dupla and see the coordinates of the centroid and how far they were of the real middle of the image (that was the error).

Now it was the time to think how to control the V, which caused me lots of headaches. At the end I used a P controlled, but not in a "usual" way. I used this formula: HAL.setV(7 - (Kp_v * abs(error_v)//40))

Why did I use "//40"? Because my error could go from 0 to 320. Dividing it by 40 I made the error go from 1 to 8. It was very useful because in that way, depending on how big the curve was, and having a maximum of 7, I could subtract 7 - error. The result is absolute so it will never be negative. Even if it seems to be too much for the error, if the error is that big is very probable the car will loose the line so its better if it goes very slow for that moment.

Finally, if my car loose the line, it would look to the previous error and choose by that to spin in one direction or another.

I have to admit it was difficult to adjust the controllers but at the end I have something like this:

[Screencast from 14-10-23 20:24:18.webm](https://github.com/arantxagb/RoboticaMovil/assets/92941311/61e20582-98ee-4d76-9f3a-9e865aba1c48)

