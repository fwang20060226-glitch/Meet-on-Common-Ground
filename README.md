# Meet on Common Ground

**Can two people find each other without seeing or speaking to one another?**

One person walks across a golden landscape called *Dirt*. In another room, someone else explores *Grass*. Each can hear clues about the other’s position. Neither can see the other’s screen.

[Watch the installation and read the process journal](https://dems.asc.ohio-state.edu/index.php/cycle-2-meet-on-common-ground-finding-connection-through-movement/) · [Download the TouchDesigner project](https://github.com/fwang20060226-glitch/Meet-on-Common-Ground/raw/refs/heads/main/Meet_on_Common_Ground_Encounter_Final.1.toe)

## What happens when they meet?

The search starts once both people have taken a step. Their rooms share a virtual map, but only part of the two landscapes overlaps. The location of that overlap changes from round to round.

When the two people find each other, a chord sounds in both rooms. Gold rings spread across the ground, and green and gold textures begin to mix. The two participants can keep walking and see how their movements shape the same landscape.

## Try both rooms on one keyboard

Open `Meet_on_Common_Ground_Encounter_Final.1.toe` in TouchDesigner and start the timeline. The saved project expects depth cameras. To explore the interaction without them, select `/project1/shared_plane` and use its custom parameters.

1. On **Play**, set **运行方式** to **单机双画面 / Split**.
2. On both **DIRT** and **GRASS**, set **玩家输入** to **键盘 / Keyboard**.
3. Back on **Play**, click **打开游戏画面** to open the preview. Move both players to begin.

| Player | Move | Call the other player |
| --- | --- | --- |
| Dirt | `W` `A` `S` `D` | `Q` |
| Grass | `I` `J` `K` `L` | `U` |

## Building the installation

We used two Orbbec depth sensors, projectors and separate audio outputs. TouchDesigner maps each person’s position on the floor into the shared space. We tested NDI to carry media between rooms. We saved this version in TouchDesigner 2025.33230 on Windows.

During setup, we could see the depth feed from the second room, yet the tracker could not find the floor. Before calibrating, check the camera angle, clear the tracking area and make sure the sensor can see a broad patch of floor in each room.

## Why I removed the countdown

In our first test, someone could make a beautiful pattern without realizing there was a second player. We added a check for movement in both rooms and gave the meeting its own sound and visual response.

I also took out the timer. Watching the installation in the Motion Lab, I kept noticing a small pause. A participant would stop, study the projection, then turn and try a different direction. I wanted to leave time for that decision. If we build another version, I’d like people to see a lasting trace of what they made together after they met.

## Collaboration

**Freya Wang and Shihua Wang** · ACCAD, The Ohio State University

Shihua built the initial Dirt and Grass environments and developed their particle behavior. I focused on the interaction sequence, movement confirmation and encounter feedback. We tested the installation together, troubleshooting sensor calibration, projection and communication between rooms.
