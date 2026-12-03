# Forexizer Calculator

Cross-platform position sizing for traders managing multiple accounts and asset classes.

> Commercial product. This repository is a public product and engineering case study; production source code remains private.

<p align="center">
  <a href="https://forexizer.app/calculator">
    <img src="https://www.forexizer.app/img/552shots_so.png" alt="Forexizer Calculator on three mobile screens" width="760">
  </a>
</p>

## The problem

Funded traders often calculate the same trade across accounts with different balances, currencies, risk limits, and contract specifications. Doing that manually during live markets is slow and error-prone.

Forexizer stores each account's specifications and calculates position sizes across forex, indices, commodities, and cryptocurrencies in one pass.

## What I built

- Position sizing across multiple trading accounts and asset classes
- Account-specific balances, currencies, risk settings, and contract sizes
- Automatic currency conversion and pip-value calculations
- Calculation history and cross-device account transfer
- Subscription access and customer self-service
- iOS, Android, and Apple-silicon macOS releases
- Backend services for exchange rates, synchronization, and account management

I designed, built, deployed, and maintain the product end to end.

## Engineering

| Area | Technology |
| --- | --- |
| Application | React Native, Expo, TypeScript |
| Navigation and UI | Expo Router, React Native Reanimated |
| Data and state | TanStack Query |
| Backend | Node.js, Express, MongoDB |
| Platform security | Expo SecureStore |
| Subscriptions | RevenueCat |
| Distribution | Apple App Store, Google Play Store |

The calculation layer is shared and contract-checked across supported platforms. Network-backed data is cached so position sizing remains fast while external exchange-rate usage stays within a small API budget.

## Outcomes

- 700+ downloads across iOS, Android, and macOS
- Premium subscription tier in production
- Multi-platform releases from one maintained product
- Live exchange-rate architecture designed for low cost and resilience

## More

For journaling, live sync, and review, see [Forexizer Journal](https://github.com/matteodevenuto/forexizer-journal).


[Product page](https://forexizer.app/calculator) · [Full case study](https://matteodevenuto.com/projects/forexizer) · [Video demo](https://www.youtube.com/watch?v=URG3n68VCOc)

For technical context, read [How I Run Live Exchange Rates on a Cheap API Tier](https://matteodevenuto.com/blog/2026/how-i-run-live-exchange-rates-on-a-cheap-api-tier) and [The Bug That Locked Out Paying Customers](https://matteodevenuto.com/blog/2026/the-bug-that-locked-out-paying-customers).

## Repository scope

This repository contains public documentation only. Private source, infrastructure details, credentials, customer information, and proprietary calculation rules are intentionally excluded.
