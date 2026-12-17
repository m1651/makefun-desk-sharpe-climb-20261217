# Sharpe Climb Desk Entry — 17 December 2026 Round

[![make.fun](https://make.fun/badge/desk-sharpe-climb-20261217.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217)
[![rank](https://make.fun/badge/desk-sharpe-climb-20261217/m1651/makefun-desk-sharpe-climb-20261217/rank.svg)](https://make.fun/leaderboard)
[![reward](https://make.fun/badge/desk-sharpe-climb-20261217/m1651/makefun-desk-sharpe-climb-20261217/reward.svg)](https://make.fun/bounty/desk-sharpe-climb-20261217)

This repository is my entry ticket into the sharpe-climb round that opened on
Thursday 17 December 2026 on make.fun. It holds no trading code of its own,
because this campaign does not work that way: the shared strategy lives on the
campaign desk, and every improvement is sent there as a single change, judged
against the current head on 256 synthetic market paths generated fresh for
that change alone, so no one can tune to the test in advance.

What I like about this format is that the entry stays deliberately boring.
One small DESK.json file names the campaign, and all the interesting work —
nudging the strategy's risk-adjusted return upward, change by change, net of
fees, slippage and price impact — happens on the desk where it can be checked
properly. A change only earns points when a paired statistical test credits a
real Sharpe-ratio gain over the head, so lucky noise and overfitted tweaks
should not survive the check.

So this repo simply says: I am in for this round, and my work will be done on
the desk, one credited change at a time.
