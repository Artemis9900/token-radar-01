# Token Launch Radar — Methodology (radar-2)

This document explains, step by step, how the radar-2 model turns a sealed snapshot of the DeFi landscape into a ranked board of protocols that have not launched a token yet, and what each number on that board means.

The entry was built for token-radar-01, "Build the best token launch radar" ($1,325 prize, free entry, deadline 2026-12-14T10:00:00Z). The board it produces lives in the entry repository at github.com/Artemis9900/token-radar-01.

## 1. What this radar does

The radar answers one question: of all the protocols that exist today, which ones are most likely to launch a token, and what would that launch be worth?

It does not predict a launch date, and it does not promise that any protocol will launch at all. It ranks the candidates by an implied launch value — an estimate of what a token launch would be worth if it happened — so that a reader can focus on the small set of protocols where a launch would matter most.

The board is built from a single frozen snapshot, not a live feed. Every number on it can be recomputed from that snapshot and the rules in this document, and the verification section at the end lists the checks that confirm the board is exactly what the rules produce.

## 2. The data: a sealed snapshot

The only input is a sealed DefiLlama snapshot dated 2026-11-14. It covers 758 protocols.

"Sealed" matters: the snapshot was fixed before the board was built, so no protocol's later growth, later launch, or later token can leak into the ranking. The board is a picture of the world as it stood on 2026-11-14.

Each protocol in the snapshot carries the fields the model needs: its total value locked (TVL), its 7-day TVL change, its age, the chains it runs on, its category, and whether a token already exists for it. Protocols missing a field the model needs are handled by explicit fallbacks, not by guessing — the most important fallback is the unknown-age prime factor described in section 5.

Nothing outside the snapshot is used. There are no live prices, no social signals, no fundraising news, and no manual overrides. If a fact is not in the snapshot, it is not in the board.

## 3. From 758 protocols to 198

The pipeline has three stages: exclude, score, rank.

Exclusion comes first. A protocol that already has a token, or that is really a wrapper, a staked version, or a bridge of something that already trades, is not a launch candidate. Section 4 lists every exclusion rule.

Scoring comes second. Each surviving protocol gets one number, its implied launch value, from the formula in section 5.

Ranking comes third. Survivors are ordered by implied value, highest first, and given ranks 1 through 198. The ranking is strict: no ties are broken by hand, and the implied value decreases monotonically down the board — rank 2 is always worth less than rank 1, rank 3 less than rank 2, and so on.

The result is 198 pre-token protocols. They are the board.

Two other groups are worth naming so nobody mistakes them for candidates. First, 40 protocols form a watchlist — the set of well-known names a reader would expect to see — and all 40 of them appear on the board, at ranks 1 to 65. The watchlist is a coverage check, not a boost: being on it earns a protocol nothing, it only confirms that the exclusion rules did not throw out a genuine candidate by mistake. Second, 24 protocols that already have a token are listed separately, with their market capitalisation, and are excluded from the ranking entirely. They are shown for context only; a protocol with a live token cannot "launch" one.

The total implied value across all 198 ranked protocols is $4.43 billion. That is the size of the opportunity the board describes, under the model's assumptions.

## 4. Exclusion rules

A protocol is excluded from the board if any one of the following applies. The rules are applied in the order listed, and a protocol excluded by an early rule is never re-examined by a later one.

### 4.1 No token record

A protocol must have no token recorded against it in the snapshot. Any protocol with a token — live, trading, or merely recorded — is out. This is the first and broadest rule, and it is what separates the 198 candidates from the 24 live-token protocols listed separately.

### 4.2 No version-number suffix

A protocol whose name carries a version-number suffix is treated as a variant of another protocol, not as a standalone candidate. Versioned deployments (a "v2" or "v3" of something that already exists) do not get their own launch; the launch, if any, belongs to the underlying protocol.

### 4.3 Not a Bridge or Liquid Staking (or similar) category

Protocols in the Bridge, Liquid Staking, and similar infrastructure categories are excluded. Their value comes from moving or staking other assets, and they do not fit the launch pattern the radar is built to find. The category test uses the snapshot's own category field.

### 4.4 Not a wrapped, staked, or bridged product

A protocol that is a wrapped, staked, or bridged version of an asset that already trades is excluded, even if it has no token record of its own. Such products inherit their economics from the underlying asset; there is no independent token to launch, and counting them would double-count the same value.

### 4.5 Not an exchange product

Exchange products are excluded. A decentralised exchange, or a product of one, already has its own token economics in most cases, and where it does not, its value is tied to trading volume rather than to a future launch.

The exclusion rules were checked against the final board: zero violations. No wrapped, staked, bridged, or exchange product appears among the 198, and no protocol on the board carries a token record or a version-number suffix.

## 5. Implied launch value

Every ranked protocol gets a single number, its implied launch value, from one formula:

    implied = TVL x 0.25 x growth multiplier x prime factor x chain multiplier

Each factor has a plain meaning, and each one is bounded so that no single input can dominate the result.

### 5.1 Base: TVL x 0.25

The starting point is the protocol's total value locked, multiplied by 0.25. The model assumes that a launch is worth a quarter of the value the protocol already holds: the TVL is the best available measure of how much economic activity the protocol has attracted, and a quarter of it is the model's standing assumption for how much of that value a token launch could capture. A protocol with twice the TVL starts with twice the implied value, all else equal.

### 5.2 Growth multiplier: recent momentum, damped

The growth multiplier rewards protocols whose TVL is growing and penalises ones whose TVL is shrinking, but gently. It is built from the protocol's 7-day TVL change:

- First, the 7-day change is clamped to the range -50% to +100%. A protocol that doubled in a week is treated as if it grew 100%; one that lost more than half its TVL is treated as if it lost 50%. Clamping stops a single wild week from deciding the ranking.
- Then the clamped change is multiplied by a weight of 0.6, and the result is added to 1.

So a protocol with a flat week gets a multiplier of 1.00, one that grew the full clamped 100% gets 1.60, and one that fell the full clamped 50% gets 0.70. The weight of 0.6 is the model's way of saying that a week of momentum is informative but not decisive: it moves the value by at most 60% in either direction.

### 5.3 Prime factor: age and readiness

The prime factor captures how "ready" a protocol is to launch, as a function of its age:

- Under 90 days old, the factor is 0.70. A very young protocol has not yet proven it can survive, so its launch is discounted.
- From 90 days to 3 years, the factor rises from 0.70 to 1.00. A protocol that has operated for years has demonstrated staying power, and its launch is valued at full weight.
- After 3 years, the factor decays back toward 0.75. A protocol that has existed for a very long time without launching is, by that very fact, less likely to launch now; the model discounts it gradually rather than dropping it outright.
- If the protocol's age is unknown, the factor is 0.85 — a neutral value between the young-protocol discount and full weight, chosen so that missing data neither rewards nor punishes a candidate.

### 5.4 Chain multiplier: breadth, capped

The chain multiplier rewards protocols that run on more than one chain: each additional chain adds 2% to the multiplier, capped at 1.10. A single-chain protocol gets 1.00; a protocol on three chains gets 1.04; a protocol on six or more chains gets the cap of 1.10. The cap matters: breadth is a real signal — a multi-chain protocol has more users and more surface area for a launch — but beyond six chains the marginal signal is small, and the model refuses to let chain count dominate the score.

### 5.5 Worked example (illustrative inputs)

To show how the factors combine, take a hypothetical protocol with a TVL of $100M, a 7-day change of +20%, an age of 2 years, and a presence on 3 chains:

- Base: $100M x 0.25 = $25M.
- Growth multiplier: 1 + 0.6 x 0.20 = 1.12, giving $28M.
- Prime factor: at 2 years old the protocol is on its way from 0.70 toward 1.00, so the factor is between the two — say roughly 0.90 for illustration — giving about $25.2M.
- Chain multiplier: 3 chains means two extra chains, so 1 + 0.02 x 2 = 1.04, giving a final implied value of about $26.2M.

The exact prime factor for a given age comes from the model's age curve; the numbers above are illustrative. The point of the example is the shape of the calculation: a large TVL sets the scale, and the three multipliers adjust it by bounded amounts that can each move the result by tens of percent but never by orders of magnitude.

## 6. The ranking

Ranks 1 to 198 are assigned by implied value, highest first. The ranking is continuous — there are no gaps — and the implied value decreases monotonically from rank 1 to rank 198.

The top of the board:

- Rank 1: Steakhouse Financial, $624M implied value.
- Rank 2: Sentora Curator, $589M implied value.
- Rank 3: Gauntlet, $375M implied value.

The top three alone account for about $1.59 billion of the $4.43 billion total, which is typical of a launch market: a small number of large, established protocols dominate the value, and a long tail of smaller candidates follows. The board's job is to make that shape visible, not to flatten it.

## 7. Farm plans

Every ranked protocol carries an 8-step farm plan: the concrete steps a reader would take to position for that protocol's launch, with a cost and a time estimate for each step.

The steps are derived from the protocol's own attributes — its category, its chains, its TVL, and its age — so two protocols in different categories get genuinely different plans rather than the same generic list. Every plan on the board is exactly 8 steps long, and every step is between 20 and 600 characters: long enough to be actionable, short enough to read at a glance.

A farm plan is a positioning guide, not investment advice. It describes what interacting with the protocol would involve; it does not claim that a launch will happen or that farming will be rewarded.

## 8. The dashboard

The board is presented as a web dashboard with a dark design. Its features:

- Header statistics summarising the board: how many protocols are ranked, their total implied value, and the coverage of the watchlist.
- A Top-10 spotlight for the largest candidates.
- Search, plus filters by category and by chain, plus a watchlist toggle that narrows the board to the 40 watchlist protocols.
- Pre-token and live tabs: the ranked candidates on one tab, the 24 protocols that already have a token on the other, so the two groups are never confused.
- A sortable table of all 198 ranked protocols.
- A detail modal for every row, showing the model's breakdown for that protocol, a recompute check that re-derives its implied value from the snapshot figures, and its 8-step farm plan.
- A methodology section (this document) and hash routing, so any view of the board — a filtered list, a single protocol's detail — can be linked to directly.

The dashboard is self-contained: its files contain no http(s) references, so the board renders identically offline and cannot leak or fetch data at view time.

## 9. Verification

The board was checked in the following ways, and each check passed:

- Determinism: the entrypoint was run twice independently, and the two runs produced byte-identical output.
- Independent recomputation: a separate Python recomputation of all 198 implied values matches the board exactly.
- Ranking integrity: ranks 1 to 198 are continuous, and implied value decreases monotonically down the board.
- Farm plans: every plan is exactly 8 steps, and every step is between 20 and 600 characters.
- Watchlist coverage: all 40 watchlist protocols are present on the board, at ranks 1 to 65.
- Exclusion rules: zero violations in the final board.
- Dossier size: the generated dossier is 644,054 bytes, under the 1,572,864-byte cap.
- Self-containment: the dashboard files contain no http(s) references.
- Screenshots: each of the board's screenshots is at most 512 KiB.

## 10. Limitations

The model is deliberately narrow, and its limits are worth stating plainly:

- It only sees what the snapshot sees. A protocol that launched, grew, or collapsed after 2026-11-14 is invisible to it.
- TVL is a proxy, not a value. A protocol can hold a lot of value without ever launching a token, and a small protocol can launch a large one. The 0.25 base factor is an assumption, not a measured constant.
- The age curve is a judgement call. The 0.70 starting point, the rise to 1.00 at 3 years, and the decay toward 0.75 are chosen to reflect how launches usually behave; they are not fitted to data.
- The model has no view of teams, fundraising, governance, or community. Two protocols with identical snapshot figures get identical scores even if their real prospects differ.
- A high implied value is not a prediction. It is a ranking device: it says where a launch would matter most if it happened, not that it will happen.

## 11. Reproducing the board

The board is reproducible from the sealed snapshot and the rules above. Running the entrypoint twice gives byte-identical output, and the independent Python recomputation confirms that the 198 implied values follow from the formula in section 5. The detail modal's recompute check lets any reader verify a single protocol's number without re-running the whole pipeline.

That is the whole model: one snapshot, five exclusion rules, four multiplicative factors, and a strict ranking. Everything on the board follows from those pieces, and nothing else was added.

## 12. How to read the board

The board is most useful when it is read as a shortlist, not as a leaderboard to be followed blindly. A few habits make it more useful:

- Start at the top, but do not stop there. The top ten are the largest opportunities, and they are also the most obvious ones. The middle of the board — ranks 30 to 100 — is where a careful reader finds candidates the crowd has not priced in yet.
- Read the detail modal before acting on a rank. Two protocols can sit next to each other for very different reasons: one may be large and slow-growing, the other small and fast-growing. The model breakdown shows which factor is doing the work, and the recompute check shows that the number is what the formula produces.
- Use the filters to narrow by what you can actually do. A protocol on a chain you do not use, or in a category you do not understand, is not a better opportunity for you just because it ranks higher.
- Treat the farm plan as a checklist of interactions, not as a promise of a reward. Its cost and time estimates are there so you can decide whether positioning is worth your effort; they are not a forecast of what you will receive.
- Check the live tab before you farm anything. If a protocol has already launched, it belongs on the live tab, and farming it for a launch that has already happened is wasted effort.

When two protocols have nearly equal implied values, the model does not try to separate them. A difference of a few percent is well within the error of every assumption in section 5 — the 0.25 base factor, the 0.6 growth weight, the age curve — so the board treats near-neighbours as effectively tied. The ranking is strict only in the sense that it never reorders two protocols by hand; it is not a claim that rank 47 is meaningfully better than rank 48. Readers should treat small gaps as noise and large gaps as signal.

The board ranks opportunities. It does not remove the need for judgement, and it is not a substitute for doing your own research on a protocol before interacting with it.

### Document history

This methodology was written for the token-radar-01 entry alongside the radar-2 model itself. If the model changes, this document changes with it; a board built from different rules would need a different methodology.
