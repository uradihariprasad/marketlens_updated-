# Dynamic Support / Resistance scoring update — CVD excluded

## Scope

This update removes Delta/CVD from the unified S/R strength score because a dependable, directly accessible CVD feed is not available for this scoring decision. The S/R score uses only existing project inputs: structural zones, option-chain OI/premium calculations, current quote depth and verified price reactions. It adds no Futures OI feed/engine, no new indicators and no provider requests. CVD-related functionality elsewhere in the application is not removed; it simply has **zero weight in this unified S/R score**.

## Configured 100-point model

| Input | Weight | Rationale |
|---|---:|---|
| Options total OI concentration | 5% | Existing position concentration; not directional by itself |
| 2-minute OI + premium posture | 16% | Rapid positioning signal for scalping |
| 5-minute OI + premium posture | 19% | Highest individual weight; confirms short-term positioning persistence |
| 15-minute OI + premium posture | 8% | Broader context and noise filtering |
| Session cumulative OI, with fast writer confirmation | 5% | Counts session build only when 2m/5m premium posture confirms writing |
| Strike migration | 5% | Contextual movement of premium-confirmed writing concentration |
| Live market depth | 14% | Fresh two-sided bid/ask quantities; only used for a level within max(1 ATR, 0.1% of spot) |
| Structural / profile context | 10% | Existing swings, previous-session levels, VWAP and approximate profile confluence |
| Verified price reactions | 18% | Actual historical bounce/rejection at the zone |
| **Total** | **100%** | |

Options-related inputs total 58%. CVD/Delta contributes 0%; its former 10% has been redistributed to 2m OI+premium (+1), 5m OI+premium (+1), 15m OI+premium (+1), market depth (+2), structural/profile context (+2), and verified price reactions (+3).

Premium is already embedded in each OI+premium posture classification and is not awarded a second independent bonus.

## Calculation and display

Each available factor is normalized to 0–100. Its configured weight is applied. The final score is the weighted average over valid components only:

`final score = sum(component_score × configured_weight) / sum(available_configured_weights)`

`coverage = sum(available_configured_weights)`

Unavailable components are excluded, not treated as zero. The UI exposes each factor's component score, original configured weight, effective weight after missing-data normalization, points contributed to the final score, raw evidence, and total data coverage. CVD/flow is not shown as a scoring component. The displayed contribution points add up to the final score, subject to rounding.

## Strength and behaviour are separate

Strength label:
- STRONG: price-confirmed, coverage >=65, score >=80
- MODERATE: price-confirmed, coverage >=65, score >=60
- WEAK: price-confirmed, coverage >=65, score >=40
- VERY_WEAK: price-confirmed, coverage >=65, score <40
- LOW_COVERAGE: price-confirmed but coverage <65
- UNCONFIRMED: no qualifying price confirmation

The state badge separately reports STRENGTHENING, WEAKENING, breakout risk or breakdown risk. Thus a strong level can simultaneously be strengthening or weakening. An OI-only candidate is never labelled STRONG before price confirmation.

## Data limitations

- Top-of-book depth is displayed liquidity, not executed buying/selling; it can change quickly and may be unavailable for index instruments.
- OI/premium positioning labels are candidates, not proof of trader identity or intent.
- CVD is excluded from this score; any CVD shown elsewhere remains an estimated proxy unless a trade-level aggressor-side feed is available.
- The current unified pipeline does not consume Futures OI or option Greeks as separate scoring inputs. No new Futures implementation was added, per request.
- Scores are confluence measures, not calibrated probabilities. The weights and thresholds require historical out-of-sample validation before being treated as production-grade.
