# Confirm UPI AutoPay / card subscriptions work

## What I found
- The AutoPay checkout is built: picking a plan creates a recurring monthly Razorpay subscription, opens checkout with UPI AutoPay or Card, and activates the plan once payment succeeds.
- Records show 1 subscription was started, but none became active, no payment was recorded, and Razorpay has never sent a payment notification to the app.
- So AutoPay is not proven working yet. Most likely the payment was never finished, or the Razorpay notification link (webhook) is not set up. Without it, monthly renewals and failed-payment handling will not reach the app.

## Steps
1. Check the Razorpay connection mode (test or live) and look up that started subscription in Razorpay to see why it stopped.
2. Give you the exact webhook setup: URL `https://smart-nutri-lens.lovable.app/api/public/razorpay-webhook` (after publishing), the events to select, and the secret.
3. Fix anything the lookup shows is broken in checkout or activation.
4. You make one test payment (test card in test mode, or a small real payment in live mode). I then confirm in the records that the plan activated, the payment was saved, and the webhook arrived.

## Note
I can't finish a payment myself, since checkout requires your signed-in account and Razorpay blocks automated browsers.
