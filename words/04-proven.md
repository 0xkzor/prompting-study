# Prompt words that are proven to help

These have the best support: official guides from the companies that make the models, tests by researchers, or long use by engineers for checking work. Learn these first.

## 1. Goal, limits, checks, example

Instead of: write a good prompt.
Meaning: The four parts of a strong request. Clear instructions are the first advice in the official guides.
Say: Goal: a calmer home screen. Limits: keep the wheel. Check: a new user finds Add in three seconds. Example: this screenshot.

## 2. Few shot

Instead of: do it like this.
Meaning: Give one to three examples. One of the best supported ways to control format and style.
Say: Here are two examples I love. Write eight more in the same way.

## 3. Context

Instead of: you don’t know my shop.
Meaning: The facts the AI can’t guess.
Say: Context: small tea shop in Kannur, two workers, busy from four to seven.

## 4. Delimiters

Instead of: don’t mix my text with my order.
Meaning: Marks around each part of a long message. Recommended by Claude’s makers for complex prompts.
Say: The letter is between the lines. My question is below them.

## 5. Positive instruction

Instead of: don’t write like that.
Meaning: Say what to do and not only what to avoid.
Say: Write two short paragraphs in plain words.

## 6. Ground it in the source

Instead of: don’t make things up.
Meaning: Answer only from the file and show the line.
Say: Answer only from this file, and quote the line for each fact.

## 7. Permission to not know

Instead of: don’t guess.
Meaning: Lets the AI say, I don’t know.
Say: If it’s not in the file, say you don’t know.

## 8. Restate the goal

Instead of: do you understand me.
Meaning: It says your aim back before it starts.
Say: Say in your own words what I want, and list what you’re guessing. Then wait.

## 9. Verification

Instead of: are you sure.
Meaning: A check that can fail, and not a promise.
Say: Run it, show me the output, and list what you didn’t test.

## 10. Acceptance criteria

Instead of: make sure it’s good.
Meaning: A short list that must be true at the end.
Say: It’s done when a new bill shows after a reload and the total is right.

## 11. Root cause

Instead of: it’s still broken.
Meaning: Find why it happens before changing anything.
Say: Find the root cause, explain it in two lines, and then make the smallest fix.

## 12. Regression test

Instead of: it broke again.
Meaning: A test that catches this bug if it ever comes back.
Say: Write a test that fails now, then fix it.

## 13. Scope

Instead of: don’t touch other things.
Meaning: What’s in the job and what isn’t.
Say: Scope: only the header. Leave all other files as they are.

## 14. Fresh reviewer

Instead of: check your work.
Meaning: A new chat or agent that didn’t build it does the review.
Say: Use a fresh agent to review this against the list. It mustn’t see your reasons.

## 15. Baseline

Instead of: is it better now.
Meaning: Measure before you change anything.
Say: Measure the load time first. That’s our baseline.

## 16. Effort level

Instead of: think harder.
Meaning: How much the model thinks. Raise it for hard jobs.
Say: Use high effort for the plan and low effort for the renaming.

## What was tested and did not help

- Offering the AI a tip, or threatening it: no effect you can rely on. Tested by Wharton’s Generative AI Labs in 2025.
- Saying, you are a world class expert: it did not reliably make facts more correct. It can still change the style. Tested by the same lab.
- Think step by step: helps older models. Gives little on thinking models, which already do it.

## Be honest about the pro words

Words like global illumination or coyote time clearly get closer to what you want, because they name one exact thing. But I know of no big controlled test that measured this. So always compare the result with and without the word.
