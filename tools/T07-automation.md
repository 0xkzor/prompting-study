# T07. Automation: n8n, Zapier and Make

Tools: get the job done

## The idea

Automation is when this happens, do that, with no one watching. n8n, Zapier and Make let you join apps and run these jobs with little or no code. Every automation has a trigger, some steps and a result. Before you trust it, decide what happens when a step fails, or when it runs twice.

## Picture it

Dominoes. But you must know what happens if one doesn't fall.

## Good to know

- Trigger: a time or an event.
- Webhook: one app tells another at once.
- Retry: try again after a wait.
- Idempotent: running it twice changes nothing extra. n8n you can host yourself; Zapier and Make are ready online.

## A real example

When an order comes in, save it to a sheet, then message you. If the same order comes twice, it is saved once.

## What people get wrong

People test only the happy day, never what happens when a step fails.

## Check questions

1. Ask: What are the three parts of an automation?
   Answer: A trigger, steps and a result.
2. Ask: What does idempotent mean?
   Answer: Running it twice has the same effect as running it once.

## Next

T08. Payments: Stripe and Razorpay
