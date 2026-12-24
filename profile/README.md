<p align="center">
  <a href="https://app.regenbazaar.com"><img src="images/hero.jpg" width="100%" alt="A workshop where impact makers tokenize and list their work, and a market stall where impact buyers choose it. On Celo and Arbitrum."></a>
</p>

<h1 align="center">Regen Bazaar</h1>

<p align="center">
  <b>Tokenize real-world impact you have already delivered, or buy it from the people who did the work.</b>
</p>

<p align="center">
  <a href="https://app.regenbazaar.com"><b>Open the app</b></a> ·
  <a href="https://app.regenbazaar.com/guide">Guide</a> ·
  <a href="https://app.regenbazaar.com/methodology">How impact is scored</a> ·
  <a href="https://github.com/Regen-Bazaar/regenbazaar-core">Open-source core</a> ·
  <a href="https://www.regenbazaar.com">Website</a> ·
  <a href="https://x.com/RegenBazaar">X</a> ·
  <a href="https://t.me/regen_bazaar">Telegram</a>
</p>

> **Status, December 2026:** the contracts are live on Celo and Arbitrum One. Sales are not open yet, but you can already send finished work for verification.

## What it is

Foundations, communities and volunteers do measurable work: a river cleanup, a reading club for children, a community garden. Once it is done, they rarely have a way to show it in a form others can check, or to earn from it.

On Regen Bazaar an impact maker (a foundation, a community or one person) turns finished work into **tRWI**, tokenized real-world impact. A validator checks the proof, and the impact goes on sale in 100 editions. A buyer picks an impact and buys one or more editions, and the people who did the work are paid in that same transaction. Those who can sell finished work have the means and a reason to do more.

## How it works

<p align="center">
  <img src="images/steps.jpg" width="100%" alt="Five steps: describe, score, verify, buy, keep or retire">
</p>

1. **Describe.** The impact maker writes what was done in plain words and adds links or photos. AI lists the actions and quantities it finds, and the impact maker corrects the list.
2. **Score.** A published formula turns those quantities into the Impact Value, our own index. It compares works within one area, such as environment or education. Each weight has a public card with its source or a note that it is our assumption: [methodology v0.2](https://app.regenbazaar.com/methodology).
3. **Verify.** A validator, today someone from our team, checks the evidence and sets a proof level: 1 is a public link that matches the claim, 4 is a measurement by a third party. Work without proof is not listed.
4. **Buy.** The price follows the Impact Value and the proof level. The impact maker receives 97.5% and the platform 2.5%; if a partner organisation brought the impact, its share comes out of the impact maker's part.
5. **Keep or retire.** Editions appear on the buyer's *My impact* page with levels and badges. A buyer who wants to keep the impact as their own contribution can retire an edition: it is recorded in their name for good and can't be sold again.

## The app

<p align="center">
  <a href="https://app.regenbazaar.com/marketplace"><img src="images/2-marketplace.jpg" width="100%" alt="Marketplace stall with sample impacts: price tags with a picture of the work, the price of one edition, place, quantities and proof level"></a>
  <br><sub>A preview of the marketplace with sample impacts: the names, places, prices and numbers in this picture are examples.</sub>
</p>

| Home | Tokenize | How impact is scored |
|---|---|---|
| ![Home page: a workshop for impact makers and a stall for impact buyers](images/1-home.jpg) | ![First of six steps to tokenize an impact](images/4-tokenize.jpg) | ![Scoring page: from a description to the Impact Value and the price](images/3-scoring.jpg) |

## Try it

- **Just look:** the [marketplace](https://app.regenbazaar.com/marketplace) shows our two pilot collections for now; each is sold on its own site. The first verified impacts will appear next to them.
- **Tokenize:** sign in with email, Google or your own wallet and [send your finished work](https://app.regenbazaar.com/tokenize) for verification. The [guide](https://app.regenbazaar.com/guide) explains each step.
- **Read it from code:** the catalogue is public JSON at [`/api/impact`](https://app.regenbazaar.com/api/impact). It fills up as impacts are listed.

If you get stuck, tell us where in [Telegram](https://t.me/regen_bazaar).

## Networks and contracts

An impact is listed on one network, the one its impact maker chose, so the same work is not sold twice. Sales are not open yet.

| Network | Payment in | Sale contract | Token contract (tRWI) |
|---|---|---|---|
| Celo | USDC (Circle) | [`0x6066…9399`](https://repo.sourcify.dev/42220/0x60665E17f9b2C43a18A061dC633b444dbcc89399) | [`0x9d14…46bE`](https://repo.sourcify.dev/42220/0x9d144d2E8A4f5F6290AD6e10A480deEC175A46bE) |
| Arbitrum One | USDC (Circle) | [`0x6Cf3…4Cf4`](https://repo.sourcify.dev/42161/0x6Cf30Bc0C45FD13749A8cEd5f42212fcb8FE4Cf4) | [`0x12ac…3cfe`](https://repo.sourcify.dev/42161/0x12acca70ccF536B7059f010B1BE26401A6f53cfe) |

Both sets were deployed on 23 December 2026, and their source is verified on Sourcify. The other contract addresses, and the earlier test networks with example purchases, are in the [core repository](https://github.com/Regen-Bazaar/regenbazaar-core#contracts).

## How we got here

- **Before the platform:** two pilots, each with one organisation: [Clean Phangan](https://cleanphangan.regenbazaar.com) (beach cleanups, on Optimism) and [EcoThailand Foundation](https://ecothailand.regenbazaar.com) (mangrove restoration, on Celo).
- **2025:** [litepaper](https://github.com/Regen-Bazaar/Litepaper), [first demo](https://github.com/Regen-Bazaar/Demo-Regen-Bazaar), contract prototypes on Stellar, Starknet and Move, then [EVM contracts](https://github.com/Regen-Bazaar/contracts-evm) and a [web app](https://github.com/Regen-Bazaar/dapp) on Celo's test network during Celo Proof of Ship.
- **June 2026:** the lessons of those prototypes went into a new version on Celo Sepolia, a test network, with the scoring engine and the first purchases through the app.
- **September and October 2026:** public beta on three test networks, methodology v0.2, proof levels, and a partner share paid in the same transaction.
- **November and December 2026:** validator accounts, levels and badges, sign-in by email, new contracts with payment in USDC, their launch on Celo and Arbitrum One, and a new look for the app and the website.

## What we are working on

The first real impacts on Celo and Arbitrum One come next, and we keep fixing the steps where people get stuck. Validators can already withdraw a false claim. We plan to give them an AI summary of the evidence; the decision stays with the validator. The [roadmap](https://app.regenbazaar.com/roadmap) shows the order of everything after that.

## Repositories

- [**regenbazaar-core**](https://github.com/Regen-Bazaar/regenbazaar-core): the open-source core, with the smart contracts, the scoring formula and the methodology
- The other repositories hold the 2025 work and are kept for the record.

The app and the website are developed in private repositories.
