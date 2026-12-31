# U04. Randomness: why answers change

Use AI well, part A: How it works

## The idea

Ask the same thing twice and you may get different words. The model has a list of likely next tokens and picks from them with some chance. A setting called temperature controls this. Low is steady. High is more surprising.

## Picture it

Rolling a dice that is loaded toward the good answers.

## Good to know

- Low temperature for facts and code.
- Higher for ideas and stories.
- Some newer models don’t let you set it.
- If you need the same result every time, use normal code for that step.

## A real example

Ask for a shop name ten times and you get many ideas. That’s useful. Ask for a tax sum ten times and you want one answer, so use code.

## What people get wrong

People think different answers mean it’s broken. It’s built that way.

## Check questions

1. Ask: What does temperature change?
   Answer: How random the choice of next token is.
2. Ask: What should you use when the result must never change?
   Answer: Normal code.

## Next

U05. Pick the model by the job
