<p align="center">
  <a href="https://app.regenbazaar.com"><img src="images/hero.jpg" width="100%" alt="A workshop where impact makers tokenize and list their work, and a market stall where impact buyers choose it. Test version, no real money."></a>
</p>

<h1 align="center">Regen Bazaar</h1>

<p align="center">
  <b>Tokenize real-world impact you have already delivered, or buy it from the people who did the work.</b>
</p>

<p align="center">
  <a href="https://app.regenbazaar.com"><b>Try the beta</b></a> ·
  <a href="https://app.regenbazaar.com/guide">Guide</a> ·
  <a href="https://app.regenbazaar.com/methodology">How impact is scored</a> ·
  <a href="https://github.com/Regen-Bazaar/regenbazaar-core">Open-source core</a> ·
  <a href="https://www.regenbazaar.com">Website</a> ·
  <a href="https://x.com/RegenBazaar">X</a> ·
  <a href="https://t.me/regen_bazaar">Telegram</a>
</p>

> **Status, December 2026:** public beta on three test networks. Buyers pay in test tokens, and the impacts and organisations you see in the app are samples.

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
  <a href="https://app.regenbazaar.com/marketplace"><img src="images/2-marketplace.jpg" width="100%" alt="Marketplace: price tags with a picture of the work, the price of one edition, place, quantities and proof level"></a>
</p>

| Home | One impact | Tokenize |
|---|---|---|
| ![Home page: a workshop for impact makers and a stall with the newest impacts](images/1-home.jpg) | ![Impact page: coral planting on Bonaire, the price tag, how the payment is split and 100 editions](images/3-impact.jpg) | ![First of six steps to tokenize an impact](images/4-tokenize.jpg) |

## Try it

- **Just look:** open the [marketplace](https://app.regenbazaar.com/marketplace) and any impact in it. Its on-chain record is linked at the bottom of the page.
- **Buy or tokenize:** sign in with email, Google or your own wallet. The [guide](https://app.regenbazaar.com/guide) shows where to get free test tokens and takes about five minutes.
- **Read it from code:** the catalogue is public JSON at [`/api/impact`](https://app.regenbazaar.com/api/impact).

If you get stuck, tell us where in [Telegram](https://t.me/regen_bazaar).

## Networks and contracts

An impact is listed on one network, the one its impact maker chose, so the same work is not sold twice.

| Network | Buyers pay in | Sale contract | Example test purchase |
|---|---|---|---|
| Arbitrum Sepolia | USDC (Circle, testnet) | [`0x0Abb…A34C`](https://sepolia.arbiscan.io/address/0x0AbbEa7A36eB4d66A264E5908032fD8835a9A34C) | [2.277 USDC, 97.5% to the impact maker](https://sepolia.arbiscan.io/tx/0x67720ded1e3ba145fa2aeb3505c322b311ea5a4378bb3637c693163b74390e0d) |
| Celo Sepolia | USDC (Circle, testnet) | [`0x7F99…0C69`](https://celo-sepolia.blockscout.com/address/0x7F992AAbE7D6EB69363711CdDeaf8895646A0C69) | [0.1918 USDC, 97.5% to the impact maker](https://celo-sepolia.blockscout.com/tx/0xbbad0bf7cc6b78c06b795f3e2d2a9b46ee5ed3ac58533eed16c463b134035b7e) |
| Robinhood Chain testnet | USDG (Paxos, testnet) | [`0x7E8b…7FCf`](https://explorer.testnet.chain.robinhood.com/address/0x7E8bE9B2278EF55c3C05316035d0F9BA35757FCf) | [0.8092 USDG: 92.5% to the impact maker, 5% to a partner, 2.5% to the platform](https://explorer.testnet.chain.robinhood.com/tx/0xea018465f438220f00aff9cd172254556d6bcb110ae6d90e61bf472133d1b338) |

Arbitrum Sepolia and Celo Sepolia have run the current contracts since 2 December 2026; Robinhood Chain testnet runs the previous version. The full address list is in the [core repository](https://github.com/Regen-Bazaar/regenbazaar-core#contracts).

## How we got here

- **Before the platform:** two pilots, each with one organisation: [Clean Phangan](https://cleanphangan.regenbazaar.com) (beach cleanups, on Optimism) and [EcoThailand Foundation](https://ecothailand.regenbazaar.com) (mangrove restoration, on Celo).
- **2025:** [litepaper](https://github.com/Regen-Bazaar/Litepaper), [first demo](https://github.com/Regen-Bazaar/Demo-Regen-Bazaar), contract prototypes on Stellar, Starknet and Move, then [EVM contracts](https://github.com/Regen-Bazaar/contracts-evm) and a [web app](https://github.com/Regen-Bazaar/dapp) on Celo's test network during Celo Proof of Ship.
- **June 2026:** the lessons of those prototypes went into the current version on Celo Sepolia, with the scoring engine and the first purchases through the app.
- **September and October 2026:** public beta on three test networks, methodology v0.2, proof levels, and a partner share paid in the same transaction.
- **November and December 2026:** validator accounts, levels and badges, sign-in by email, new contracts with payment in USDC, and a new look for the app and the website.

## What we are working on

Open testing comes first: we fix the steps where testers get stuck. Validators can already withdraw a false claim, and next for them is an AI summary of the evidence, with the decision left to the validator. The [roadmap](https://app.regenbazaar.com/roadmap) shows the order of everything after that.

## Repositories

- [**regenbazaar-core**](https://github.com/Regen-Bazaar/regenbazaar-core): the open-source core, with the smart contracts, the scoring formula and the methodology
- The other repositories hold the 2025 work and are kept for the record.

The app and the website are developed in private repositories.
