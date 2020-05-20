# Triggers
Triggers are what causes an Event's Actions to fire. The current types of triggers are bits and subscriptions. The tips trigger is in private BETA and will be available publicly at a later date.

## Bit Triggers
Enabling *Trigger by bits* and setting in either an exact amount or a range of bits will cause its actions to fire when someone cheers with the correct amount of bits in your chat.

![Bit Triggers](https://i.imgur.com/4DcqO52.png)

You can specify a range of acceptable bits by unchecking the *Exact Amount* option. In the screenshot below, the Event's Actions will fire if a person cheers anywhere between 100 - 499 bits.

![Bit Range](https://i.imgur.com/W0L7qqm.png)

You can also specify no maximum by checking the *Infinite Maximum Bits* option. In the screenshot below, the Event's Actions will fire if a person cheers either 100 bits or anything above 100.

![Infinite Bit Maximum](https://i.imgur.com/wM7LhMh.png)

## Subscription Triggers
Enabling *Trigger by Subs* will cause its actions to fire when someone subscribes to your channel in the specified way.

![Subscription Triggers](https://i.imgur.com/UA1SeTX.png)

*First time subs*, as expected, will fire if the person is subbing for the first time.

*Resubs*, as expected, will only fire if someone is subscribing who has subscribed in the past.

*Gift Subs*, as expected, will fire if a subscription is received from another viewer. Since some actions are based on an assigned pawn, you may consider disabling this option and enabling *Community Sub* instead.

*Community Subs* will fire only once to a person donating a subscription. For Example if the viewer **Generous Gifter** donates 10 subs and the gifter has an assigned pawn with a pawn related action, that action will occur for the person gifting. In this specific case with *Gift Subs* turned off for the event and *Community Subs* turned on, the action will only trigger for the person gifting and not for the 10 subscriptions received through the gift.

You can create a separate Action for Community Subs and Gift subs by creating separate Events. So Event1 can be triggered through each individual gift sub while Event2 can be triggered only for the person doing the gifting.

*Tier Subs* as expected, will only fire if the subscription received is of that exact tier. You may enable the Event to fire the Actions for all the different types of Subs. This also applies to gifted subs.