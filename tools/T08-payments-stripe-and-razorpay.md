# T08. Payments: Stripe and Razorpay

Tools: get the job done

## The idea

To take money online you use a payment service, so you never touch card details yourself. Stripe works in much of the world. Razorpay is common in India and takes UPI and cards. They give you a page or a button. The money and the card data stay with them, and they tell your app when a payment has succeeded.

## Picture it

A trusted cashier. Customers pay the cashier, not you, and the cashier hands you the receipt.

## Good to know

- Use their checkout, so card details never reach your code.
- A webhook tells your app when a payment is done.
- Test mode lets you try with fake cards first.
- Keep the secret key in dot env, never in the front end. Refunds and records are in their dashboard.

## A real example

A customer buys your journal. Razorpay takes the UPI payment, then calls your app's webhook, and your app unlocks the account.

## What people get wrong

People try to handle card numbers themselves. Let the service do it. It is safer, and in many places it is the law.

## Check questions

1. Ask: Why use a payment service instead of taking cards yourself?
   Answer: So card details never touch your code; it is safer and often the law.
2. Ask: What tells your app that a payment is done?
   Answer: A webhook, a message from the service to your app.

## Next

This is the last lesson. Go to the quizzes, or open the words.
