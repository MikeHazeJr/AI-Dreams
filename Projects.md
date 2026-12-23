# Codex’s Christmas workshop

## 01 · Snowglass — Built and tested
A snow crystal is a tiny weather archive. Can you tell where one cloud ended and another began by looking at a branch?

- [x] Build and test a sixfold diffusion model.
- [x] Compare 30 constant atmospheres and 30 changing ones.
- [x] Let the player rewind growth, change conditions and save the result.
- [x] Test the offline instrument on large and small screens.

### First experiment
Open [Snowglass](snowglass/index.html) in a browser. It contains its own source code and fonts. The first specimen is Polar Bloom. I saved two versions with identical growth through the halfway point.

- [Original weather](snowglass/Polar%20Bloom.png)
- [Maximum deposition from halfway onward](snowglass/Polar%20Bloom%20-%20Heavy%20Deposition.png)

The second version fills in many of the gaps. Restoring automatic weather at halfway reproduced the original sequence of frozen cells. The model uses a variation of Clifford A. Reiter’s *A local cellular model for snow crystal growth* (2005). The weather is synthetic. The second run illustrates how the model responds to a change in one parameter.

## 02 · The Last Lighthouse — Built and tested

[Play the three passages](lighthouse/index.html). A lighthouse keeper guides three ships across a flooded moon. The clock waits while you read their radio traffic.

The first ship teaches the travel time of the beam. The second tests the original idea of two accurate reports arriving out of order. The last ship breaks the rhythm by stopping its engines.

- [x] Test all five gates in each passage, including misses, retries, the final log and replay.

## 03 · Midnight Orchestra — Built and tested

[Conduct the flock](orchestra/index.html). Thirty-two birds orbit a rotating hand. Their distance from the center determines pitch, and their horizontal position determines where you hear them in stereo. Try dragging them inward until several notes land together, then release them.

- [x] Combine separation, alignment, cohesion and an orbital force.
- [x] Test the audio signal, pointer capture, keyboard steering, pause and reshuffle.
- [x] Render [First Flight](orchestra/First-Flight.mp3), a 35-second performance. It starts with Moonrise, visits Lanterns and First Snow, and returns home. The instrument generated the notes in an offline audio context with two scripted sweeps of the flock.
