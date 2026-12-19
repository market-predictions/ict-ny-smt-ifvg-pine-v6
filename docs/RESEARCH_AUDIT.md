# Research baseline audit — 2026-12-19

Original Pine blob: `164ce8af427e330949af1a8cc6883f0236117fa8` (main unchanged).

## Findings
- P1: flat-state reset erases entry parameters before next-tick market fill. Candidate preserves state on signal bar and attaches initial brackets.
- P1: quantity ignores futures point value and currency conversion.
- P1: explicit commission/slippage assumptions absent.
- P2: SMT validity refreshes on repeated raw conditions; correlated extrema sampled at main pivot, not independently confirmed.
- P2: HTF structure filter is a weak range condition; HTF must exceed chart timeframe.
- P2: retrace is a market-entry signal, not a limit fill.
- P1: TP1 touch is not confirmed execution; repeated TP1 submission may distort partial exits.
- P2: no explicit independent liquidity sweep when SMT disabled; FVG age before inversion unbounded.

## Candidate limitations
Static patch only, not compiled or backtested. Simultaneous signals now prioritize long, an explicit provisional policy requiring review. Initial brackets use signal-close prices, not fill-relative R. Remaining P1 findings block performance claims.

## Research gates
1. Verify Pine compilation and order lifecycle, including same-bar exits and gaps.
2. Define instrument sizing, spread, fees and slippage; verify against independent simulator.
3. Freeze data provenance, chronological development/holdout split and baseline.
4. Test SMT, IFVG and HTF incremental value with comparable opportunity sets; report trade counts, expectancy, uncertainty and costs.
5. Reject unsupported edge; no live deployment.

## Changelog
v0.1.1: pending-state preservation and initial brackets; provisional long precedence. No signal optimization. Next: verify execution and address remaining P1 findings.
