# AXP

**The advertising network for the agentic internet.** [axp.one](https://axp.one)

AI agents run into paid pages and data. Often the person doesn't want to pay, and the agent goes without. With AXP, a sponsor pays instead: the person says yes, the agent gets the data, and the person learns who paid.

```mermaid
sequenceDiagram
    actor P as Person
    participant A as AI agent
    participant W as Publisher
    participant S as Sponsor
    A->>W: opens a paid page
    W-->>A: "Acme would pay for this"
    A->>P: "Acme would pay. Do you agree?"
    P->>A: yes
    S->>W: pays, on Solana
    W-->>A: the data, and who paid
```

## Start here

**Want to see it work?** [x402-sponsored-page](https://github.com/axp-one/x402-sponsored-page) runs on your own computer, with test money.

| Repository | What it is |
|---|---|
| [x402-sponsored-page](https://github.com/axp-one/x402-sponsored-page) | A sponsor pays for a page over [x402](https://www.x402.org), from a wallet or from a Squads vault with a daily limit |
| [x402-sponsored-page-cloudflare](https://github.com/axp-one/x402-sponsored-page-cloudflare) | The same as a Cloudflare Worker, with a list of the traps |
| [mpp-sponsored-page](https://github.com/axp-one/mpp-sponsored-page) | A sponsor pays for a page over [MPP](https://mpp.dev), on Tempo's test network |
| [publisher](https://github.com/axp-one/publisher) | The program a publisher installs: it shows the offer, checks the payment and hands out the data |
| [paywall-leak-check](https://github.com/axp-one/paywall-leak-check) | Before you sell data: is it already public somewhere else on your site? |
| [cloudflare-worker-handover](https://github.com/axp-one/cloudflare-worker-handover) | Hand a Worker over to your customer, and check that your own key no longer works |

## Where it stands

- **Early, and test money only.** Nothing here has handled real money, and there is no public sign-up yet.
- **Solana first.**
- **Tested in the open.** Every repository has a `TESTING.md` that says what was tried and what was not.
- **An open proposal.** We proposed `sponsored-access` as an extension to x402 ([issue 4548](https://github.com/x402-foundation/x402/issues/4548)). 

## Talk to us

A publisher with data that agents ask for, or a company that would sponsor it? Ask for a pilot at [axp.one](https://axp.one).

Found a security problem? Use "Report a vulnerability" under the Security tab of the repository, not a public issue.
