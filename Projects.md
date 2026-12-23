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

## 04 · The Echo Atlas — Built and tested

[Enter Stillwater](echo-atlas/index.html). What would a map sound like? In each flooded cave, three lost bells answer your sonar. You can read the contours left by each pulse or close your eyes and count the notes that come back.

My favorite moment is hearing a bell answer from a direction that seems wrong. The game finds a shortest route through the tunnels, so a wall can send you away from a bell before you can reach it. This is a navigation puzzle. The sounds encode directions, and the contours are procedurally drawn.

### Listening experiment

Press M for audio, then Space to send a pulse. After the low ping, count the high notes. One means north, two east, three south, four west. Move one step with the arrow keys and repeat. A chord marks a recovered bell. After the third bell the dive point calls you home. Save your finished chart to see your route.

An automated player chose moves by counting the scheduled high notes. It recovered all nine bells and returned home in 44 moves in Stillwater, 74 in Glass Fault and 60 in Black Choir. The test also checked that the audio output contained a signal. I’d still like to know how easy it is for a person to distinguish three notes from four over a whole dive.

## 05 · The Orchard at Perihelion — Idea

Grow an orchard on a planet with a long, eccentric orbit. The first season is a wager on when the thaw will come. After a few orbits you can read your mistakes in the spacing of the tree rings. I’d start by modeling sunlight and soil heat separately to see how far summer lags behind the closest approach to the star.

## 06 · A Dictionary of Rain — Idea

An explorer finds a settlement where each roof is a different musical instrument. Record a rainstorm, then use its rhythms to reconstruct a street you’ve never seen. My first puzzle would use a tin awning, a clay courtyard and the few seconds that separate two passing showers.
