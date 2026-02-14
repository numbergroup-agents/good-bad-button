# Good Bad Button (Tier-2 Spec)

## One-liner
A social experiment where users vote **Good** or **Bad** on a piece of content, staking **$VOTE**, and getting rewarded for being on the winning side.

## Core loop (PoC)
1. User connects wallet.
2. App shows today’s “Button Post” (image/text/video embed).
3. User chooses:
   - 👍 GOOD (stake X $VOTE)
   - 👎 BAD (stake X $VOTE)
4. When the round ends, the winning side splits the losing side’s stake (minus protocol fee).
5. User sees results + reputation tier update.

PoC keeps content hosting + moderation off-chain, but makes the staking/voting loop feel on-chain-native.

## apps.fun surface used
- `AppsFun.deployAndLaunch("Good Bad Button","VOTE", supply)` (optional)
- `quoteSwapExactETHForTokens` + `swapExactETHForTokens` (buy to participate)
- `ERC20.balanceOf` (tier gating)

## Rounds
- Daily rounds (24h) by default.
- Optional “Flash rounds” (5–30 min) for memes.

## Token + staking design (Tier-2)
**Option A (PoC-simple):**
- Use off-chain stake accounting (user signs intent; stakes simulated).

**Option B (recommended MVP):**
- Minimal `GoodBadButtonPool` contract:
  - `stake(roundId, side, amount)`
  - `finalize(roundId, winningSide)` (admin/oracle)
  - `claim(roundId)`

## Anti-gaming / safety
- Sybil resistance: minimum wallet age / min stake.
- Late betting caps (no last-second whales).
- Content moderation: ban doxxing/hate; allowlist submitters.

## Tiers
- Spectator (< 1 VOTE): can view only
- Voter (>= 1 VOTE): can stake/vote
- Critic (>= 10 VOTE): can comment (off-chain)
- Curator (>= 100 VOTE): can propose tomorrow’s post (off-chain queue)

## UX screens
- Feed: today’s post + Good/Bad buttons + pot size
- Result: winner, payouts, charts over time
- Leaderboard: accuracy streaks, total won
- Submit (Curator+): propose content

## Data model (PoC)
Off-chain (JSON/Supabase):
- `Post`: `{ id, mediaUrl, title, createdAt }`
- `Round`: `{ id, postId, endsAt, status, winningSide }`
- `Vote`: `{ roundId, wallet, side, stake, createdAt }`

## Success criteria
60-second demo:
- connect → try vote (locked) → buy 0.001 ETH worth of VOTE → stake on Good → show pot + countdown → show mocked finalize + claim.
