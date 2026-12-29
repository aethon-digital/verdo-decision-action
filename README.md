# Verdo Decision

[![GitHub Marketplace](https://img.shields.io/badge/Marketplace-Verdo%20Decision-6f42c1?logo=github)](https://github.com/marketplace/actions/verdo-decision)

Pause a workflow on a team decision. The action opens a decision in [Verdo](https://verdo.ink), your team decides it in Slack, Teams or the Verdo dashboard, and the workflow continues with the outcome.

The action never decides anything itself: it asks, waits and reports. People decide.

<!-- GIF placeholder (add before listing): docs/decision-flow.gif showing the workflow pausing, the team voting in Slack, and the workflow continuing with the outcome. Then add: ![Verdo Decision in a workflow](docs/decision-flow.gif) -->

## Setup

1. In Verdo, go to **Settings > API keys** and create a full-access key (`vdok_...`).
2. In your repository, go to **Settings > Secrets and variables > Actions** and add it as `VERDO_API_KEY`.

## Examples

### Deploy gate

Ask before deploying, and deploy only if the team votes for it. Without `tags`, the decision is a plain vote and gives `authorization: preference`; to require a named person's approval, see [Deploy only with an approval](#deploy-only-with-an-approval).

```yaml
name: deploy
on:
  workflow_dispatch:

jobs:
  decide:
    runs-on: ubuntu-latest
    outputs:
      outcome: ${{ steps.verdo.outputs.outcome }}
    steps:
      - id: verdo
        uses: aethon-digital/verdo-decision-action@v1
        with:
          api-key: ${{ secrets.VERDO_API_KEY }}
          title: Ship release ${{ github.ref_name }} this week?
          options: |
            Ship it
            Wait for next week
          deadline: 4h
          timeout-minutes: 240

  deploy:
    needs: decide
    if: needs.decide.outputs.outcome == 'Ship it'
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying..."
```

A job can wait at most 6 hours on GitHub-hosted runners, so keep `timeout-minutes` under 360. For longer decisions, use `mode: create` and a second workflow with `decision-id`.

### Deploy only with an approval

`outcome` says which option won. `authorization` says who stood behind it:

- `preference`: the option won a vote. People prefer it, but nobody with the authority to approve it has done so.
- `approval`: the decision's owner or approver approved it.

To ask for an approval, set `tags`. In Verdo, a routing rule that matches one of the tags assigns the approver; without a matching rule the decision stays a plain vote and gives `preference`. Create the rule first, for example "Deployment approval" for the tag `deployment`. This workflow deploys only when both the option and the approval are there:

```yaml
name: deploy-approved
on:
  workflow_dispatch:

jobs:
  decide:
    runs-on: ubuntu-latest
    outputs:
      outcome: ${{ steps.verdo.outputs.outcome }}
      authorization: ${{ steps.verdo.outputs.authorization }}
    steps:
      - id: verdo
        uses: aethon-digital/verdo-decision-action@v1
        with:
          api-key: ${{ secrets.VERDO_API_KEY }}
          title: Deploy ${{ github.sha }} to production?
          options: |
            Ship it
            Wait
          tags: deployment
          deadline: 4h
          timeout-minutes: 240

  deploy:
    needs: decide
    if: needs.decide.outputs.outcome == 'Ship it' && needs.decide.outputs.authorization == 'approval'
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying..."
```

You can also pass an existing decision's ID as `decision-id`. `authorization` doesn't say what was approved or when, so check that the decision is about this release first.

### PR comment

Ask on a pull request; the link and the outcome are posted as PR comments.

```yaml
name: migration-approval
on:
  pull_request:
    paths: ["migrations/**"]

permissions:
  pull-requests: write

jobs:
  decide:
    runs-on: ubuntu-latest
    steps:
      - uses: aethon-digital/verdo-decision-action@v1
        with:
          api-key: ${{ secrets.VERDO_API_KEY }}
          title: Apply the migration in PR #${{ github.event.number }} to production?
          options: |
            Approve
            Needs changes
          comment-on: pr
          timeout-minutes: 120
```

### Agent PR

An AI agent opened a PR: ask the team, and fail the check unless they vote to merge.

```yaml
name: agent-pr-review
on:
  pull_request:
    types: [opened, reopened]

permissions:
  pull-requests: write

jobs:
  team-call:
    if: github.event.pull_request.user.type == 'Bot'
    runs-on: ubuntu-latest
    steps:
      - id: verdo
        uses: aethon-digital/verdo-decision-action@v1
        with:
          api-key: ${{ secrets.VERDO_API_KEY }}
          title: "Merge the agent's PR: ${{ github.event.pull_request.title }}"
          options: |
            Merge
            Close
          channel: C0123456789 # optional: post the vote card in this Slack channel
          comment-on: pr
      - if: steps.verdo.outputs.outcome != 'Merge'
        run: |
          echo "The team chose: ${{ steps.verdo.outputs.outcome }}"
          exit 1
```

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `api-key` | yes | | A full-access Verdo API key, from a secret. |
| `title` | unless `decision-id` | | The question, at most 140 characters. |
| `options` | unless `decision-id` | | 2 to 10 answers, one per line. |
| `deadline` | no | 48 hours | When voting closes: `2h`, `90m`, `1d`, or an ISO 8601 time. At most 30 days. |
| `channel` | no | | A Slack channel ID (`C0123456789`) to post the vote card in. Verdo's Slack app must be in the channel. |
| `tags` | no | | Tags, one per line or separated by commas (at most 20). A Verdo routing rule that matches one assigns the approver. |
| `mode` | no | `wait` | `wait`: poll until decided. `create`: open the decision and continue. |
| `timeout-minutes` | no | `60` | How long `wait` waits before failing the step. The decision stays open. |
| `poll-seconds` | no | `30` | Seconds between checks, at least 15. |
| `decision-id` | no | | Follow an existing decision instead of opening one. |
| `comment-on` | no | `none` | `pr` or `issue`: post the link, then the outcome. Needs `pull-requests: write` or `issues: write`. |
| `github-token` | no | `github.token` | Token used for comments. |

## Outputs

| Output | Description |
|---|---|
| `decision-id` | The decision's ID. |
| `url` | The decision's page in Verdo. |
| `status` | `active`, `decided`, `cancelled`, `rejected`, `stalled`, ... |
| `outcome` | The winning option's text once decided; empty otherwise. |
| `authorization` | `approval` when the decision's owner or approver approved it, `preference` when it was decided by votes only; empty otherwise. |
| `settled` | `true` when decided. |

## Behaviour

- **wait** succeeds when the decision is decided. It fails when the decision is cancelled, rejected or stalls, and when `timeout-minutes` passes (the decision stays open in Verdo).
- **Re-runs don't open duplicates.** Each run and job sends the same idempotency key on every attempt, so "Re-run jobs" follows the decision that is still open. Once a decision is decided, a re-run asks again; pass `decision-id` to reuse an answer.
- **`outcome` is the option people chose**, not Verdo's later review of how the decision turned out. In v1.0.0 it was empty until that review; v1.0.1 fixes it.
- The API key is masked in the logs and never printed.
- Creating a decision counts toward your Verdo plan's daily API limit. Checking a decision does not.

## License

MIT
