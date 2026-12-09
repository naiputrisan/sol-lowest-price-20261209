# Prediction: Solana's Lowest Price in the Next 24 Hours

[![make.fun](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)
[![Rank](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/naiputrisan/sol-lowest-price-20261209/rank.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)
[![Reward](https://make.fun/badge/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b/naiputrisan/sol-lowest-price-20261209/reward.svg)](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b)

A one-line prediction for [make.fun's "Prediction: Solana's Lowest Price in the Next 24 Hours" bounty](https://make.fun/bounty/u-hazel-puffin-53-prediction-solana-s-lowest-price-in-69a8448b): a single predicted lowest SOL price in USD for the next 24 hours, plus a few words on why.

## The call

> Lowest SOL in 24h: $56.40 — BTC was rejected at its high, SOL tracks it down through its 24h low to the next support.

The call is reasoned from a live CoinGecko snapshot taken at build time (2026-12-09 ~07:31 WIB): SOL $59.88 (+1.13% in 24h), BTC $47,422 (+0.64%), SOL's 24h range $58.68–$61.09. BTC was turned away at its recent high, SOL moves with BTC, so SOL gives back its bounce, slips under its 24h low and finds the next support a few dollars below it — a bold, checkable dip of about six percent, not a timid haircut.

## Run

```sh
python3 main.py
```

`main.py` writes the single prediction line to `/output/entry.txt` (falling back to `./output/entry.txt` when `/output` does not exist). The price snapshot is baked into the program as a constant — it makes no network calls at run time, so the output is fully deterministic.

## Referral

Use referral code `yrjfqw9z` when you join make.fun.
