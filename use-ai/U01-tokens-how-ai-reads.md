# U01. Tokens: how AI reads

Use AI well, part A: How it works

## The idea

AI doesn’t read letters or whole words. It reads tokens, which are pieces of text. A common word may be one token. A rare word may be split into several. In English one token is about four letters, or three quarters of a word.

## Picture it

Think of Lego bricks. Common shapes come as one big brick. Strange shapes are built from small ones.

## Good to know

- One thousand tokens is about seven hundred and fifty English words.
- Malayalam and Hindi often use more tokens for the same meaning.
- You pay for tokens in and tokens out when you use an API.
- Because it sees pieces and not letters, spelling and counting letters can trip it.

## A real example

If you ask how many letters are in a long word, a model may slip, because it never saw the letters one by one.

## What people get wrong

People think a token is a word. It’s usually a bit smaller than a word.

## Check questions

1. Ask: About how many words is one thousand tokens in English?
   Answer: About seven hundred and fifty.
2. Ask: Why can counting letters be hard for AI?
   Answer: It sees tokens, not single letters.

## Next

U02. Context window: the AI’s desk
