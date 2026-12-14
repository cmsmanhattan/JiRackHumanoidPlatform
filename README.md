<h1 align="center">ULTRAS</h1>

<p align="center"><b>A full-size humanoid robot, designed to be built affordably</b></p>

<p align="center"><a href="https://cmsmanhattan.github.io/JiRackHumanoidPlatform/">Open the website</a> · <a href="https://cmsmanhattan.github.io/JiRackHumanoidPlatform/#walk">Watch it walk</a> · <a href="#contact">Contact</a></p>

<p align="center"><img src="assets/img/hero.jpg" width="420" alt="ULTRAS humanoid robot standing, three-quarter view"></p>

ULTRAS stands 1.66 m tall and has 29 motorised joints plus dexterous five-finger hands. The mechanical design is complete, and the robot already walks and recovers from pushes in physics simulation. The first physical prototype is next.

| Height | Weight with hands | Motorised joints | Power |
|---|---|---|---|
| 1.66 m | about 49 kg | 29, plus hands | Swappable batteries |

## Walking

The robot walking with its own balance controller in a physics simulation. Rendered from the engineering model.

<a href="https://cmsmanhattan.github.io/JiRackHumanoidPlatform/#walk"><img src="assets/media/walk_poster.jpg" width="100%" alt="ULTRAS walking in simulation — click to play the video"></a>

[Play the video](assets/media/walk.mp4)

## All sides

Renders of the current engineering model.

<table>
<tr>
<td align="center"><img src="assets/img/front.jpg" width="200" alt="Front view"><br>Front</td>
<td align="center"><img src="assets/img/side.jpg" width="200" alt="Side view"><br>Side</td>
<td align="center"><img src="assets/img/back34.jpg" width="200" alt="Back view"><br>Back</td>
<td align="center"><img src="assets/img/upper.jpg" width="200" alt="Upper body"><br>Upper body</td>
</tr>
</table>

## What it can do

What is already designed and checked in simulation.

- **Walks and keeps its balance.** Plans its footsteps and takes a recovery step after a push.
- **Ready to learn.** The model is prepared for reinforcement-learning training in NVIDIA Isaac.
- **Sees its surroundings.** A depth camera in the chest, a lidar and a camera in the head.
- **Swaps its batteries.** Battery packs slide out of the chest, so a flat battery is swapped instead of waiting for a charge.
- **Thinks on board.** An NVIDIA Jetson computer runs perception and control inside the robot.
- **Built to be affordable.** A printed composite body over a metal frame keeps parts simple to make.

## Brain

ULTRAS thinks with JiRack Ternary Precision 72B, our own large language model. Two other JiRack models are available as options.

### JiRack Ternary Precision 72B

Understands what people say, plans a task step by step and picks which skill the robot runs next. Its weights are ternary, so it needs far less memory than a standard 72B model. 98.3% on our tool-calling test and 75.9% on BFCL v3.

[Try the demo](https://huggingface.co/spaces/CMSManhattan/JiRackTernaryPrecision-72B-demo)

### Option: JiRack Ternary Precision 36B

Built for agents and tool calls, and small enough to run offline: about 11 GB of GPU memory, or a plain CPU. 98.3% on our tool-calling test and 75.1% on BFCL v3.

[Model page](https://huggingface.co/CMSManhattan/JiRackTernaryPrecision-36B)

### Option: JiRack Federal 37B

Plans a robot task and writes it as actions the robot can run, such as driving to a point, and calls tools. Every action it writes passes the robot's own safety checks before anything moves. Built for US federal research programs such as SBIR.

[Model page](https://huggingface.co/CMSManhattan/JiRack-Federal-37B)

### Brain and body

JiRack decides what to do; the NVIDIA Jetson inside the robot sees, keeps balance and moves.

## Where it stands

| Done | Next |
|---|---|
| Complete mechanical design of every part, checked for strength and for 3D printing | Build the first physical prototype |
| Walking and push recovery in physics simulation | Train walking skills in simulation and move them to the robot |
| Simulation model ready for training in NVIDIA Isaac | Public demonstration with dexterous hands |

<h2 id="contact">Contact</h2>

For investment and partnership enquiries.
<a href="https://github.com/cmsmanhattan/JiRackHumanoidPlatform/blob/main/ULTRAS%20%E2%80%94%20seed%20funding%20plan.md">ULTRAS — seed funding plan"</a>

Konstantin Grabko<br>
[grabko@cmsmanhattan.com](mailto:grabko@cmsmanhattan.com)<br>
New York, USA


---

© 2026 Konstantin Grabko. All rights reserved. Images and video are renders of the engineering model. Design files, drawings and parts lists are not published, and no licence to use this design is granted. See [LICENSE.txt](LICENSE.txt).
