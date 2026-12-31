# T04. Hosting: Vercel and Netlify

Tools: get the job done

## The idea

Hosting puts your files on a computer that is always on, so anyone can open your site. Vercel and Netlify do this free for small sites. You connect your GitHub repo once, and each time you push, they put the new version live. Putting it live is called deploy.

## Picture it

Your laptop is your house. Hosting is a shop on the main road that never closes.

## Good to know

- A static site is just files: cheap and fast.
- A serverless function is small code that runs only when called, good for a secret step.
- Connect the repo once, then every push deploys.
- They give you the lock, HTTPS, for free.

## A real example

A page for your spice shop is a static site on Netlify. A step that must use a secret key runs as a serverless function, so the key stays hidden.

## What people get wrong

People rent a big server for the whole month for a page that needs none.

## Check questions

1. Ask: What does deploy mean?
   Answer: Put the new version live.
2. Ask: What is a serverless function for?
   Answer: A small piece of code that runs only when called, often to use a secret safely.

## Next

T05. Cloudflare
