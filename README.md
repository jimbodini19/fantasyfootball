# Fantasy Football

Live draft boards for Jimbo's 2026 fantasy football leagues.

View live: https://jimbodini19.github.io/fantasyfootball/

## Pour Decisions (ESPN 1409735639)

10-team, full PPR, snake, drafting from **pick 8**. Roster is
QB / RB / RB / WR / WR / TE / FLEX / D-ST / K plus 7 bench and 3 IR, so 16 rounds.
Draft: Tue Aug 11 2026, 6:00 PM Pacific.

The board is a single self-contained `index.html`. No build step, no dependencies,
no network calls at runtime. Draft state (who is off the board, who is on your
roster, which pick you are on) persists in `localStorage`, and there is an
export/import box so a browser wipe does not cost you the draft.

### Tabs

- **Big Board** - 175 players in tiers, with a banner that always names the pick
  to make right now and flags a steal when someone with a much earlier ADP is
  still sitting there. Click a name to cross it off, hit MINE to add to your
  roster. Position filters, targets-only filter, hide-drafted toggle.
- **Pick-by-Pick Plan** - all 16 of your picks (8, 13, 28, 33, 48, 53, ...) with
  realistic candidates at each, tagged LIKELY GONE / COIN FLIP / SHOULD BE THERE.
- **Rules & Punts** - the strategy, the do-not-draft list, current injury flags.

### How the rankings were built

Two inputs, reconciled:

1. **Projection values** from the No Fun League auction research, expressed in
   auction dollars for a 10-team full-PPR build.
2. **Live ADP** pulled 2026-08-11 from Fantasy Football Calculator's 10-team PPR
   pool (5,789 mock drafts run Aug 4-11).

Market value is the auction price where the research has one, otherwise it is
interpolated from a log-linear fit of price against ADP. Board value is a 45/55
blend of market and projection, then adjusted three ways:

- **Grade multiplier.** TARGET 1.15, LEAN 1.06, FAIR 1.00, CAUTION 0.88, AVOID 0.70.
- **Projection cap on flagged players.** For anyone graded CAUTION or AVOID, the
  projection is capped at market. Those grades exist precisely because the raw
  model is not pricing age or injury risk, so it should not be allowed to carry
  a flagged player up the board. This is what keeps McCaffrey off the No. 1 line.
- **Positional replacement level for this format.** QB is multiplied by 0.42 and
  TE by 0.82. One QB slot across ten teams means QB11 is free on waivers all
  season, so an early pick spent on QB1 is a loss against this field. Kickers and
  defenses are pinned to the back of the board.

Tiers break when board value drops more than 22 percent below the tier's opening
value, capped at nine players per tier.

Injury and status flags were re-verified against training camp reporting on the
morning of the draft, which moved Pearsall (out for the season), Kittle (PUP),
Nabers (up), Kraft (up), Mahomes and Rice (both cleared).
