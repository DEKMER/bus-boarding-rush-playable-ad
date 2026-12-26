# Bus Boarding Rush

An independent 3D playable ad concept by Pantheon Studio.

**[Play in your browser](https://dekmer.github.io/bus-boarding-rush-playable-ad/)** &nbsp; [Watch the gameplay video](https://dekmer.github.io/bus-boarding-rush-playable-ad/gameplay.mp4) &nbsp; [Download the offline game](https://github.com/DEKMER/bus-boarding-rush-playable-ad/raw/refs/heads/main/index.html)

<p align="center">
  <a href="screenshots/01-bus-stop.png"><img src="screenshots/01-bus-stop.png" alt="The first bus pulls up to the stop" width="31%"></a>
  <a href="screenshots/02-boarding.png"><img src="screenshots/02-boarding.png" alt="The blue group boards the second bus" width="31%"></a>
  <a href="screenshots/04-last-seat.png"><img src="screenshots/04-last-seat.png" alt="The last rider heads for the final seat" width="31%"></a>
</p>

Tap a group of commuters and watch them climb the steps, file down the aisle and take their seats. The first bus waits for you. On the next three, match the color and symbol before the doors close. Can you seat all 34 passengers?

## Controls

- Tap or click a waiting group. Watch for new arrivals as boarding zones clear.
- In browsers with Web Audio, sound starts with your first move. Use the speaker button or press **M** to mute and unmute.
- Choose **Play again** or **Try again** for another run.

## Inside this release

| File | Details |
| --- | --- |
| [index.html](index.html) | A single 1.07 MB file with embedded graphics, font, music and sound effects. Open it locally in a WebGL 2 browser. |
| [gameplay.mp4](https://dekmer.github.io/bus-boarding-rush-playable-ad/gameplay.mp4) | One continuous 38.25-second winning run at 1080 × 1920 and 60 fps, with stereo game audio. |
| [screenshots](screenshots) | Five full-resolution frames from that same run, captured before video compression. |

Built with TypeScript, Three.js, Canvas 2D and Web Audio. Passengers follow a fixed-step simulation. A seat counts only when the passenger reaches it. The game has no store redirect, ad SDK, tracking or remote assets.

The video was recorded from the offline build in Chromium using nine real-time, automated touch inputs. The soundtrack pairs *Sunlit Stop*, an instrumental generated for the project with OpenAI Sound, with event-driven synthesized effects.

This is a self-initiated portfolio project. It has no affiliation with Lumi Games. See [resource credits and licences](RIGHTS.md).
