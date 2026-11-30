## What changed

<!-- One or two lines. Link the change request (issue, ticket or chat). -->

Request: 

## Requester acceptance

<!-- The requester's one line: what they asked for, and that they accepted it on the preview. -->

> 

## Review tier

- [ ] Requester check (copy, labels, messages, reordering, small visual or accessibility fixes)
- [ ] Developer check (layout, form fields, legal or compliance copy plus the content owner's sign-off)
- [ ] Two developers (auth, billing, data, shared APIs, infrastructure)

## Reviewer checklist

- [ ] The requester checked this on a running preview and accepted it.
- [ ] The diff only touches what the request asked for. Nothing in the "Keep" line changed.
- [ ] If the request said "everywhere", every place the text appears was changed (tests, emails, translations).
- [ ] No auth, billing, data model, migration, shared API, infrastructure or env var changes, unless this is a "Two developers" change.
- [ ] No secrets, credentials, `.env` files or production data in the diff.
- [ ] The states named in the request (empty, error, loading, signed out, phone width) still work.
- [ ] Tests and checks pass.
- [ ] A developer, not the AI and not the requester, is merging this.
