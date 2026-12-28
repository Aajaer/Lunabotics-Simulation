# Lunabotics Simulation

This is a simulation of our LunaBotics rover. It runs in NVIDIA Isaac Sim.

The goal is to test the rover on fake moon soil before we try things on the real robot. The rover can drive to the digging zone, dig, and build the berm by itself.

The code is not here yet since we are still testing. For now this page just shows how it works.

## What is new

- The rover now does the whole job by itself. It drives, digs, backs up, unloads on the berm and goes again.
- We went from two LiDARs to one. It sits right on top of the box, next to the IMU. Before this the LiDARs were just floating next to the robot, which would not work in real life.
- The rover drives to the digging zone backwards now. The digger blocks the view in the front, so the LiDAR looks out the back.
- It waits about 3 seconds before it moves so the IMU can settle. Without this it slowly lost track of which way it was facing.
- It got better at telling a real hole from a small dip in the soil.
- There is a C++ version of the self driving now. It makes the same choices as the Python one but runs about 30 times faster on our PC. We still have to try it on the Jetson.
- The simulation used to run out of memory after a while. That is fixed.

## The arena

![The arena with rocks, holes and the rover](screenshots/arena.png)

The arena has rocks, holes and a big column in the middle, kind of like the real competition. The rover starts in the green area and has to get past everything to reach the digging side.

## The soil

The soil is made of almost a million small particles. This means the ground actually moves. The wheels can slip and sink, and the rover can get stuck if it is too heavy.

We wanted this because real robots get stuck too. If it drove perfectly every time, it would not help us much.

## Self driving

![The rover planning a path around rocks](screenshots/self-driving.png)

The rover does not use any cameras. It uses:

- One LiDAR on top of the box, tilted down to the back. It finds rocks, holes and the column
- An IMU to know how it is tilting and turning
- The wheels, to know about how far it went

It makes a map while it drives. Then it picks a path around the things it found. If it gets stuck or too close to something, it backs up and tries again.

What the colors mean:

- Green dots are what the LiDAR sees
- Red circles are rocks or the column
- Blue circles are holes
- The pink line is the path it wants to take

## Digging and the berm

![The rover digging with the bucket chain](screenshots/digging.png)

The bucket chain tilts down into the soil and scoops it up. The rover digs a few bites, lifts the digger, backs up to the berm area and unloads. It does this 4 times.

![The berm after 4 loads](screenshots/berm.png)

Right now the soil it carries does not make the rover heavier. We turned that off for testing.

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

On the real soil it finished the whole job in the last run. It did 4 loads and moved about 38 kg of soil. The berm came out 14 cm high and a bit over 1 meter long. It bumped a couple of rocks but only moved them about 1 cm.

The run before that did not go so well. It kept rocking back and forth in one spot, dug itself a pit and tipped over on the third load. We changed the driving so it stops doing that. It has only finished once since then, so we still need more runs to be sure.

We also ran 20 quick tests without the soil. 8 were in our normal arena and 12 had more rocks and holes packed in. It built the berm in 18 of them. In 11 of them it did it without touching anything. The packed ones are where it has the most trouble, and having only one LiDAR makes those harder.

## What is left

- Run it more times on the soil to make sure it does not tip over again
- Stop it from clipping rocks and holes when there are a lot of them
- Test it at full weight. Right now the rover is set to 36 kg, but the real one can be up to 80 kg. At 80 kg it sinks and gets stuck, so we need to change the tires or something else on the real robot first
- Try the self driving on the Jetson
- Compare it with the real robot
