![Tuk-tuk, a self-driving auto-rickshaw that says what it is doing](img/header.png)

# Tuk-tuk

A self-driving auto-rickshaw. It follows a lane, reads intersection signs, turns, and says out loud what it is doing.

[![The showcase site](thumb.jpg)](https://kkaziruk.github.io/tuktuk-robot/)

**[Drive through the build](https://kkaziruk.github.io/tuktuk-robot/)** · **[Build book](https://kkaziruk.github.io/tuktuk-robot/build-book/)**: 3D parts, print order and a code simulator

Built by Zack Kazirukanyo for Robotics Studio at the University of Notre Dame, September to December 2026.

## Hardware

<img src="img/topdown.jpg" alt="The robot from above at an intersection on the course" width="420">

Raspberry Pi 5, front camera on a mast, side camera, BNO055 IMU, Sabertooth motor controller, 7 inch display, LiFePO4 battery. The body is about 90 printed parts, in small modules that join to each other and fit a 317 mm bed. The battery sits forward and low, because putting it under the rear seat, as in a real auto-rickshaw, would have made the robot less stable.

## What went wrong, and what fixed it

**It recovered in one direction only.** Pushed left, the robot found the lane again. Pushed right, it stopped. The search direction came from the sign of the last steering command, and that command carried a constant correction for drift. After a push to the right it searched the wrong way. The robot now remembers which side it last saw the road on, and every recovery is tested in both directions.

**Shaded grass looked like road.** The first road rule used brightness alone. Road measured 55 to 72 and sunlit grass about 140, but shaded grass fell to between 102 and 124, under the threshold. Three detectors were then compared on the same live frames before one was chosen.

**So did the carpet.** The final course was on patterned carpet, and the road rule marked 80 to 90% of it as road. The fix learns what the carpet looks like during calibration.

**One class made every decision.** The code was rebuilt as separate parts for perception, location, turns, signs, display and audio, with a single controller allowed to write to the motors.

The main lesson was to measure the environment before tuning the code. Five minutes on a real road produced more useful data than any round of simulation.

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

The build, the wiring, the design decisions and the measurements on the real robot are Zack's. Claude wrote the autonomy code and the simulator under Zack's direction, and ChatGPT reviewed it. The motor, IMU, display and controller drivers came from Prof. McLaughlin's course. The code structure follows ideas from [Donkeycar](https://www.donkeycar.com) and [Duckietown](https://duckietown.com). Audio is public-domain songs and CC0 effects from Freesound and Wikimedia Commons.

This repository holds the two websites. Open `index.html` through a web server to run them locally.
