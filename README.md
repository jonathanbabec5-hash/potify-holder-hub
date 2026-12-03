# POTIFY Greenhouse and Holder Hub

## Find your way in

| If you are… | Start here | Try this |
| --- | --- | --- |
| A community builder | [Inspect the duplicate-award fixture](tests/hub.test.mjs#L65) | Follow a sample quest and review. |
| A developer | [Read the hub tests](tests/hub.test.mjs) | Trace a submission, award and duplicate review. |
| An identity builder | [Explore the Potify ID pilot](https://github.com/jonathanbabec5-hash/potify-id) | Compare its separate identity model with this beta. |

[Complete repository directory tree](docs/DIRECTORY.md)

## One contribution, one award

The local test **quest approval awards Seeds only once and duplicate submissions rejected** follows one fictional member. Seeds are non-transferable community points.

| Review state | Member balance | Ledger entries for the award |
| --- | ---: | ---: |
| Submission awaits review | 0 Seeds | 0 |
| Organizer approves it | 25 Seeds | 1 |
| Organizer repeats the approval | 25 Seeds | 1 |

The repeat returns HTTP 409. To reproduce this fixture alone, run `node --test --test-name-pattern="quest approval awards Seeds only once" tests/hub.test.mjs`.

## Giving credit for the same good deed exactly once

A quest is a small promise between a contributor and an organizer: do the work, show what happened, receive a fair review. In the Greenhouse the most revealing case is the second review of the same quest. A community should be able to recognize a contribution without counting it twice.

Read the [local beta server](server.mjs) with the [hub tests](tests/hub.test.mjs). SQLite ties the review decision to the award. These Seeds are non-transferable community points; the older wallet-keyed beta and the later multi-wallet identity pilot have different data models.

Use the synthetic tests to trace one submission, one authorized review and an attempted repeat. Report the visible state after both attempts. Actual membership records and production migrations belong outside a public fixture.

**Application source, local beta.** Give members a place to record contributions and view non-transferable Seeds.

### Setup and usage

Use Node.js 24 for the included checks.

```sh
npm start
```

Try one demonstration quest. Open http://localhost:8787 in a browser. 

### Developer entry points

The Node server uses SQLite and signature verification, then records quest submissions and review decisions. The public client reads these states. Explore `public/`, `tests/` in the full tree.

### Verification

All six original beta tests passed using the standalone application and fixture data.

```sh
node --test tests/hub.test.mjs
```

### Release scope

This wallet-keyed beta predates the multi-wallet ID pilot. Existing member data and production migration remain separate. potify-holder-hub-standalone.zip. Self-hosted Node/SQLite beta with example configuration and synthetic test fixtures.

[Technical whitepaper](docs/WHITEPAPER.md) · [Marketing and sales plan](docs/MARKETING.md) · [Dated developer log](docs/BUILD-LOG.md)

Existing asset and code terms remain applicable. Public access to a recording, illustration, brand or manuscript does not itself grant commercial reuse rights.
