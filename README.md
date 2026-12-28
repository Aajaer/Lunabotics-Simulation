# Lunabotics Simulation

This is a simulation of our LunaBotics rover. It runs in NVIDIA Isaac Sim.

The goal is to test the rover on fake moon soil before we try things on the real robot. The rover can drive, dig, and get itself to the digging zone.

The code is not here yet since we are still testing. For now this page just shows how it works.

## The arena

![The arena with rocks, holes and the rover](screenshots/arena.png)

The arena has rocks, holes and a big column in the middle, kind of like the real competition. The rover starts in the green area and has to get past everything to reach the digging side.

## The soil

The soil is made of almost a million small particles. This means the ground actually moves. The wheels can slip and sink, and the rover can get stuck if it is too heavy.

We wanted this because real robots get stuck too. If it drove perfectly every time, it would not help us much.

## Self driving

![The rover planning a path around rocks](screenshots/self-driving.png)

The rover does not use any cameras. It uses:

- One LiDAR that looks straight ahead to find rocks
- One LiDAR that points down at the ground to find holes
- An IMU to know how it is tilting and turning
- The wheels, to know about how far it went

It makes a map while it drives. Then it picks a path around the things it found. If it gets stuck or too close to something, it backs up and tries again.

What the colors mean:

- Yellow dots are what the front LiDAR sees
- Green dots are what the ground LiDAR sees
- Red circles are rocks or the column
- Blue circles are holes
- The pink line is the path it wants to take

## Digging

![The rover digging with the bucket chain](screenshots/digging.png)

The bucket chain tilts down into the soil and scoops it up. When the rover picks up soil it gets heavier, just like it would in real life.

## Controls

| Key | What it does |
| --- | --- |
| A | Turn self driving on or off |
| Arrows | Drive by hand |
| Space | Stop everything |
| D / E | Lower or raise the digger |
| B | Turn the bucket chain on or off |
| U | Unload the soil |
| P | Show or hide what the sensors see |

## How it is going

The rover made it from the start to the digging zone by itself on the simulated soil.

We also ran 16 quick tests with different rocks and holes, but without the soil. It made it 15 times. In 3 of those it bumped a rock or clipped a hole, so that still needs work.

## What is left

- Stop it from clipping rocks and holes
- Make it dig and build the berm by itself
- Test it at full weight. Right now the rover is set to 36 kg to make testing easier, but the real one can be up to 80 kg
- Compare it with the real robot
