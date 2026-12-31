# U16. RAG: answer from your files

Use AI well, part C: Agents, tools and skills

## The idea

RAG means retrieval augmented generation. First the system searches your documents for the right pieces. Then it gives those pieces to the model with your question. The model answers from them.

## Picture it

An open book exam with a friend who finds the right page for you.

## Good to know

- Files are cut into chunks.
- Chunks are often found by meaning, using embeddings.
- If the right chunk isn’t found, the answer will be weak.
- Ask for the source so you can check.

## A real example

A project holding this course can search it and answer from the lesson, not from memory.

## What people get wrong

People blame the model when the search brought the wrong page.

## Check questions

1. Ask: What are the two steps of RAG?
   Answer: Find the right pieces, then answer from them.
2. Ask: Why ask for the source?
   Answer: So you can check it.

## Next

U17. Memory in AI
