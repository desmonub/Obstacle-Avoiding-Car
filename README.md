<p align="center"><picture>
  <source media="(max-width: 600px)" srcset="docs/header-phone.svg">
  <img src="docs/header.svg" width="960" alt="Obstacle Avoiding Car. Seen from above, a small car stops in front of a crate, looks right and left, and turns to the free side.">
</picture></p>

I'm not working on this anymore. The code is here as I left it.

# Obstacle avoiding car

An Arduino car that drives forward until something is closer than 50 cm, then looks right and left with a servo mounted ultrasonic sensor and turns towards the clear side. If both sides are blocked it backs up and checks again.

[Obstacle_Avoiding_Car](https://github.com/desmonub/Obstacle_Avoiding_Car) is an earlier copy of the same sketch.

## Wiring

| Arduino Uno pin | Goes to |
|---|---|
| 8 | ultrasonic Trig |
| 7 | ultrasonic Echo |
| 9 | servo signal |
| 2, 3 | left motor, forward and back (through a motor driver) |
| 4, 5 | right motor, forward and back |

## What it does when something is in the way

1. Stops.
2. Turns the sensor right, ahead and left, half a second each, and measures every time.
3. If the right is clear, turns right. If only the left is clear, turns left.
4. If neither is clear, backs up for half a second and starts over.

The distance that counts as clear is `Max_D` at the top of the sketch.

## Setup

Install the HCSR04 library by Martin Sosic and the Servo library, then upload [Obstacle_Avoiding.ino](Obstacle_Avoiding.ino). It compiles for the Uno.

The library returns -1 when it gets no echo, and the sketch treats that as an obstacle.

The servo and sensor idea is also used in [Radar](https://github.com/desmonub/Radar). Other cars of mine: [Robotic-Car](https://github.com/desmonub/Robotic-Car) (Bluetooth) and [CED](https://github.com/desmonub/CED) (WiFi).

## Licence

GPL-3.0, see [LICENSE](LICENSE).
