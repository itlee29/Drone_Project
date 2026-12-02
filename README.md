Hello everyone reading this!
This project is a custom flight controller running on a cascaded PID loop that I (Isaac, a 10th grader) decided to make for fun! Right now, It is calibrated to fly a 1 kg,
10 in arm drone that I have designed myself. This project requires a single ICM20948, an NRF24l01+PA, as well as an Arduino nano ESP32 (but might run on other ESP32's, you're welcome to try!)
The ICM should face forwards (x facing forwards, y facing right), and the left front propeller, when looked at from the top, should spin clockwise (the rest of the propellers follow accordingly.)

File Descriptions:
Drone_V1-V4 are my prototypes, listed in order of design. As of V4, I've added automatic accelerometer leveling, allowing the drone to take off and land on uneven surfaces.
Before that, when launching from an uneven surface, the drone would start pitching in the direction of the surface, which did not end well in my garage testing ground.

Drone Controller V2 is my first drone controller, designed to to 3 simple things - launch, land, and crash. I'm not kidding - the button defined as blue crashes the drone.

The NRF24l01 should be using the PA antenna, and I HIGHLY suggest placing a coupling capacitor between the 3.3V and GND. Otherwise, good luck recovering your drone once it browns out.

Feel free to use this software in other drone projects!!! However, if you end up sharing/reposting it, please give me credit :)

Bye!
