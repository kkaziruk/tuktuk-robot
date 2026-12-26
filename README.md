![Tuk-tuk: follows a lane, reads signs, and recovers when it is pushed off the road](img/header.png)

# Tuk-tuk

A self-driving auto-rickshaw. It has to pick out the road with one camera against grass, shade and patterned carpet, read intersection signs, turn by its own sense of heading, and find its way back when it is knocked off course. It says out loud what it is doing.

[![The showcase site](thumb.jpg)](https://kkaziruk.github.io/tuktuk-robot/)

**[Drive through the build](https://kkaziruk.github.io/tuktuk-robot/)** · **[Build book](https://kkaziruk.github.io/tuktuk-robot/build-book/)**: 3D parts, print order and a code simulator

Built by Kaza-Zack Kazirukanyo for Robotics Studio at the University of Notre Dame, September to December 2026.

## Inside the build

![The build model pulled apart, with its main parts labelled](img/exploded.jpg)

Raspberry Pi 5, front camera on a mast, side camera, BNO055 IMU, Sabertooth motor controller, 7 inch display, LiFePO4 battery. The body is about 90 printed parts, in small modules that join to each other and fit a 317 mm bed. The battery sits forward and low, because putting it under the rear seat, as in a real auto-rickshaw, would have made the robot less stable.

## How it drives

<img src="img/topdown.jpg" alt="The robot from above at an intersection on the course" width="420">

**Finding the road.** Brightness alone cannot separate road from its surroundings. Road measured 55 to 72 and sunlit grass about 140, but shaded grass fell to between 102 and 124, and the patterned carpet on the final course passed as road over 80 to 90% of its area. The detector was chosen by comparing three on the same live frames, and it learns what the floor looks like during calibration.

**Getting back on it.** The robot remembers which side it last saw the road on and searches that way first. The sign of the last steering command is not enough, because it also carries a constant correction for drift. Every recovery is tested in both directions.

**Keeping one hand on the wheel.** Perception, location, turns, signs, display and audio are separate parts, and a single controller is allowed to write to the motors.

**Tuning from measurements.** Thresholds come from readings taken on the real course. Five minutes on a real road produced more useful data than any round of simulation.

## Testing

Every change ran through a simulator with a 90-case fault matrix: shoves of 15 to 55 cm in both directions, drops in lighting, camera and IMU faults, and hidden signs. A case passes only if the robot recovers or announces that it is stopping.

| Check | Result | Where |
|---|---|---|
| Full course runs | 9 of 9 | simulator |
| Fault cases | 88 of 90 | simulator |
| Sign recognition | 230 of 240 test images, none mistaken for another sign | recorded images |
| Drift, driving straight for 20 s | under 2 degrees | real robot |

**The final demo, 15 December.** The robot drove the whole course: lane following, signs and intersections. It was not hands-off. A person helped the turns with a single button press, the Raspberry Pi restarted once, and some fixes were made live.

## Credits

The motor, IMU, display and controller drivers came from Prof. McLaughlin's course. The code structure follows ideas from [Donkeycar](https://www.donkeycar.com) and [Duckietown](https://duckietown.com). Audio is public-domain songs and CC0 effects from Freesound and Wikimedia Commons.

This repository holds the two websites. Open `index.html` through a web server to run them locally.
