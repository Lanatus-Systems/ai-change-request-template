# AI change request template

A small kit for teams that let product managers, designers and support leads ask
an AI coding agent for changes to an existing app, while a developer still
decides what ships.

It works with any AI coding agent and any Git host. Copy the files you need.

## What's in it

| File | What it is for |
|---|---|
| [`CHANGE_REQUEST.md`](CHANGE_REQUEST.md) | A five-line template for writing one clear change request: Where, Now, Want, Keep, Check. |
| [`POLICY.md`](POLICY.md) | A one-page AI change request policy: what requesters can ask for directly, what starts with an engineer, who reviews, review tiers, secrets and data. |
| [`.github/ISSUE_TEMPLATE/ai-change-request.yml`](.github/ISSUE_TEMPLATE/ai-change-request.yml) | A GitHub issue form that asks for the five lines, the scope and the states to check. |
| [`.github/pull_request_template.md`](.github/pull_request_template.md) | A pull request template with the requester's acceptance, the review tier and a reviewer checklist. |
| [`.github/CODEOWNERS`](.github/CODEOWNERS) | Example code owners for the engineer-first areas (auth, billing, data, APIs, infrastructure). |
| [`docs/branch-protection.md`](docs/branch-protection.md) | Branch protection settings that keep the merge decision with a developer. |

## The idea in one paragraph

The person who asked is the best judge of whether a copy or layout change is
what they meant. A developer is the best judge of whether it is correct and safe.
So the requester checks every change on a running preview first, and a developer
reviews the diff and decides whether it ships. Some changes (sign-in, billing,
data, shared APIs, infrastructure, legal copy, new features) start with an
engineer instead. Nobody, and no AI, ships on their own.

## How to use it

1. **Adopt the policy.** Copy [`POLICY.md`](POLICY.md) into your wiki or repo,
   fill in the brackets, and name an owner.
2. **Add the issue form.** Copy `.github/ISSUE_TEMPLATE/ai-change-request.yml`
   into your repository and create the `ai-change-request` label.
3. **Add the pull request template.** Copy `.github/pull_request_template.md`.
4. **Set code owners and branch protection.** Adapt `.github/CODEOWNERS` to your
   folders and teams, then follow [`docs/branch-protection.md`](docs/branch-protection.md).
5. **Share the request template.** Send [`CHANGE_REQUEST.md`](CHANGE_REQUEST.md)
   to the people who will ask for changes. It works in an issue, a ticket or a chat.
6. **Review after a month.** Move items between the lists based on what happened.

## A filled-in request

```
Where: Membership page → the green button under the Annual plan
Now:   "Join now"
Want:  "Book a tour", linking to our booking page
Keep:  Same color, size and position. Don't change the Monthly button.
Check: The Annual button says "Book a tour" on desktop and on a phone-width screen.
```

More filled-in examples, against a small runnable app, are in the
`butterneck-example-app` repository's `examples/` folder.

## Using it with Butterneck

[Butterneck](https://www.butterneck.com) is built around this split: let them
ask, you decide. A requester opens a share link to a live copy of your app and
types the change in a chat beside it, or a labeled Jira ticket starts the chat.
The AI coding agent the developer already uses edits the project, and the
requester checks the result on the same preview. Butterneck does not commit,
push, open a pull request, merge or deploy: a developer reads the diff in their
own tools and publishes it the usual way, which is where this kit's pull request
template and branch protection come in.

The five-line template works as a Butterneck chat message or in the description
of a Jira ticket. The policy's section on `.env` files applies too: on
Butterneck, files named `.env` are on an ignore list the agent is told to stay
out of. That is an instruction, not a hard block, so connect a development
computer that has no production secrets. See [Security](https://www.butterneck.com/security).

The longer write-ups behind this kit:

- [What non-engineers can ask AI to change: a policy template for product teams](https://www.butterneck.com/blog/ai-change-request-policy-template)
- [How to write a change request for an AI coding agent](https://www.butterneck.com/blog/how-to-write-a-change-request-for-ai)

## Contributing

Suggestions and fixes are welcome as issues or pull requests. Please keep the
templates short; the point is that people actually fill them in.

## License

MIT. See [LICENSE](LICENSE). Made by Lanatus Systems LLP, the team behind
[Butterneck](https://www.butterneck.com). Questions: support@butterneck.com.
