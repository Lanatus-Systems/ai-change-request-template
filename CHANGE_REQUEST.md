# Change request

Copy this into a ticket, an issue or a chat message, and fill in the brackets.
Most small requests fit in five short lines.

```
Where: [page] → [the element, by its visible text]
Now:   [what it says or does today, quoted exactly]
Want:  [the exact new text or behavior]
Keep:  [what must not change]
Check: [how you'll know it's right]
```

## A filled-in example

```
Where: Membership page → the green button under the Annual plan
Now:   "Join now"
Want:  "Book a tour", linking to our booking page
Keep:  Same color, size and position. Don't change the Monthly button.
Check: The Annual button says "Book a tour" on desktop and on a phone-width screen.
```

## What each line is for

- **Where** names one screen and one element, by what you can see on it.
  "The green Book a tour button under the Annual plan" beats "the second button".
- **Now** quotes the current text exactly. Code search finds an exact string;
  it doesn't find "the bit about delivery".
- **Want** gives the exact words or behavior. Replace adjectives with examples:
  instead of "friendlier", write the sentence you want.
- **Keep** says what must not change. Coding agents follow what you write and
  are weaker at what you leave unsaid.
- **Check** is how you will accept it on the preview. If you can't say how
  you'll check it, the request probably isn't ready yet.

## Seven habits that help

1. **One change per request.** "Fix the pricing page" is three requests.
2. **Quote the exact text** from the screen.
3. **Name elements by what you see.**
4. **Say how far the change goes:** "only on the pricing page" or "everywhere this appears".
5. **Mention states:** empty, loading, error, signed out, phone width.
6. **Replace adjectives with examples.**
7. **When it's wrong, say what is wrong.** "The text is right, but the button
   moved below the plan name. Put it back above it." works better than "try again".

## Before you send it

This template is for changes you can judge on a preview. If the request touches
sign-in, permissions, billing, data, shared APIs, infrastructure, legal copy or a
new feature, open a normal ticket for an engineer instead. See [POLICY.md](POLICY.md).
