# T03. API keys and secrets

Tools: get the job done

## The idea

An API key is a password that lets your app use a paid service, like an AI model or a payment service. You keep keys out of your code, in a hidden file called dot env, and you never put that file on GitHub.

## Picture it

A key to the shop's till. You don't tape it to the front door.

## Good to know

- Put keys in a dot env file on your computer.
- Add dot env to dot gitignore, so Git never sends it up.
- The hosting site has its own safe box for keys when the app is live.
- If a key leaks, cancel it at once and make a new one. Never paste a key into a chat.

## A real example

Your app reads the AI key from dot env on your computer, and from the host's secret box when it is live. The key is never in the code people can see.

## What people get wrong

People paste the key straight into the code, push it, and a robot finds it within minutes.

## Check questions

1. Ask: Where do API keys go, instead of in the code?
   Answer: In a hidden dot env file and the host's secret box, never in the code.
2. Ask: What do you do if a key leaks?
   Answer: Cancel it at once and make a new one.

## Next

T04. Hosting: Vercel and Netlify
