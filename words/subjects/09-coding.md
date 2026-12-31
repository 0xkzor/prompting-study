# Coding

Fix and build without breaking it. 36 words.

## Start with these

### Reproduce

Instead of: it’s not working
Meaning: Making the same bug happen again, on purpose.
Use it when: You want proof that it understood the bug.
What you get: Claude sees the real problem and stops guessing.
Say: The total is wrong when I delete a bill. First reproduce the bug and tell me the exact steps. Don’t fix anything yet.

### Root cause

Instead of: just fix it
Meaning: The real reason behind a bug, not where it shows.
Use it when: The same bug keeps coming back.
What you get: It gets fixed once and doesn’t come back somewhere else.
Say: Find the root cause and explain it in 2 lines before you change any code.

### Minimal diff

Instead of: don’t change other things
Meaning: The smallest possible change to the code.
Use it when: Fixing one thing breaks another.
What you get: What already works stays untouched.
Say: The date shows the wrong day. Fix it with a minimal diff. Don’t rename or reformat anything else.

### Edge case

Instead of: what if someone does something strange
Meaning: A rare situation: zero, empty, very long, two at once.
Use it when: Before you give it to real people.
What you get: The app doesn’t break when real people use it.
Say: List 10 edge cases for this form, then test each one.

### Error handling

Instead of: it just crashes
Meaning: What the code does when something goes wrong.
Use it when: The app closes or freezes when something fails.
What you get: The user sees a clear message, and nothing is lost.
Say: Make a button that saves my bill. Add error handling to the save. Keep what I typed and show one plain sentence.

### Refactor

Instead of: the code is messy
Meaning: Cleaning the code without changing what it does.
Use it when: It works, but you are scared to touch it.
What you get: It’s easier to change later, and works the same today.
Say: Here is my app.js file. Refactor this file into smaller parts. The behaviour must not change.

### Unit test

Instead of: check if it works
Meaning: A small program that checks one piece of code.
Use it when: A sum must never be wrong.
What you get: You know in seconds if something broke.
Say: Write a unit test for the total: empty list, one item, and a refund.

### Regression

Instead of: it worked before
Meaning: Something old that breaks because of something new.
Use it when: You changed something that worked.
What you get: Claude checks the old features after every change.
Say: After the change, check for regressions in adding, editing and deleting.

### Debounce

Instead of: it runs too many times
Meaning: Waiting until someone stops typing before doing the work.
Use it when: It searches on every letter and gets slow.
What you get: Search feels smooth and doesn’t run on every letter.
Say: Make a search box for my list. Debounce the search box by 250 ms.

### Code review

Instead of: is this code good?
Meaning: A careful read to find problems before using it.
Use it when: You want a second look before you go live.
What you get: You hear about bugs and risks, not only praise.
Say: Here is my code. Do a code review. List real bugs first, with the line, then the risks.

## Finding and fixing

### Stack trace

Instead of: the red error text
Meaning: The list of steps before the crash.
Use it when: You have a long red error.
What you get: It points to the exact line.
Say: Here is the stack trace. Tell me which line in my code is the real cause.

### Breakpoint

Instead of: stop there and look
Meaning: A place where the code pauses.
Use it when: You don’t know why a number is wrong.
What you get: You see the values at that moment.
Say: My app crashes when I save a bill. Tell me where to put a breakpoint and which values to look at.

### Console log

Instead of: print it so I can see
Meaning: Writes values while the code runs.
Use it when: You want a fast check.
What you get: A quick look inside.
Say: My app crashes when I save a bill. Add a console log before and after the save, then remove them at the end.

### Race condition

Instead of: it only breaks sometimes
Meaning: Two things finish in the wrong order.
Use it when: It fails only sometimes.
What you get: Bugs that come and go are gone.
Say: My app crashes when I save a bill. Check for a race condition between saving and loading.

### Null check

Instead of: it says undefined
Meaning: Asks "is there anything here?" first.
Use it when: The error says null or undefined.
What you get: No crash on empty data.
Say: My app crashes when I save a bill. Add a null check where the bill may be missing, and show an empty state.

### Memory leak

Instead of: it gets slower and slower
Meaning: Memory that is never given back.
Use it when: The app slows down after an hour.
What you get: It stays fast all day.
Say: My app crashes when I save a bill. Look for a memory leak: timers and listeners that are never removed.

### Bottleneck

Instead of: find what is slow
Meaning: The one part that slows everything.
Use it when: Everything feels slow.
What you get: You fix what matters.
Say: My app crashes when I save a bill. Measure first, then fix only the biggest bottleneck.

### Bisect

Instead of: when did it break?
Meaning: Cut the history in half until you find it.
Use it when: It worked last week.
What you get: You find the bad change fast.
Say: Help me bisect the last 20 commits to find what broke it.

### Fallback

Instead of: what if that fails?
Meaning: A second plan when the first fails.
Use it when: You depend on another service.
What you get: People still get something.
Say: Show today’s gold price. Add a fallback: if the price service is down, show the last saved price.

### Off-by-one error

Instead of: one is missing
Meaning: Counting one too many or too few.
Use it when: The first or last item is missing.
What you get: Lists start and end correctly.
Say: My list skips a bill. Check for an off-by-one error in the page numbers.

### Hotfix

Instead of: fix it now, it’s live
Meaning: A small urgent fix.
Use it when: The live app is broken.
What you get: Real people can work again.
Say: Make a hotfix for the crash only. Nothing else.

### Type error

Instead of: it adds 10 and 5 and gets 105
Meaning: A number treated as text, or the reverse.
Use it when: Sums look like glued numbers.
What you get: Sums are right.
Say: My total is wrong. Find the type error: the amount is text, not a number.

### Rubber duck

Instead of: help me think
Meaning: Explain the code out loud, line by line.
Use it when: You have stared at it for an hour.
What you get: You often find it yourself.
Say: Be my rubber duck: ask me what each line should do, one at a time.

## Better code

### Function

Instead of: do this job again and again
Meaning: A named block that does one job.
Use it when: The same lines appear twice.
What you get: You write it once.
Say: Build a bill splitting app. Put the tax sum in one function called addTax.

### Component

Instead of: a part I can use again
Meaning: A piece of screen you reuse.
Use it when: The same thing is on many pages.
What you get: Change once, changed everywhere.
Say: Build a bill splitting app. Make the bill row a component used by all three pages.

### State

Instead of: remember what they picked
Meaning: What the app knows right now.
Use it when: The screen shows old data.
What you get: The screen always matches the truth.
Say: Build a bill splitting app. Keep all state in one place and draw the screen from it.

### Async

Instead of: don’t freeze while loading
Meaning: Work that runs while the app stays alive.
Use it when: The screen locks while loading.
What you get: The app never freezes.
Say: Build a bill splitting app. Load the photos async, and show the text first.

### Cache

Instead of: don’t load it every time
Meaning: A saved copy that is quick to reach.
Use it when: You ask for the same thing often.
What you get: Faster and cheaper.
Say: Build a bill splitting app. Cache the exchange rate for 1 hour.

### Pagination

Instead of: don’t load everything
Meaning: Loads a list in parts.
Use it when: The list has thousands of rows.
What you get: Long lists open fast.
Say: Build a bill splitting app. Add pagination: 30 bills at a time.

### Single responsibility

Instead of: this file does everything
Meaning: One part does one job.
Use it when: One file has 2,000 lines.
What you get: Easy to read and change.
Say: Split this by single responsibility: one file for sums, one for saving, one for the screen.

### DRY

Instead of: the same code is everywhere
Meaning: Don’t repeat yourself.
Use it when: You fix a bug in one place and it stays in another.
What you get: One fix is enough.
Say: Make it DRY, but only where the code really means the same thing.

### Naming

Instead of: I don’t understand this code
Meaning: Names that say what a thing is.
Use it when: Names mean nothing.
What you get: The code explains itself.
Say: Improve the naming. No x, data2 or temp.

### Type safety

Instead of: catch mistakes earlier
Meaning: The tool checks what kind each value is.
Use it when: The project is growing.
What you get: Many bugs never happen.
Say: Build a bill splitting app. Add type safety with TypeScript, strict mode.

### Pseudocode

Instead of: explain the logic first
Meaning: The plan in plain words, not code.
Use it when: The logic is tricky.
What you get: You agree before anything is built.
Say: Build a bill splitting app. Write pseudocode first and wait for my yes.

### Boilerplate

Instead of: set up the basic files
Meaning: The starting files every project needs.
Use it when: You begin a new project.
What you get: You start in minutes.
Say: Give me only the boilerplate: folders, settings and one empty page.

### Technical debt

Instead of: we did it quickly
Meaning: Shortcuts you must pay for later.
Use it when: New features take longer and longer.
What you get: You know what to clean first.
Say: List the technical debt in this project, worst first.
