# The words xQc read out loud

In December 2026 the streamer xQc read a long list of game making words to his AI agents, one after another. These are the words a fan transcript of that clip caught, put in easy English here. The transcript was made by a machine, so a word may be missing. Use two or three that fit your scene. Never paste the whole list.

## 1. Screen space reflections

Instead of: the floor should mirror things.
Meaning: Shiny floors and water reflect what’s already on the screen. Cheap, but things outside the screen don’t reflect.
Say: Add screen space reflections to the wet road.

## 2. Shadow maps

Instead of: add shadows.
Meaning: The light takes a picture of what it can see. What it can’t see is in shadow.
Say: Use shadow maps for the sun, two thousand pixels wide, with soft edges.

## 3. Virtual shadow maps

Instead of: the shadows look blocky.
Meaning: Very sharp shadows that use detail only where you look. Mostly an Unreal Engine word.
Say: Use virtual shadow maps so shadows stay sharp near and far.

## 4. Voxel global illumination

Instead of: light should bounce.
Meaning: The scene is copied as small blocks, and light bounces between them live.
Say: Use voxel global illumination so the red wall colours the floor.

## 5. Baked global illumination

Instead of: good light but no lag.
Meaning: The bounced light is worked out once and saved. Fast on phones, but things in it can’t move.
Say: Bake the global illumination for the level and use light probes for moving players.

## 6. Colour grading

Instead of: make it look like a movie.
Meaning: Changing all the colours at the end to give one mood.
Say: Colour grade it: warm lights, teal shadows, a little less colour.

## 7. Chromatic aberration

Instead of: that colour split at the edges.
Meaning: Thin red and blue edges, like a cheap lens. Use very little, or only on a hard hit.
Say: Add a short chromatic aberration only when the player takes a big hit.

## 8. Skeletal animation

Instead of: the body should move.
Meaning: Bones inside the model move the skin.
Say: Use skeletal animation with idle, walk, run and hit.

## 9. Control rig

Instead of: I want to pose the character.
Meaning: Handles on the bones, so you can move a hand or a hip easily.
Say: Build a control rig with handles for hands, feet, hips and head.

## 10. Full body IK

Instead of: his feet go through the stairs.
Meaning: You say where hands and feet must be, and the whole body bends to fit.
Say: Use full body IK so the feet sit on the steps and the hips drop.

## 11. Blend spaces

Instead of: walking to running looks jumpy.
Meaning: Mixes animations smoothly by speed and direction.
Say: Use a blend space from idle to walk to run, driven by speed.

## 12. State machines

Instead of: the animations fight each other.
Meaning: A list of states and rules for changing between them.
Say: Make an animation state machine: idle, run, jump, fall, land.

## 13. Motion warping

Instead of: he misses the ledge.
Meaning: Stretches an animation a little so it lands in the right place.
Say: Use motion warping so the climb always reaches the ledge.

## 14. Strand hair

Instead of: real hair.
Meaning: Hair made of real single threads and not flat cards. Beautiful and heavy.
Say: Use strand hair for the main character only, with a cheap version far away.

## 15. Particle systems

Instead of: sparks and smoke.
Meaning: Many tiny things with simple rules: born, move, fade.
Say: Add a particle system for sparks: twenty at each hit, gone in a third of a second.

## 16. GPU particles

Instead of: a lot more sparks.
Meaning: The graphics chip moves them, so you can have hundreds of thousands.
Say: Use GPU particles for the sandstorm.

## 17. Soft particles

Instead of: the smoke has a hard line on the floor.
Meaning: Smoke fades where it touches things.
Say: Turn on soft particles for smoke and dust.

## 18. Fracture

Instead of: break it into pieces.
Meaning: The object is cut into parts that fly apart when hit.
Say: Fracture the crate into fifteen pieces and remove them after four seconds.

## 19. Soft body

Instead of: squishy like jelly.
Meaning: A thing that bends and comes back.
Say: Make the slime a soft body that squashes when it lands.

## 20. Haptics

Instead of: the phone should shake a bit.
Meaning: Small vibrations you feel in the hand.
Say: Add light haptics for a jump and strong ones for a crash.

## 21. Hitstop

Instead of: the punch feels weak.
Meaning: Everything freezes for a very short moment when a hit lands.
Say: Add fifty milliseconds of hitstop on heavy hits.

## 22. Screen shake

Instead of: make the explosion big.
Meaning: The camera shakes for a moment and calms down.
Say: Add screen shake that fades in a quarter of a second, with a setting to turn it off.

## 23. Coyote time

Instead of: I pressed jump and it didn’t jump.
Meaning: You can still jump for a tenth of a second after you leave the edge.
Say: Add one hundred milliseconds of coyote time.

## 24. Anticipation

Instead of: the attack comes from nowhere.
Meaning: A small move back before the big move.
Say: Add two tenths of a second of anticipation before the boss swings.

## 25. Spatial audio

Instead of: I can’t hear where he is.
Meaning: Sound comes from a place and a direction.
Say: Use spatial audio for footsteps.

## 26. Occlusion and obstruction

Instead of: he sounds the same behind the wall.
Meaning: Walls make a sound duller and quieter.
Say: Add audio occlusion: a closed door cuts the high sounds.

## 27. Reverb zones

Instead of: the cave sounds like a room.
Meaning: Areas with their own echo.
Say: Put a long reverb zone in the cave and a short one in the hut.

## 28. Convolution reverb

Instead of: echo like a real church.
Meaning: Uses a recording of a real place’s echo.
Say: Use convolution reverb with a church recording for the temple.

## 29. World partition

Instead of: the map is too big to load.
Meaning: The world is cut into squares, and only the near ones are loaded.
Say: Use world partition with streaming so only near squares are loaded.

## 30. Composition

Instead of: make the view look good.
Meaning: How things are placed in the picture.
Say: Fix the composition: one big shape, a clear path, and the goal in the light.

## 31. Frame budget

Instead of: don’t let it lag.
Meaning: The time you have for each picture. For sixty pictures a second it’s about sixteen milliseconds.
Say: Keep to a frame budget of sixteen milliseconds on a cheap phone.

## 32. GPU profiling

Instead of: find what is slow.
Meaning: Measuring what the graphics chip spends its time on.
Say: Do GPU profiling first and show me the three slowest things.

## 33. Bindless rendering

Instead of: too many different materials.
Meaning: The graphics chip can reach all textures at once, without swapping. For big projects.
Say: Would bindless rendering help here, or are draw calls the real problem?

## 34. Memory streaming

Instead of: it uses too much memory.
Meaning: Big files are loaded when needed and dropped after.
Say: Stream the textures and stay under one gigabyte.
