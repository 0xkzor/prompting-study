# Automation

Work that runs without you. 36 words.

## Start with these

### Trigger

Instead of: do it when something happens
Meaning: The event that starts an automation.
Use it when: Something should start it, without you.
What you get: It runs by itself at the right moment.
Say: Trigger: when a new row is added to the sheet. Action: send me a message.

### Cron job

Instead of: do it every day
Meaning: A task that runs on a clock.
Use it when: It has to happen at a fixed time.
What you get: Daily or weekly work happens without you.
Say: Send me my list of due bills. Set a cron job for 8:37 AM every weekday, India time.

### API

Instead of: get the data from that site
Meaning: The door that lets two programs talk.
Use it when: Another app has the information you need.
What you get: Your tool gets clean data, with no copying by hand.
Say: Show me the gold price every day. Get today’s price from their API, not by reading the web page.

### Webhook

Instead of: tell me as soon as it happens
Meaning: A message one app sends to another the moment something happens.
Use it when: You need to know the moment it happens.
What you get: Instant updates, with no checking every minute.
Say: I take payments on my website. Create a webhook that receives new payments and saves them.

### Polling

Instead of: keep checking
Meaning: Asking again and again if something is new.
Use it when: The other app can’t tell you by itself.
What you get: It works even when the other app can’t send messages.
Say: Tell me when my order is shipped. Use polling every 5 minutes, and stop after 1 hour.

### Rate limit

Instead of: it stopped after many requests
Meaning: How many times you may ask in a period.
Use it when: A service blocks you for asking too often.
What you get: You don’t get blocked.
Say: Get the details of 500 products. Stay under the rate limit of 60 calls a minute. Slow down before you reach it.

### Retry with backoff

Instead of: try again if it fails
Meaning: Trying again, and waiting longer each time.
Use it when: The internet or a service fails sometimes.
What you get: Short failures fix themselves.
Say: Send each bill to my customers. Use retry with backoff: 2, 4, 8, 16 seconds, then stop and tell me.

### Idempotent

Instead of: it sent the same message twice
Meaning: Safe to run twice with the same result.
Use it when: Running it twice would cost you money.
What you get: No double payments and no double messages.
Say: Charge the customer when an order comes. Make the payment step idempotent, using the order number as the key.

### Dry run

Instead of: show me before you do it
Meaning: A test that shows what would happen and changes nothing.
Use it when: It will delete, send or pay something.
What you get: You catch mistakes before they are real.
Say: Clean old files from my folder. Do a dry run first. List the files you would delete. Delete nothing.

### Logging

Instead of: I don’t know what it did
Meaning: Writing down each step with the time.
Use it when: It runs while you sleep.
What you get: When it fails at night, you can see why in the morning.
Say: Run my backup every night. Add logging for every run: time, what it did, and any error.

## Building the flow

### Workflow

Instead of: do these things one after another
Meaning: Steps that run in order without you.
Use it when: The job has more than two steps.
What you get: The whole job runs alone.
Say: When a customer orders, tell me on WhatsApp. Draw the workflow first: trigger, steps, and what happens if a step fails.

### Action

Instead of: then do this
Meaning: What happens after the trigger.
Use it when: You know when, but not what.
What you get: Something useful gets done.
Say: Action: add the order to the sheet, then send me one message.

### Condition

Instead of: only if it’s more than 500
Meaning: A yes or no check.
Use it when: You get too many messages.
What you get: It acts only when it should.
Say: When a customer orders, tell me on WhatsApp. Add a condition: message me only if the order is above ₹500.

### Payload

Instead of: the data that comes in
Meaning: The data sent with a request.
Use it when: You connect two apps.
What you get: You know what you can use.
Say: Show me an example payload and explain each field.

### JSON

Instead of: the text with brackets
Meaning: A simple way to write data.
Use it when: One app must read another app’s answer.
What you get: Any app can read it.
Say: Give the result as valid JSON with name, phone and total.

### Field mapping

Instead of: put the name in the right box
Meaning: Which data goes into which box.
Use it when: Two apps use different names.
What you get: Nothing lands in the wrong column.
Say: When a customer orders, tell me on WhatsApp. Make a field mapping table: order form on the left, sheet columns on the right.

### Filter

Instead of: not these ones
Meaning: Lets only some items pass.
Use it when: Junk gets through.
What you get: Less noise.
Say: When a customer orders, tell me on WhatsApp. Add a filter: skip test orders and empty names.

### Loop over items

Instead of: do it for each one
Meaning: Repeats the step for every item.
Use it when: There is a list of things to do.
What you get: One flow handles hundreds.
Say: Send this month’s bills. Loop over items and send each customer their own bill.

### Batch

Instead of: send them together
Meaning: Doing many at once.
Use it when: You have hundreds of items.
What you get: Faster, with fewer calls.
Say: Update the price of all products. Send them in a batch of 50, not one by one.

### Queue

Instead of: one by one please
Meaning: A waiting line for jobs.
Use it when: Many orders come at the same second.
What you get: Nothing is lost when it’s busy.
Say: When a customer orders, tell me on WhatsApp. Put orders in a queue and work on them one at a time.

### Delay

Instead of: wait before sending
Meaning: A planned wait.
Use it when: The message should come later.
What you get: It arrives at a good time.
Say: When a customer orders, tell me on WhatsApp. Add a delay of 2 days, then ask for a review.

### Digest

Instead of: too many messages
Meaning: Many small updates in one message.
Use it when: Your phone never stops.
What you get: One message a day.
Say: Change it to a daily digest at 7:30 PM.

### Approval step

Instead of: ask me first
Meaning: It waits for your yes.
Use it when: A step costs money or can’t be undone.
What you get: No mistakes with money.
Say: Handle refund requests. Add an approval step before any refund.

## Keeping it running

### Authentication token

Instead of: it says I’m not allowed
Meaning: A key that proves who is asking.
Use it when: You see error 401.
What you get: The other app lets you in.
Say: Check why the authentication token fails, and when it ends. Don’t print it.

### Status code

Instead of: what is error 429?
Meaning: A number that says how a request went.
Use it when: An app answers with a number.
What you get: You know who has to fix it.
Say: Explain this status code and what I should do.

### Timeout

Instead of: it waits forever
Meaning: How long to wait before giving up.
Use it when: The flow hangs.
What you get: One slow app doesn’t stop all.
Say: Send every new bill to my accountant. Set a timeout of 10 seconds on every call.

### Error alert

Instead of: tell me when it breaks
Meaning: A message when something fails.
Use it when: It fails quietly.
What you get: You know before your customer does.
Say: Send every new bill to my accountant. Send me an error alert with the step name and the reason.

### Dead letter queue

Instead of: where did the failed ones go?
Meaning: A place for jobs that kept failing.
Use it when: Failed jobs vanish.
What you get: Nothing disappears.
Say: Send every new bill to my accountant. Move jobs that fail 5 times to a dead letter queue and tell me.

### Deduplicate

Instead of: I got it twice
Meaning: Removes repeats.
Use it when: The same thing comes in twice.
What you get: One bill, one row.
Say: Send every new bill to my accountant. Deduplicate by order number before saving.

### Schedule window

Instead of: don’t send at night
Meaning: The hours when it may run.
Use it when: Messages go to real people.
What you get: Nobody wakes up.
Say: Send every new bill to my accountant. Use a schedule window: only 9 AM to 7 PM, India time.

### Heartbeat

Instead of: is it still running?
Meaning: A regular "I’m alive" sign.
Use it when: It should run every day without you.
What you get: You notice when it stops.
Say: Send every new bill to my accountant. Add a heartbeat and warn me if it’s silent for 1 hour.

### Test data

Instead of: don’t use real customers
Meaning: Fake data for trying things.
Use it when: You are still building it.
What you get: No real person is bothered.
Say: Send every new bill to my accountant. Run it with test data first: 3 fake orders, one with a mistake.

### Version history

Instead of: it worked yesterday
Meaning: Older copies of the flow.
Use it when: You change it often.
What you get: You can go back.
Say: Keep a version history and note what I changed each time.

### Web scraping

Instead of: copy it from that site
Meaning: Reading data out of web pages.
Use it when: There is no API.
What you get: Data from sites with no API.
Say: Is web scraping allowed on this site? If yes, read it slowly, once a day.

### OCR

Instead of: read the photo of the bill
Meaning: Turns a picture of text into text.
Use it when: You have photos or scans.
What you get: No more typing.
Say: Use OCR on this bill: shop, date, total. Mark anything unclear.

### Handover note

Instead of: how does this work?
Meaning: A page that explains the automation.
Use it when: Only you understand it.
What you get: Someone else can fix it.
Say: Write a handover note: what it does, where the keys are kept, how to stop it.
