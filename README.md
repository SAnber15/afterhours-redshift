[![REDSHIFT · Play now](media/banner.jpg)](https://afterhours.sameer.build/redshift.html)

**[Play REDSHIFT](https://afterhours.sameer.build/redshift.html)** · [Afterhours Arcade](https://github.com/SAnber15/afterhours-arcade) · [Engineering](#engineering)

# Your finish line is the next starting grid.

A gold ring hangs just outside the racing line. Stay centered to top up your boost, or bank hard for a power-up and risk a two-second penalty for missing the gate. Seven other pilots are making the same call.

**Best on mobile. Plays well on PC, too.**

## Trailer

https://github.com/user-attachments/assets/ba9edb85-caf9-4b04-ba37-7545d1914e23

[Download the trailer · 25s · 1080p60 MP4](https://github.com/SAnber15/afterhours-redshift/releases/download/showcase/redshift-trailer.mp4)

<details>
<summary>Watch the social cut · 12.5s · portrait</summary>

https://github.com/user-attachments/assets/33ad0d67-8ac7-401a-8260-f9f399e6916a

[Download the social cut · 1080p60 MP4](https://github.com/SAnber15/afterhours-redshift/releases/download/showcase/redshift-social.mp4)

</details>

## Three courses, 87 gates

<p align="center"><img src="media/loop-1.gif" width="560" alt="Phase Shift protects the ship as it banks around the rings and catches a rival."></p>

The **Orbital Cup** opens with 24 gates on **Halo Run**. Skim a gas giant’s rings, then cut under an icy moon. **Frostline** sends you through 29 gates toward an ocean world. **Ember Rift** finishes the cup with 34 gates between volcanic planets.

## Take the detour

<p align="center"><img src="media/loop-2.gif" width="560" alt="A gold pickup leads into a Hyperboost on Ember Rift."></p>

A laser hit stuns a rival for two seconds. Six shots in a row force a 2.4-second cooldown. Fire in short bursts to keep a shot in reserve. A gold ring can give you a shield, Hyperboost, Ion Cannon, EMP, Energy Siphon or Phase Shift. There’s only room for one.

## Beyond the final gate

<p align="center"><img src="media/loop-3.gif" width="560" alt="A sped-up Grand Prix flight past a blue world toward the next starting grid."></p>

Cross the line in a **Grand Prix** and your ship banks toward the next planet while the rest of the field is still racing. Get there early and you can watch the others pull into formation.

Set up a **Single Race** or **Grand Prix** for two to eight pilots. Pick a speed from Slow to Light Speed, challenge the computer or invite friends by link or room code. In **Time Trial**, the only opponent is the ghost of your best run on this browser.

## Fly by touch or keyboard

| Action | Phone or tablet | PC |
| --- | --- | --- |
| Steer | Drag in the lower left | WASD or arrow keys |
| Boost | Hold Boost | Hold Shift |
| Twin lasers | Hold Fire | Hold Space |
| Use a power-up | Tap the gold slot | E |
| Pause solo or leave | Top right control | Esc |

The ship accelerates automatically. Release Boost to recharge or fly through the center of a gate for an instant boost top-up.

## From Halo Run to Ember Rift

<p align="center">
  <a href="media/01.jpg"><img src="media/01.jpg" width="49%" alt="Eight ships launch toward the first gate of Halo Run."></a>
  <a href="media/02.jpg"><img src="media/02.jpg" width="49%" alt="Phase Shift protects the interceptor as it closes on two rivals."></a>
</p>

<p align="center">
  <a href="media/03.jpg"><img src="media/03.jpg" width="49%" alt="The race display tracks a Hyperboost pass on Frostline."></a>
  <a href="media/04.jpg"><img src="media/04.jpg" width="49%" alt="A gold crystal offers a power-up just off the racing line."></a>
</p>

<p align="center">
  <a href="media/05.jpg"><img src="media/05.jpg" width="49%" alt="Volcanic worlds frame the run through Ember Rift."></a>
  <a href="media/06.jpg"><img src="media/06.jpg" width="49%" alt="Leaving Ember Rift for Halo Run in the Solar Flare Grand Prix."></a>
</p>

## Engineering

![The seven-second flight between races](media/diagram.png)

**One course ends before the race does.** In a Grand Prix, each pilot starts a seven-second flight as soon as they cross. Trailing ships can still change the result. A timing penalty affects the standings without delaying the flight. Once the field has arrived, everyone sees the same countdown.

**Two worlds share a frame.** The renderer keeps the departing course and the incoming planets in the same Three.js scene. A flight planner adapted from Sameer Anber’s Orbital Space Engine steers around the planets and rings. On arrival, scenery, camera and ships shift together to the next starting grid, preserving the view.

**A fair finish at Light Speed.** The server simulates online races at 60 Hz. The browser predicts motion between updates, while the server settles hits and finishes. Blaster shots are checked along their path between ticks so a fast bolt can’t skip through a target.

**Built with** TypeScript, Three.js, WebGL 2, Web Audio, Node.js and WebSockets.

## More from Afterhours

[Afterhours Arcade](https://github.com/SAnber15/afterhours-arcade) &nbsp; · &nbsp; [F1 Realistic](https://github.com/SAnber15/afterhours-f1-realistic) &nbsp; · &nbsp; [Splitshift](https://github.com/SAnber15/afterhours-splitshift) &nbsp; · &nbsp; [Switchyard](https://github.com/SAnber15/afterhours-switchyard)

---

**[Sameer Anber](https://github.com/SAnber15) · Afterhours Racing** &nbsp; / &nbsp; [Play REDSHIFT](https://afterhours.sameer.build/redshift.html)

<details>
<summary>Production credits and rights</summary>

Planetary rendering and flight adapt Sameer Anber’s Orbital Space Engine. The footage combines scripted race inputs, the game’s own synthesized effects and cinematic camera angles. The trailer shows the three Orbital Cup courses and a transfer from the Solar Flare Grand Prix.

Original trailer music generated with OpenAI Sound and edited with the games’ sound effects. Display typography includes Unbounded, Barlow Condensed, Archivo Black, Space Grotesk, Space Mono and Sora.

© Sameer Anber · Afterhours Racing. All rights reserved for original showcase material. Third-party marks and works belong to their respective owners.

</details>
