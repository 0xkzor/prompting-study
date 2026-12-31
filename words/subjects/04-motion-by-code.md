# Motion by code

Make things move well. 36 words.

## Start with these

### Easing

Instead of: it moves like a robot
Meaning: Speeding up and slowing down during a movement.
Use it when: Something moves at one flat speed.
What you get: Movement feels natural and not mechanical.
Say: Make a card slide in from the right. Animate the card with ease-out easing, 400 ms. Fast start, soft stop.

### Spring

Instead of: make it more natural
Meaning: Movement that behaves like a real spring, with a little bounce.
Use it when: A panel or button should feel alive.
What you get: Buttons and panels feel physical, and you can stop them halfway.
Say: Make a panel that opens from below. Use a spring for the panel: stiffness 260, damping 22.

### Stagger

Instead of: don’t show it all at once
Meaning: Starting each item a moment after the one before.
Use it when: Many things appear at the same moment.
What you get: A list flows in like a wave, and the eye can follow it.
Say: Show my list when the page opens. Stagger the list items by 40 ms each, from top to bottom.

### Anticipation

Instead of: the jump looks weak
Meaning: A small move the other way before the big move.
Use it when: A move starts with no warning and looks weak.
What you get: The action feels strong, and the eye is ready for it.
Say: Add anticipation: the box squats for 120 ms before it jumps.

### Squash and stretch

Instead of: make the ball feel real
Meaning: Getting flat when it hits, and long when it moves fast.
Use it when: Something soft looks like stone when it lands.
What you get: A dead shape gets weight and life.
Say: Add squash and stretch to the ball. Keep its volume the same.

### Motion blur

Instead of: fast things look jumpy
Meaning: A smear in the direction something moves.
Use it when: Quick moves look like they skip.
What you get: Fast movement looks smooth, like film.
Say: Add motion blur to fast moves only, with a 180 degree shutter.

### Parallax

Instead of: make the page feel deep
Meaning: Far layers move slower than near layers.
Use it when: A page feels like flat paper.
What you get: A flat page gets depth as you scroll.
Say: Make a page with hills that scrolls. Add parallax with 3 layers. The back moves at 20% speed, the front at 100%.

### Morph

Instead of: change one shape to another
Meaning: One shape slowly becoming another shape.
Use it when: An icon changes by blinking.
What you get: Two pictures feel like one thing that changes.
Say: Make a play button. Morph the play icon into the pause icon in 250 ms.

### Shared element transition

Instead of: the next page just jumps in
Meaning: The thing you tapped travels and becomes part of the next screen.
Use it when: Opening something feels like a new page, not the same thing.
What you get: People always know where they came from.
Say: Make a photo list that opens each photo. Use a shared element transition: the photo grows from the list into the detail page.

### Seamless loop

Instead of: it jumps when it repeats
Meaning: An animation whose last frame matches its first.
Use it when: Your animation jumps when it starts again.
What you get: It can run all day and nobody sees where it restarts.
Say: Animate three dots going round a circle. Make it a seamless loop of 6 seconds. The last frame must equal the first.

## Feel of the move

### Duration

Instead of: make it faster
Meaning: How long the move takes.
Use it when: The app feels slow or nervous.
What you get: It feels quick but clear.
Say: Make a card that opens when I tap it. Set the duration to 250 ms for small things and 400 ms for full pages.

### Cubic-bezier

Instead of: a special smooth feel
Meaning: Four numbers that shape the speed.
Use it when: You want all moves to feel the same.
What you get: Your own style of movement.
Say: Make a card that opens when I tap it. Use cubic-bezier(.22,.9,.24,1) for every move.

### Overshoot

Instead of: go a little too far then back
Meaning: It passes the end, then returns.
Use it when: The stop feels dead.
What you get: Lively and playful.
Say: Make a card that opens when I tap it. Add a small overshoot of 6% when the card opens.

### Damping

Instead of: too bouncy
Meaning: How quickly a bounce dies.
Use it when: It wobbles for too long.
What you get: You control how calm it is.
Say: Raise the damping so it bounces only once.

### Follow-through

Instead of: the parts stop together
Meaning: Loose parts arrive a bit later.
Use it when: A character moves like a statue.
What you get: Weight and life.
Say: Animate a running dog. Add follow-through: the tail stops 120 ms after the body.

### Secondary motion

Instead of: only one thing moves
Meaning: Small moves that support the main one.
Use it when: The main move looks lonely.
What you get: The scene feels alive.
Say: Animate a girl walking. Add secondary motion: her hair and scarf move after each step.

### Arcs

Instead of: it moves in a straight line
Meaning: Natural things move on curves.
Use it when: Movement looks like a machine.
What you get: Smooth, living movement.
Say: Animate a waving hand. Move the hand on arcs, never in straight lines.

### Timing

Instead of: the speed feels wrong
Meaning: How many frames each action gets.
Use it when: A stone moves like paper.
What you get: Heavy things feel heavy.
Say: Fix the timing: the heavy box takes twice as long to start.

### Hold

Instead of: let me look at it
Meaning: A short still moment.
Use it when: It changes before you can read it.
What you get: People have time to read.
Say: Add a hold of 1.5 seconds on the last word.

### Interruptible

Instead of: I tapped again and it waited
Meaning: You can stop or turn a move halfway.
Use it when: Fast tapping breaks it.
What you get: The app always listens.
Say: Make the animation interruptible: a second tap reverses it from where it is.

### Velocity

Instead of: it forgets my swipe
Meaning: The speed your finger had.
Use it when: A swipe stops the moment you let go.
What you get: A flick feels natural.
Say: Keep the finger’s velocity when I let go, then slow down.

### Snap points

Instead of: stop at the right place
Meaning: Places where a scroll likes to stop.
Use it when: The scroll stops halfway.
What you get: Never stuck between two cards.
Say: Make a row of cards I can scroll. Add snap points so one card always lands in the middle.

### Rubber band

Instead of: the end feels hard
Meaning: It stretches a little past the end.
Use it when: A list ends like a wall.
What you get: A soft edge, like an iPhone.
Say: Make a scrolling list. Add a rubber band effect at the top and bottom of the list.

## Making it

### Keyframes

Instead of: move from here to there
Meaning: The main positions; the computer fills the rest.
Use it when: You need more than a start and an end.
What you get: You control the exact moments.
Say: Animate my logo. Write keyframes at 0%, 60% and 100%.

### Timeline

Instead of: do this, then that
Meaning: All moves placed in order.
Use it when: Several things must follow each other.
What you get: Everything happens at the right time.
Say: Animate my logo. Put it on one timeline: logo at 0 s, name at 0.4 s, line at 0.7 s.

### Tween

Instead of: fill in the middle
Meaning: The steps between two positions.
Use it when: A number or a size jumps.
What you get: Smooth change with little work.
Say: Tween the number from 0 to 1,250 in 0.8 seconds.

### Loop

Instead of: play it again and again
Meaning: It repeats.
Use it when: It plays once and stops.
What you get: It can run forever.
Say: Animate my logo. Loop it with a pause of 2 seconds between turns.

### Frame rate

Instead of: it isn’t smooth
Meaning: Pictures shown every second.
Use it when: A fast move looks choppy.
What you get: Smooth or film-like.
Say: Animate my logo. Render at a frame rate of 60, not 24.

### Lottie

Instead of: a small animation file for my app
Meaning: An animation saved as light data.
Use it when: You want an animated icon in an app.
What you get: Sharp and tiny in any app.
Say: Export this as a Lottie file under 50 KB.

### Scroll-driven animation

Instead of: move when I scroll
Meaning: The scroll controls the move.
Use it when: A long page is boring.
What you get: People feel in control.
Say: Make a page that shows a phone. Make it a scroll-driven animation: the phone turns as I scroll down.

### Path animation

Instead of: follow this line
Meaning: A thing moves along a drawn line.
Use it when: It must not move straight.
What you get: Free, natural routes.
Say: Animate a paper plane. Use a path animation: the plane follows the curve and turns with it.

### Line drawing

Instead of: draw it like a pen
Meaning: A line appears as if drawn.
Use it when: You show a signature or a map route.
What you get: Handmade and calm.
Say: Reveal the signature with a line drawing effect in 1.2 seconds.

### Masked reveal

Instead of: show the text slowly
Meaning: Text slides up from behind an edge.
Use it when: Titles only fade in.
What you get: Clean, expensive titles.
Say: Animate my logo. Use a masked reveal for the title, line by line.

### Crossfade

Instead of: change it softly
Meaning: One fades out while the other fades in.
Use it when: A picture blinks when it changes.
What you get: No hard jump.
Say: Crossfade the two photos over 500 ms.

### Reduced motion

Instead of: it makes me dizzy
Meaning: A setting for people who dislike movement.
Use it when: Real people will use your app.
What you get: Nobody feels sick.
Say: Animate my logo. Respect reduced motion: replace every slide with a simple fade.

### GPU-accelerated

Instead of: it lags on my phone
Meaning: The graphics chip does the work.
Use it when: It’s smooth on a laptop but not on a phone.
What you get: Smooth on cheap phones.
Say: Keep it GPU-accelerated: animate only transform and opacity.
