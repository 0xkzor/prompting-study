# App design

Clean screens that are easy to use. 36 words.

## Start with these

### Visual hierarchy

Instead of: I don’t know where to look
Meaning: Making the most important thing the biggest and strongest.
Use it when: Everything on the screen shouts at once.
What you get: People see the main thing in one second.
Say: Fix the visual hierarchy: one main number, everything else smaller and quieter.

### White space

Instead of: it’s too crowded
Meaning: Empty room around things.
Use it when: The screen makes you tired.
What you get: The same content feels calm and expensive.
Say: Double the white space between sections and remove the lines between rows.

### Hit area

Instead of: it’s hard to tap
Meaning: The invisible zone around a button that still counts as a tap.
Use it when: People tap and miss.
What you get: Small icons get easy to press, and still look small.
Say: Give every icon a hit area of at least 44 by 44 pixels.

### Bottom sheet

Instead of: the thing that slides up from below
Meaning: A panel that slides up over the screen.
Use it when: A small job doesn’t need a full new page.
What you get: People do a small job without leaving the page.
Say: Let me edit a bill. Open the edit form in a bottom sheet. Drag down to close it.

### Thumb zone

Instead of: I can’t reach the button
Meaning: The part of the screen your thumb reaches easily.
Use it when: The main button is hard to reach with one hand.
What you get: The app works with one hand.
Say: Move the main action into the thumb zone, bottom right.

### Empty state

Instead of: the page is blank
Meaning: What a screen shows before there is any data.
Use it when: A new user opens the app and sees nothing.
What you get: A new user knows what to do first.
Say: Make the page for my bills. Design the empty state: one short line and one button. No sample data.

### Skeleton screen

Instead of: it looks stuck while loading
Meaning: Grey shapes where the content will appear.
Use it when: People wait and think it’s stuck.
What you get: Waiting feels shorter, and nothing jumps around.
Say: Load my bills when the page opens. Show a skeleton screen while the list loads, not a spinner.

### Micro-interaction

Instead of: make the button feel good
Meaning: A tiny answer to a tap, like a small press or a tick.
Use it when: People don’t know if their tap worked.
What you get: People feel that the app heard them.
Say: Make the Save button. Add a micro-interaction to Save: it presses in, then shows a tick for one second.

### Contrast ratio

Instead of: I can’t read the grey text
Meaning: How different the text is from what’s behind it, as a number.
Use it when: Text is too light to read in the sun.
What you get: Everyone can read it, even in the sun.
Say: Check every text colour. The contrast ratio must be at least 4.5 to 1.

### Design tokens

Instead of: keep the same style everywhere
Meaning: Named values for colours, sizes and spaces.
Use it when: Each screen looks a little different.
What you get: Change one value and the whole app changes with it.
Say: Move all colours and sizes into design tokens. No loose values in the code.

## Layout and type

### Grid

Instead of: line things up
Meaning: Columns that everything sits on.
Use it when: Things don’t line up.
What you get: It looks tidy without effort.
Say: Make the home screen of my app. Use a 4 column grid with 24 px at the sides.

### Spacing scale

Instead of: the gaps are uneven
Meaning: A fixed set of gap sizes.
Use it when: Every gap is a different size.
What you get: Everything has the same rhythm.
Say: Use a spacing scale of 4, 8, 16, 24 and 40. No other gaps.

### Alignment

Instead of: it looks messy
Meaning: Edges that share one line.
Use it when: The eye jumps around.
What you get: Calm and easy to scan.
Say: Fix the alignment: everything starts on the same left edge.

### Type scale

Instead of: the text sizes are random
Meaning: A fixed set of text sizes.
Use it when: There are too many text sizes.
What you get: Clear big, normal and small.
Say: Use a type scale with only 4 sizes: 30, 20, 16 and 14.

### Line height

Instead of: the lines are too close
Meaning: Space between lines of text.
Use it when: Text looks squeezed.
What you get: Reading feels easy.
Say: Set line height to 1.5 for paragraphs and 1.15 for headings.

### Font pairing

Instead of: a nice font
Meaning: Two fonts that suit each other.
Use it when: The app looks like every other app.
What you get: It has a character.
Say: Make the home screen of my app. Suggest a font pairing: one calm font for reading, one with character for titles.

### Progressive disclosure

Instead of: hide the extra things
Meaning: Show little first, more when asked.
Use it when: There are too many options at once.
What you get: Simple for new people, full for others.
Say: Make a settings page. Use progressive disclosure: show 3 settings, the rest behind "More".

### Visual weight

Instead of: the button isn’t strong enough
Meaning: How much a thing pulls the eye.
Use it when: Two buttons look equally important.
What you get: The right thing gets noticed.
Say: Give Save more visual weight than Cancel.

### Proximity

Instead of: I can’t tell what belongs together
Meaning: Close things look related.
Use it when: Labels float between fields.
What you get: Groups without boxes.
Say: Use proximity: put the label 6 px from its field and 24 px from the next.

### Consistency

Instead of: every page is different
Meaning: The same thing looks and works the same.
Use it when: The app feels made by five people.
What you get: People learn it once.
Say: Check consistency: list every button style we use, then cut it to two.

### Dark mode

Instead of: make it black
Meaning: A second set of colours for night.
Use it when: People use it at night.
What you get: Easy on the eyes.
Say: Design a dark mode with near-black, not pure black, and softer colours.

### Above the fold

Instead of: what do they see first?
Meaning: What shows before scrolling.
Use it when: People miss the main thing.
What you get: The main thing is seen by everyone.
Say: Put the total and the main button above the fold on a small phone.

### Focal point

Instead of: make this the main thing
Meaning: The one place the eye goes first.
Use it when: Nothing stands out.
What you get: People know what the screen is for.
Say: Make the home screen of my app. Give the screen one focal point: today’s total.

## Use and flow

### User flow

Instead of: what happens after they tap?
Meaning: The path from start to finish.
Use it when: You haven’t built it yet.
What you get: No dead ends.
Say: Make an app to note my expenses. Draw the user flow for adding a bill, in the fewest taps.

### Wireframe

Instead of: a rough sketch first
Meaning: A plain layout with no colours.
Use it when: You keep redoing finished screens.
What you get: You fix the plan before the look.
Say: Make an app to note my expenses. Give me a wireframe first. Grey boxes only.

### Prototype

Instead of: let me try it
Meaning: A clickable version that isn’t finished.
Use it when: You want to test an idea.
What you get: You learn before you build.
Say: Build a prototype of 3 screens I can tap through.

### Onboarding

Instead of: teach new people
Meaning: The first minutes in the app.
Use it when: New people close the app.
What you get: New people don’t get lost.
Say: Make the onboarding one short animation and one question.

### Affordance

Instead of: I didn’t know I could tap it
Meaning: A look that shows how to use it.
Use it when: People don’t find buttons.
What you get: People tap without being told.
Say: Improve the affordance: things you can tap should look like you can tap them.

### Feedback

Instead of: did it work?
Meaning: The app answers every action.
Use it when: People tap twice.
What you get: People trust it.
Say: Give feedback within 100 ms for every tap.

### Undo

Instead of: I pressed it by mistake
Meaning: A way to take back the last step.
Use it when: A mistake costs too much.
What you get: People are not afraid.
Say: Add undo for 5 seconds after a delete. No "Are you sure?" box.

### Default

Instead of: what if they choose nothing?
Meaning: The choice already made for you.
Use it when: The form asks too much.
What you get: Less work for most people.
Say: Pick a good default for each choice and tell me why.

### Toast

Instead of: a small message at the bottom
Meaning: A short note that goes away alone.
Use it when: You need a small "done" message.
What you get: It tells without stopping you.
Say: Show a toast after saving: "Saved", with Undo.

### Modal

Instead of: a box in the middle
Meaning: A box you must answer first.
Use it when: The action can’t be undone.
What you get: Full attention for serious things.
Say: Use a modal only before deleting the whole account.

### Navigation

Instead of: I can’t find the page
Meaning: How people move between pages.
Use it when: People get lost.
What you get: Everything is one or two taps away.
Say: Simplify the navigation to 3 tabs and one main button.

### Microcopy

Instead of: better words on the buttons
Meaning: The tiny words in an app.
Use it when: Buttons say OK and Submit.
What you get: People know what will happen.
Say: Rewrite the microcopy. Buttons say what they do: "Save bill", not "Submit".

### Cognitive load

Instead of: it’s too much to think about
Meaning: How much thinking a screen needs.
Use it when: People stop halfway.
What you get: It feels light.
Say: Lower the cognitive load: one question on each screen.
