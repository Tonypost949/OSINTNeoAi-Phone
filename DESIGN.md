# AI Phone — Design

Date of spec: 2026-12-09. Status: design only. Nothing gets bought and no real calling service gets signed up for until the owner says build it.

## The spec, in the owner's words

- Name: AI Phone.
- A totally free AI phone app or web app — free is the point, no paid tier in the design.
- Free for the first couple of calls. The caller number is a throwaway number — that helps keep it free.
- Every day the user gets a couple more free calls; or they can watch videos (rewarded ads) to earn more calls.
- Phone calls are capped at 2 minutes each.
- From anywhere in the world it can dial anywhere in the world.
- It searches for the numbers the user needs — including 800 numbers and anything else — so the user finds the number and dials it from the same place.

## Clarifications (2026-12-09)

- The user can dial ANY phone number they tell it — where the call is coming from does not matter, and where it is dialing to does not matter. The time limit is what makes it free: anywhere, any destination, 800 numbers and anything else included.
- If the user does not know the number, they can ask the app to look up numbers based on whatever information they have — a name, a business, a place, partial information — and the AI finds the number from that.

## Design as built on the card (v1 demo)

- Card: AI Phone (slug ai-phone), a working demo. Calls in the demo are simulated and labeled as such.
- Dial pad for any number in the world (800/toll-free included) from a throwaway number.
- 3 free calls a day in the demo, hard 2:00 call timer with countdown.
- Watch-a-video to earn another call.
- Find a Number tab that looks numbers up from partial information.
- Origin and destination are both unrestricted, stated on the card.
- The card carries its version list inside it; design changes stack as new versions, never overwritten.

## Repo

- OSINTNeoAi-Phone (https://github.com/Tonypost949/OSINTNeoAi-Phone) holds the design: README.md + DESIGN.md.
- The app name stays AI Phone.

## Open items

- Real calling provider / throwaway-number pool: not chosen, not signed up for. Design work until the owner says build it.
- Rewarded-video provider: not chosen.
- Number-lookup data source: not chosen.

## Chatbot-first (added 2026-12-10)

Owner's words: "And this is supposed to be a chat bot. You know how you make the call to you, and you talk back and forth. This is supposed to open up You could turn that off and have an option, but it's supposed to be like that, and just open up and say, Who do you wanna call? They whatever they say, yeah, I just figures it's. Dialed it."

Design reading:
- AI Phone opens as a chatbot / voice conversation with the AI — like calling the AI and talking back and forth. That is the default opening experience, not a dial pad.
- On open it asks: "Who do you wanna call?"
- The user answers in plain words — whatever they say. The AI figures out who that is and what the number is (using the number lookup from whatever information they gave), then dials it.
- The chatbot opening can be turned off — there is an option/toggle for that — for users who want to go straight to manual dialing instead.
