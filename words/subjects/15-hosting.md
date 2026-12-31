# Hosting

Put it online, step by step. 36 words.

## Step by step

### Static site

Instead of: put my page online
Meaning: A website made only of files. It needs no program running behind it.
Use it when: Your app is only pages, with no login or shared data.
What you get: The cheapest, fastest and safest way to go online.
Say: Can this app run as a static site? If not, tell me exactly which part needs more.
Steps:
1. Put your finished files in one folder called `public`
2. Ask: do people share data, or is there a secret key?
3. If both are no, a static site is enough.

### Server

Instead of: keep it running all day
Meaning: A computer that is always on and answers requests.
Use it when: Something must run when your computer is off.
What you get: Programs like bots keep working when your laptop is off.
Say: Does my bot need a server? Compare the cheapest options and what I must look after.
Steps:
1. Websites often don’t need your own server. Bots do.
2. Rent a small one, called a VPS.
3. Connect with `ssh root@YOUR-IP`
4. Ask Claude to make the bot restart by itself after a crash.

### Deploy

Instead of: make it live
Meaning: Sending your files to the place that shows them to the world.
Use it when: You are ready for other people to use it.
What you get: You get a real link that anyone can open.
Say: Deploy the public folder to Cloudflare Workers as static files. Show me each step first.
Steps:
1. Make a free Cloudflare account.
2. Make a file `wrangler.jsonc` with this: `{ "name": "my-site", "compatibility_date": "2026-12-27", "assets": { "directory": "./public" } }`
3. Run `npx wrangler login`
4. Run `npx wrangler deploy`
5. It prints your live link.

### Continuous deployment

Instead of: update the site when I push
Meaning: Every push to GitHub goes live by itself.
Use it when: You are tired of uploading by hand.
What you get: You save your work and the site is updated.
Say: Set up continuous deployment from my GitHub repo to Cloudflare.
Steps:
1. In Cloudflare open Workers & Pages.
2. Press Create application, then GitHub.
3. Choose your repo, then Save and Deploy.
4. From now on, each push to main goes live.

### Preview

Instead of: let me see before it’s live
Meaning: A private test link for a version that isn’t live yet.
Use it when: You want to check a change on a real link first.
What you get: You check on a real phone before everyone sees it.
Say: Give me a preview link for this branch. Don’t touch the live site.
Steps:
1. Push your branch to GitHub.
2. Open the build in Cloudflare and copy its preview link.
3. Test it on your phone.
4. Merge only when it’s good.

### Custom domain

Instead of: use my own name
Meaning: Your own web address, like yourshop.in.
Use it when: You want yourname.com and not a long link.
What you get: People trust it and remember it.
Say: Connect my custom domain to this site and tell me what to click.
Steps:
1. Buy the name, and add it to your Cloudflare account.
2. Open your Worker, then Settings, then Domains & Routes.
3. Add your domain and wait a few minutes.

### DNS

Instead of: the domain doesn’t open
Meaning: The phone book of the internet. It turns a name into an address.
Use it when: Your name is bought but the site doesn’t open.
What you get: The name leads to the right site and the right email.
Say: My domain isn’t opening. Check these DNS records and tell me what is wrong.
Steps:
1. Find Nameservers where you bought the domain.
2. Change them to the two that Cloudflare gives you.
3. Wait. It can take a few hours.
4. Don’t delete the MX records. They are your email.

### Environment variable

Instead of: where do I put the key?
Meaning: A setting kept outside the code, like a key or an address.
Use it when: A key or password sits inside your code.
What you get: The key works, and nobody can read it in your files.
Say: Move this key to an environment variable and show me what to set on Cloudflare.
Steps:
1. On your computer, keep it in a file called `.env`
2. Check that `.env` is in `.gitignore`
3. For Cloudflare run `npx wrangler secret put MY_KEY`, then paste it there.

### Live logs

Instead of: it broke and I don’t know why
Meaning: The messages your program writes while it runs.
Use it when: It works for you but not when it’s online.
What you get: You see the real error, not only "something went wrong".
Say: Read these live logs and tell me the first real error, in plain words.
Steps:
1. Run `npx wrangler tail`
2. Open your site and do the thing that fails.
3. Copy the red lines and give them to Claude.
4. Remove any keys first.

### Rollback

Instead of: put the old one back
Meaning: Going back to the last version that worked.
Use it when: The new version broke for real people.
What you get: The site is fixed in one minute. You look for the bug later.
Say: Rollback to the last working version first. Then find the bug.
Steps:
1. Run `npx wrangler rollback`
2. Or open Deployments in Cloudflare and choose an older version.
3. Open the site and check.
4. Fix the bug on a branch.

## Places to run it

### Free tier

Instead of: can I host it for free?
Meaning: What you get without paying.
Use it when: You are just starting.
What you get: You start at zero cost.
Say: Compare the free tier of 3 hosts for my app, and what happens when I pass the limit.

### Serverless

Instead of: I don’t want to look after a server
Meaning: Code that runs only when someone calls it.
Use it when: It runs only now and then.
What you get: You pay for use, with nothing to maintain.
Say: Can this part be serverless? Tell me the time and size limits.

### VPS

Instead of: my own small computer online
Meaning: A rented computer you control.
Use it when: Something must run all day.
What you get: Full control, always on.
Say: Do I need a VPS for this bot? Give the size, monthly cost and weekly care.

### Container

Instead of: it works only on my laptop
Meaning: Your app packed with all it needs.
Use it when: It works for you but not on the server.
What you get: It runs the same everywhere.
Say: Put this app in a container and explain each line of the Dockerfile.

### CDN

Instead of: it’s slow in other countries
Meaning: Copies of your files near your visitors.
Use it when: Visitors are far away.
What you get: Fast for everyone.
Say: Is my site already on a CDN? Check, and tell me what isn’t cached.

### Edge function

Instead of: run it close to them
Meaning: Small code running near the visitor.
Use it when: A small job runs on every visit.
What you get: Quick answers.
Say: Move the country check to an edge function.

### Region

Instead of: where is my server?
Meaning: The city where the server sits.
Use it when: You create a server or a database.
What you get: Shorter waiting.
Say: Which region is closest to Kerala for this database and app?

### Object storage

Instead of: where do the photos go?
Meaning: A big box for files.
Use it when: People upload files.
What you get: Cheap room for photos and videos.
Say: Save user photos in object storage, not in the database.

### Subdomain

Instead of: app.mysite.com
Meaning: A name in front of your domain.
Use it when: You have a site and an app.
What you get: One domain, many parts.
Say: Put the app on the subdomain app.mysite.com and keep the main page as it is.

### Nameserver

Instead of: move my domain to Cloudflare
Meaning: Who is in charge of your domain’s records.
Use it when: You move a domain.
What you get: You manage it in one place.
Say: Tell me how to change the nameservers to Cloudflare without losing my email.

### Build command

Instead of: what do I type in that box?
Meaning: The command that makes the final files.
Use it when: The host asks for them.
What you get: The host builds it correctly.
Say: What build command and output folder should I enter for this project?

### Staging site

Instead of: a copy to test
Meaning: A private copy of the live site.
Use it when: Real people use the live one.
What you get: You test without risk.
Say: Set up a staging site with its own database and fake data.

### Port

Instead of: it says port in use
Meaning: A numbered door on a computer.
Use it when: Your app won’t start.
What you get: Two apps don’t fight for one door.
Say: Port 3000 is busy. Find what uses it, and tell me before you stop it.

## Keep it alive

### Uptime

Instead of: is the site up?
Meaning: How much of the time it works.
Use it when: People depend on your site.
What you get: You know if you can trust it.
Say: My app is live. Watch the uptime every 5 minutes and message me if it’s down.

### Health check

Instead of: check if it’s okay
Meaning: A small page that says "I’m fine".
Use it when: You run a server.
What you get: Trouble is found by a robot, not a customer.
Say: My app is live. Add a health check at /health that also tests the database.

### SSL certificate

Instead of: it says not secure
Meaning: What gives you https and the lock.
Use it when: You see a warning before the page.
What you get: Data travels safely.
Say: My app is live. Why does the browser say "not secure"? Check the SSL certificate and redirects.

### Redirect

Instead of: send the old link to the new one
Meaning: Moves visitors from one link to another.
Use it when: You changed a link.
What you get: Old links still work.
Say: My app is live. Add a permanent redirect from /shop to /store.

### Downtime

Instead of: don’t close the site while updating
Meaning: Time when the site doesn’t work.
Use it when: People use it all day.
What you get: People never notice an update.
Say: My app is live. Update it with zero downtime. Explain how.

### Traffic spike

Instead of: many people came at once
Meaning: A sudden rush of visitors.
Use it when: You are about to post or advertise.
What you get: It stays up on the big day.
Say: My app is live. What breaks first in a traffic spike of 5,000 people? Fix that part.

### Scaling

Instead of: make it take more users
Meaning: Giving the app more power or more copies.
Use it when: You are growing.
What you get: It grows with you.
Say: My app is live. Plan the scaling in 3 steps: 100, 1,000 and 10,000 users. Keep it cheap.

### Load balancer

Instead of: share the work
Meaning: Spreads visitors over many servers.
Use it when: One server is always full.
What you get: One server failing isn’t the end.
Say: My app is live. Do I need a load balancer yet? Be honest.

### Cache purge

Instead of: I still see the old page
Meaning: Clears saved copies.
Use it when: You updated, but it still looks old.
What you get: Everyone sees the new version.
Say: My app is live. Do a cache purge for only the files I changed.

### Error page

Instead of: it shows an ugly error
Meaning: What people see when it breaks.
Use it when: The host shows its own error.
What you get: People stay calm and come back.
Say: My app is live. Make a kind error page that says what to do, with no technical text.

### Spending limit

Instead of: I don’t want a big bill
Meaning: A cap on what you can be charged.
Use it when: A service charges by use.
What you get: No shock at the end of the month.
Say: My app is live. Tell me how to set a spending limit and an alert at half of it.

### Production

Instead of: the real one
Meaning: The version real people use.
Use it when: You have more than one version.
What you get: You know which one you are touching.
Say: My app is live. Never touch production without asking me first.

### Runbook

Instead of: what do I do when it breaks?
Meaning: Steps to follow in trouble.
Use it when: You run it alone.
What you get: You stay calm at 2 AM.
Say: My app is live. Write a one page runbook: site down, database full, key leaked.
