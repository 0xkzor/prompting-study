# Safety

Lock it properly, step by step. 36 words.

## Step by step

### Two-factor

Instead of: someone may enter my account
Meaning: A second check after your password, like a code on your phone.
Use it when: Before you put anything online.
What you get: A stolen password alone is not enough.
Say: List every account this project depends on and where to turn on two-factor for each.
Steps:
1. Start with your email. It can reset everything else.
2. Then GitHub, Cloudflare and Supabase.
3. Use an app for the codes, and save the backup codes on paper.

### Secret key

Instead of: is this key safe to share?
Meaning: A password for programs. Whoever has it can act as you.
Use it when: Before you share your code with anyone.
What you get: You know which keys must never be seen.
Say: Search the whole project for any secret key in the code. List the places, but don’t print the keys.
Steps:
1. Never paste a key in a chat, a photo or a public page.
2. Keep it in `.env` or in your host’s secrets.
3. Search your code for `secret` and `key` before each push.

### Authentication

Instead of: who is this person?
Meaning: Checking who someone is, with a password or a sign-in link.
Use it when: People need their own account.
What you get: Everyone gets their own account.
Say: My app works, but everyone sees the same page. Add authentication with Google sign-in. Don’t build your own password system.
Steps:
1. In Supabase open Authentication.
2. Turn on one way to sign in, like Google or email.
3. Add the sign-in button to your app.
4. Test it with two different accounts.

### Authorization

Instead of: what is he allowed to see?
Meaning: Deciding what a signed-in person may do.
Use it when: Some people may do more than others.
What you get: A member can’t open the owner’s page.
Say: My app has owners, staff and members. List every action and which role is allowed. Check authorization on the server, not only in the app.
Steps:
1. Write the roles, like owner, staff and member.
2. For each action, write who may do it.
3. Hiding a button is not enough. The server must say no too.

### Row level security

Instead of: others can see my data
Meaning: Rules in the database that decide who can see each row.
Use it when: More than one person’s data is in one table.
What you get: Even if someone skips your app, they only get their own rows.
Say: My app saves bills for many families. Turn on row level security for every table, and write rules so people see only their own rows.
Steps:
1. Run `alter table bills enable row level security;`
2. Add a rule: `create policy "own rows" on bills for all using ((select auth.uid()) = user_id);`
3. Sign in as a second person. You must see nothing.

### Input validation

Instead of: people type wrong things
Meaning: Checking everything someone types before you use it.
Use it when: Anyone can type anything in your form.
What you get: Bad or strange data never gets in.
Say: Make a form for new members. Add input validation on the server for every field: type, length and range.
Steps:
1. Write the limits for each field.
2. Try letters in a number, 5000 letters, and nothing at all.
3. The app should say what is wrong and keep what was typed.

### XSS

Instead of: can someone hack it by typing code?
Meaning: An attack where typed text runs as code on another person’s screen.
Use it when: Your app shows words that other people typed.
What you get: A name stays a name, and can never become a program.
Say: My app has comments. Check every place that shows user text for XSS and fix it.
Steps:
1. Type this as a name: `<img src=x onerror=alert(1)>`
2. Save it and open that page.
3. You must see it as plain text. If a box pops up, it’s not safe.

### Key rotation

Instead of: I shared my key by mistake
Meaning: Replacing an old key with a new one.
Use it when: A key went into a chat, a photo or GitHub.
What you get: The leaked key stops working, so nobody can use it.
Say: I leaked a key. Give me the key rotation steps in order, so the app doesn’t stop.
Steps:
1. Make a new key first.
2. Put the new one in your app or host.
3. Check that everything works.
4. Delete the old key. If someone is using it now, delete it first.

### Dependency audit

Instead of: is this package safe?
Meaning: Checking the code you borrowed from others for known holes.
Use it when: You added packages you didn’t check.
What you get: You learn about a problem before someone uses it.
Say: Do a dependency audit. Tell me what is serious, and remove packages we don’t use.
Steps:
1. Run `npm audit`
2. Ask Claude which warnings really touch your app.
3. Update one at a time, and test after each.

### Least privilege

Instead of: should I give full access?
Meaning: Giving only the access that is needed, and nothing more.
Use it when: You give someone, or an AI, access.
What you get: If something goes wrong, the damage is small.
Say: Apply least privilege: list what each key and person can do, and what we can take away.
Steps:
1. Look at each key and ask what it needs.
2. A bot that only reads must not be able to write.
3. Remove people who left.

## Attacks to know

### SQL injection

Instead of: can he break my database by typing?
Meaning: Typed text that turns into a command.
Use it when: You build queries from what people type.
What you get: Your data can’t be stolen that way.
Say: My app has a login and a form. Check every query for SQL injection and use parameters.

### CSRF

Instead of: another site used my login
Meaning: A bad page makes your browser act for you.
Use it when: Your app uses cookies to log in.
What you get: Only your own pages can send.
Say: My app has a login and a form. Is this form safe from CSRF? Show me what protects it.

### Phishing

Instead of: is this email real?
Meaning: A fake message that steals logins.
Use it when: You get a strange email or link.
What you get: You don’t give your password away.
Say: Check this message for phishing. List every warning sign.

### Brute force

Instead of: he can try passwords all day
Meaning: Trying many passwords quickly.
Use it when: You have a login page.
What you get: Guessing stops working.
Say: My app has a login and a form. Add brute force protection: slow down after 5 wrong tries.

### Session hijacking

Instead of: someone used my open login
Meaning: Stealing the "I’m logged in" ticket.
Use it when: People stay logged in.
What you get: A stolen ticket is useless.
Say: My app has a login and a form. How do we prevent session hijacking here? Check the cookie settings.

### Social engineering

Instead of: he called and asked for the code
Meaning: Tricking people, not computers.
Use it when: You have staff.
What you get: You notice the trick.
Say: List 6 social engineering tricks used on small shops, and one answer for each.

### Malware

Instead of: is this file safe?
Meaning: Software made to harm.
Use it when: You got a file you didn’t ask for.
What you get: You don’t open the wrong file.
Say: How can I check this file for malware before I open it?

### Data breach

Instead of: our data leaked
Meaning: Private data gets out.
Use it when: You think data got out.
What you get: You act in the right order.
Say: We may have a data breach. Give me the first 10 steps, in order.

### Vulnerability

Instead of: is there a hole?
Meaning: A weak point someone could use.
Use it when: Before real people use it.
What you get: You close it first.
Say: My app has a login and a form. Look for vulnerabilities in my own app. Sort them by danger and show the fix.

### Credential stuffing

Instead of: they used my old password
Meaning: Trying leaked passwords on other sites.
Use it when: People reuse passwords.
What you get: One leak doesn’t open everything.
Say: My app has a login and a form. Explain credential stuffing and how my login should stop it.

### Supply chain attack

Instead of: the package was hacked
Meaning: Bad code inside something you installed.
Use it when: You use many packages.
What you get: You notice strange updates.
Say: My app has a login and a form. How do I lower the risk of a supply chain attack in this project?

### Open redirect

Instead of: my link opens a bad site
Meaning: Your link sends people to someone else’s site.
Use it when: Your links carry a "next" address.
What you get: Your name can’t be used in scams.
Say: My app has a login and a form. Check for an open redirect in the login link.

### IDOR

Instead of: I changed the number and saw his bill
Meaning: Seeing others’ data by changing an ID in the link.
Use it when: Links contain IDs.
What you get: Links show only what’s yours.
Say: My app has a login and a form. Test my app for IDOR: open bill 101 as another user.

## Good protection

### Password hashing

Instead of: don’t save the real password
Meaning: Turns a password into a code that can’t be turned back.
Use it when: You store passwords yourself.
What you get: A leak doesn’t show passwords.
Say: My app is ready to go live. Check that password hashing uses Argon2 or bcrypt, never plain text.

### Encryption

Instead of: make it unreadable
Meaning: Locks data so only a key opens it.
Use it when: You keep private data.
What you get: Stolen data is useless.
Say: My app is ready to go live. Which data here needs encryption while saved, and while sent?

### Passkey

Instead of: log in without a password
Meaning: Your phone’s fingerprint or face as a login.
Use it when: People forget passwords.
What you get: Nothing to steal or forget.
Say: My app is ready to go live. Add passkey login, with email as backup.

### OAuth scope

Instead of: why does it want everything?
Meaning: What an app may do in your account.
Use it when: You add "Sign in with Google".
What you get: Apps get only what they need.
Say: My app is ready to go live. List the OAuth scopes we ask for and remove what we don’t need.

### Session timeout

Instead of: he left it open
Meaning: Logs out after quiet time.
Use it when: People use shared computers.
What you get: A lost phone does less harm.
Say: My app is ready to go live. Set a session timeout of 30 minutes on shared computers.

### CORS

Instead of: it says blocked by CORS
Meaning: Which websites may call your server.
Use it when: The browser shows a CORS error.
What you get: Only your own site gets in.
Say: My app is ready to go live. Fix this CORS error by allowing only my domain, not everyone.

### Security headers

Instead of: make the browser safer
Meaning: Small rules your site gives the browser.
Use it when: You are about to go live.
What you get: Many tricks stop working.
Say: My app is ready to go live. Add security headers and explain each in one line.

### Content Security Policy

Instead of: only run my own code
Meaning: A list of places code may come from.
Use it when: Your page loads outside scripts.
What you get: Strange scripts don’t run.
Say: My app is ready to go live. Write a Content Security Policy for my site, in report-only mode first.

### Penetration test

Instead of: try to break in
Meaning: A friendly attack with permission.
Use it when: You handle money or private data.
What you get: You find holes before others do.
Say: My app is ready to go live. Make a penetration test plan for my own app. What should a tester try?

### Threat model

Instead of: what could go wrong?
Meaning: Who might attack, what, and how.
Use it when: You plan something serious.
What you get: You protect the right things.
Say: My app is ready to go live. Make a simple threat model: what we have, who wants it, how they’d try.

### Personal data

Instead of: which facts are private?
Meaning: Facts that point to a person.
Use it when: You ask people for details.
What you get: You collect less and protect it.
Say: My app is ready to go live. List all personal data my app collects and what we can stop collecting.

### Privacy policy

Instead of: what do we tell people?
Meaning: A page that says what you do with data.
Use it when: You publish an app.
What you get: People know, and stores accept your app.
Say: My app is ready to go live. Draft a privacy policy in plain words from what my app really does. A lawyer will check it.

### Incident response

Instead of: something bad happened
Meaning: The plan for when it goes wrong.
Use it when: You have users.
What you get: Less panic, less damage.
Say: My app is ready to go live. Write our incident response plan on one page: who, what, in which order.
