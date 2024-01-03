Today, we are tasked with programming a basic vacuum cleaner that faces a fundamental challenge—it lacks the ability to determine its location. Due to this limitation, traditional route planning becomes impossible. To address this issue, I initially opted for a straightforward approach, wherein the vacuum cleaner would receive information from its bumper and retreat whenever it collided with a wall. Surprisingly, this method proved effective, yet it lacked the robustness required for a comprehensive solution. Subsequently, I explored alternative strategies.

At this juncture, I decided to implement a basic state machine with just two states: "forward" and "turn." If the vacuum cleaner encountered a wall, it would transition to the "turn" state before reverting to the "forward" state.

To introduce a degree of intelligence and randomness into the program, I introduced an "emergency" state and made the "turn" state random. If the vacuum cleaner, through random turns, failed to identify a viable route, it would enter the "emergency" state, causing the machine to turn slowly until a potential route was identified.

Recognizing the limitations of relying solely on bumpers, I upgraded the system by incorporating a 180-degree laser, ensuring that the vacuum cleaner would never physically touch the wall.

A final challenge emerged: the risk of the vacuum cleaner stopping near a wall and potentially scratching itself during rotation. Such damage would be unacceptable for a commercial vacuum. To mitigate this, I introduced an additional state to the state machine: "backward." The vacuum enters this state whenever it senses an obstacle, bringing it to a halt and preventing any potential damage.

In summary, the vacuum cleaner now navigates intelligently by combining information from bumpers and lasers, implementing a state machine with states such as "forward," "turn," and "emergency," and including a protective "backward" state to prevent potential damage near walls.

The state machine can be seen like this:

![Untitled](https://github.com/arantxagb/RoboticaMovil/assets/92941311/4394d9ed-e3dd-4bbe-8240-8d4240e87ae9)

Then, by giving it some time, we had this:

(Video antiguo, unibotics está caído y no puedo probarlo)

![image](https://github.com/arantxagb/RoboticaMovil/assets/92941311/5bf9aed4-a24d-4894-8fd0-e81b5da880b5)


[Screencast from 09-28-2023 10:53:48 AM.webm](https://github.com/arantxagb/RoboticaMovil/assets/92941311/9b2bbfa7-3b12-4459-9c32-61647410e5ec)


