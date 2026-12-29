# Meet on Common Ground

**How do you find someone you can’t see, in a room you never enter?**

Two people take part in this TouchDesigner installation, **one in each of two separate rooms**. In Room A, one person walks across a projection of golden soil called *Dirt*. In Room B, the other explores a green landscape called *Grass*. They can’t see each other or speak to each other. As they walk, each hears a changing sound that gives them clues about where the other person is.

[Watch the installation and read the process journal](https://dems.asc.ohio-state.edu/index.php/cycle-2-meet-on-common-ground-finding-connection-through-movement/) · [Download the final TouchDesigner project](https://github.com/fwang20060226-glitch/Meet-on-Common-Ground/raw/refs/heads/main/Meet_on_Common_Ground_Encounter_Final.toe)

## How two people meet across rooms

An Orbbec depth sensor in each room tracks one person’s position on the floor. TouchDesigner maps both floors onto the same virtual space. Once both people have moved, the search begins. There’s no countdown. Each person can take a step, stop to listen and change direction.

**The two people stay in their own rooms for the entire experience.** When their positions on the shared map are close enough for about 1.2 seconds, a chord sounds in both rooms. Golden rings spread across the projections. The soil and grass gradually merge into a single landscape that both people can continue to shape.

## Setting up the two-room installation

The final project is `Meet_on_Common_Ground_Encounter_Final.toe`, saved in TouchDesigner 2025.33230 on Windows. Each room needs a clear walking area, an Orbbec depth sensor, a projector and its own audio output.

One way to run the installation is to use two computers on the same local network. Open the project on both, start the timeline and select `/project1/shared_plane`.

| Setting | Room A · Dirt | Room B · Grass |
| --- | --- | --- |
| **Play** → **运行方式** | 教室 A / Host | 教室 B / Join |
| **Network** | Check the game port | Enter Room A’s local IPv4 address and match its game port |
| **玩家输入** | DIRT → Orbbec / Ground | GRASS → Orbbec / Ground |
| **Projection** | Send view A to the Dirt projector | Send view B to the Grass projector |

Calibrate each floor with the walking area empty. During setup, we could see the depth feed from the second room even when the tracker couldn’t identify the floor. Adjusting the camera angle so the sensor could see a broad patch of floor was an important check.

Before inviting participants in, have one person walk in each room. Check that each projection follows the right person and each room receives its own sound cues. Test the encounter by standing at corresponding positions on the two floors.

## Why I removed the countdown

In our first test, someone could make a beautiful pattern without realizing there was a second player. We added a check for movement in both rooms and gave the meeting its own sound and visual response.

I also took out the timer. Watching the installation in the Motion Lab, I kept noticing a small pause. A participant would stop, study the projection, then turn and try a different direction. I wanted to leave time for that decision. If we build another version, I’d like people to see a lasting trace of what they made together after they met.

## Collaboration

**Freya Wang and Shihua Wang** · ACCAD, The Ohio State University

Shihua built the initial Dirt and Grass environments and developed their particle behavior. I focused on the interaction sequence, movement confirmation and encounter feedback. We tested the installation together, troubleshooting sensor calibration, projection and communication between rooms.

<details>
<summary>Optional keyboard test on one computer</summary>

Use this preview to check the interaction logic without the two-room equipment.

1. On `/project1/shared_plane`, set **Play → 运行方式** to **单机双画面 / Split**.
2. On **DIRT** and **GRASS**, set **玩家输入** to **键盘 / Keyboard**.
3. On **Play**, click **打开游戏画面**. Move both players to begin.

| Player | Move | Call the other player |
| --- | --- | --- |
| Dirt | `W` `A` `S` `D` | `Q` |
| Grass | `I` `J` `K` `L` | `U` |

</details>
