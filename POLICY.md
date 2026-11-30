# AI change request policy

> Owner: [engineering lead]. Last reviewed: [date].
>
> Copy this file into your wiki or repository and change the parts in brackets.
> Keep it to one page. If it needs a training session, it is too long.

This policy says what non-engineers (product managers, designers, support leads)
may ask an AI coding agent to change in our app, what must start with an
engineer, and who decides what ships. In short: the person who asked checks the
change on a running preview, and a developer decides whether it ships. The AI
never ships on its own.

## 1. Who can request

[PMs, designers, support leads] on [apps / projects].

## 2. Ask directly (the requester accepts it on the preview)

These are changes where the requester is the best judge of "done", because they
can see the result on the screen:

- Copy, labels, headings, button text and help text.
- Empty states, error messages and confirmation messages.
- Spacing, alignment and layout tweaks within the existing design system.
- Swapping, reordering or hiding items that already exist: menu items, cards, sections.
- Small visual fixes: a wrong color, a broken link, a missing hover state.
- Small accessibility fixes on a screen they can check: missing alt text, a
  button or field without a label, an error that doesn't say which field is
  wrong, text that is too faint (fixed with a color from the existing palette).
- Showing or hiding a form field when the backend already supports it.

The test: if the requester can look at the preview and say "yes, that's what I
meant", the change can start as a request. Write it with
[CHANGE_REQUEST.md](CHANGE_REQUEST.md).

## 3. Needs an engineer from the start (open a normal ticket)

These can look right on a preview and still be wrong:

- Authentication, sign-in, sessions and permissions.
- Billing, pricing logic, plans, checkout and invoices.
- Data models, database migrations and anything that deletes or rewrites data.
- APIs other teams or customers depend on.
- Infrastructure, build and deploy config, environment variables.
- Anything with legal or compliance weight: consent, privacy notices, data retention.
- New features. These need design and scoping first.

A requester can still raise these. They go to an engineer as a normal ticket,
not straight to the AI.

## 4. Roles

- **Requester:** asks for the change and accepts it on the preview. Owns "is this what I meant?"
- **Reviewing developer:** reads the request and the diff in their own tools,
  runs the usual checks, and decides whether it ships. Owns "is this correct and safe?"
- **Engineering lead:** owns this policy and the lists above. Settles
  disagreements and moves items between lists.

The requester never ships on their own. The AI never ships at all. A developer
publishes through the normal release process, with the same reviews, tests and
approvals as any other change.

## 5. Review tiers

Set the tier from what the change touches, not from who asked. Start strict.

| Change | Starts with | Review tier |
|---|---|---|
| Copy, labels, headings, button and help text | Requester | Requester check |
| Empty states, error and confirmation messages | Requester | Requester check |
| Reordering or hiding existing items | Requester | Requester check |
| Small visual and accessibility fixes | Requester | Requester check |
| Spacing and layout within the design system | Requester | Developer check |
| Showing or hiding a form field the backend already supports | Requester | Developer check |
| Legal or compliance copy | Engineer, with the content owner | Developer check, plus the content owner's sign-off |
| Auth, sessions and permissions | Engineer | Two developers |
| Billing, pricing logic and checkout | Engineer | Two developers |
| Data models, migrations, deleting data | Engineer | Two developers |
| Public or shared APIs | Engineer | Two developers |
| Infrastructure, build/deploy config, env vars | Engineer | Two developers |
| New features | Engineer, after design and scoping | Normal feature process |

- **Requester check:** the requester accepts it on the preview, and a developer
  publishes it through the normal release process.
- **Developer check:** the requester accepts it on the preview, then a developer
  reviews the diff properly before it ships.
- **Two developers:** it starts with an engineer, and two developers approve it.

No tier lets the AI ship on its own, and no tier skips the requester.

## 6. How previews are checked

1. The requester looks at the changed page on a running copy of the app, not a screenshot.
2. They check the states that matter: empty, error, loading, signed out, phone width.
3. If something is off, they keep asking on the same request until it is right.
4. They write one line: what they asked for, and that they accepted it on the preview.
5. The developer reviews only after the requester has said it is right.

Step 5 moves the "that's not what I meant" loop out of code review, where it is
slowest, and onto the preview, where it is quick.

## 7. Secrets, .env files and production data

- Keep production secrets out of the environment the AI works in. Use
  development keys, test accounts and seed data there.
- Treat any "don't read .env" rule as a guardrail, not a guarantee. Ignore
  lists and instructions help, but assume the agent could see whatever is in
  that environment.
- No production data in previews. Use seed data or a scrubbed copy. Preview
  links get shared.
- Requesters don't paste secrets, customer data or credentials into a request.
  If a request needs real data to reproduce, it goes to an engineer.
- Know where the text goes. Requests and code context may be sent to your AI
  provider and to any tool in between. Check their terms before you roll this out.

## 8. Size, volume and undo

- One change per request.
- [N] requests per person per week to start, so review doesn't pile up.
- Every AI turn can be stopped and its changes rolled back before anything is reviewed.
- Discarding is a normal outcome. Not every request should ship.

## 9. Record keeping

The request (ticket, issue or chat) is the record of who asked. The requester's
one-line acceptance is the record of what they checked. The developer's commit
or pull request is the record of the decision. Put the ticket key or a link to
the request in the commit message or pull request description so they are joined.

## 10. Review this policy

Review it after a month. Move items between the lists based on what actually
happened, not on what people feared.
