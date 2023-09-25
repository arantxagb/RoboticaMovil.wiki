Today we will be programming a basic vacuum cleaner, with its principal problem, which is that it doesn´t know where it is. What a human problem! 

At first, I wanted to make de program as easy as possible, so I started by reciving the info of the bumper, and going back everytime it collided with a wall. This, surprisingly, did very well. But it wasn´t a robust solution of the problem, so i searched for other options.

At this point I decided to implement a state machine, with only two states: forward and turn. In this case, if the vacuum cleaner bumped into a wall, it made a turn and go back to state forward.

