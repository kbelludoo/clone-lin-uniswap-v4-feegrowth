# clone-lin-uniswap-v4-feegrowth

Experimental LIN clone of Uniswap v4 `Pool.getFeeGrowthInside`
(uint64-scale leftover of the three-region fee-growth-inside formula).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** (`examples/uniswap_v4_feegrowth/`, `make uniswap-v4-feegrowth-proof`).

## What this is

Original LIN (`src/lin_uniswap_v4_feegrowth.lin`) plus a pointer-free C11 kernel eligible for `lin_from_c`. Current tick, tick bounds and fee-growth values are function arguments.

## What this is not

- Not mainnet uint256 Q128 Uniswap v4 getFeeGrowthInside wrapping-sub parity
- Yul assembly, mapping/storage ticks, Slot0 packed tick, `unchecked` wrapping subtraction, int24, CustomRevert, FixedPoint128.Q128 are **not executed**
- Position.update, LiquidityAmounts, SqrtPriceMath leftovers, FullMath, LiquidityMath, TickMath, TickBitmap, BitMath, LPFeeLibrary, ProtocolFeeLibrary, ParseBytes and SwapMath are cloned separately
- Wrapping below/inside/above and equal ticks fail-close
- Upstream Solidity is **hash-pinned, not vendored** (BUSL-1.1)

## Specified leftover

- Below range: `inside = lo - uo` (checked)
- Above range: `inside = uo - lo` (checked)
- In range: `inside = glo - lo - uo` (checked)
- Reconstruction identity: below `lo = inside + uo`; above `uo = inside + lo`; in-range `glo = inside + lo + uo`
- In-range glo=100 lo=10 uo=20 yields inside=70; below lo=50 uo=20 yields 30; above uo=50 lo=20 yields 30

## Upstream pin

- Repo: [Uniswap/v4-core](https://github.com/Uniswap/v4-core) `src/libraries/Pool.sol`
- Commit: `bea7f6d1c11cd5dc4f0d5151ffa37a1c239feee6`
- Blob: `65a77a20344b700c200ea4d81e1dca050cc5a647` SHA-256 `59c493035ad25d56f24a457e8b40d9d1e3784504b8ff13d171db1eb25c6f128e`

## Class

`EXPERIMENTAL` uint64-scale. No TVL or zk overclaim.
