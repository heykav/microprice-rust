# I built a micro-price model. On real data, it was a coin toss whether it beat the simplest guess.

*A plain-English write-up of what MicroPrice-Rust found on real market data.
Draft for a possible essay; not published anywhere. Every number comes from
the reports in [`results/`](../results/) and the README's "Real-data result"
section.*

## The idea

A market shows two prices: the best price someone will pay (the bid) and the
best price someone will sell at (the ask). The usual guess at the "true"
price is halfway between them: the **mid**.

The mid ignores something you can see. If a lot of size is waiting to buy and
very little is waiting to sell, the sell side is about to run out and the
price will probably tick up. A better guess should lean toward the ask.

The simplest way to lean is the **weighted mid**: slide from the bid toward
the ask in proportion to how much of the waiting size is on the buy side. One
line of arithmetic.

The **micro-price** (Stoikov, 2018) is the careful version of the same idea.
Sort each moment into a "state" (how lopsided the queues are, how wide the
gap is), learn from history how states lead to each other and to price
moves, and solve for the expected price change from each state. It sounds
like it should win. I built it in Rust, with tests that check the maths
against a worked example done by hand.

## How I tested it, and why it was set up that way

Before running anything on real data, I wrote down the test and committed it
to the repository: which data, which split, which settings, which single
number decides the result, and what counts as a win. The point was to make it
impossible to tune the test after seeing the answer.

- **Data:** Binance's free public archive of every change to the best bid and
  ask on its crypto futures. Bitcoin, Ether and XRP, on four days in early
  2024: 10 files in all, each with millions of quote changes.
- **Split:** for each file, the first 70% trains the model, the last 30%
  tests it. Time order is kept, so the model never sees the future.
- **The deciding number:** how far off each guess is from the mid 10 quote
  changes later, measured as mean squared error. The model "wins" only if it
  beats the plain mid and the uncertainty range around the difference is
  entirely on the winning side.

## What happened

**The first file: a clear loss.** On Bitcoin, 15 January 2024, the model was
worse than the plain mid, and worse than the weighted mid too.

**Nine more files, same rules: a split decision.** On three days each for
Bitcoin, Ether and XRP, the model beat the mid on 5 and lost on 4. Counting
the first file, that is 5 wins and 5 losses out of 10. Not one result was
close enough to call a draw; each day was clearly one way or the other, and
which way flipped from day to day, even for the same coin.

**On a simpler measure, it lost every time.** Using plain average distance
(mean absolute error) instead of squared error, the mid was closer than the
model on all 10 files. Squared error punishes big misses hardest, so the
model seems to help on the rare big moves and hurt on the many quiet
moments, where it confidently leans while the price stays put.

**The signal is real, but the one-liner already has it.** The lopsidedness of
the queues called the direction of the next price move right 80 to 94% of the
time. But on Bitcoin and Ether the weighted mid got the direction right just
as often, to within 0.2 percentage points. Only on XRP did the model add
something, about 2 points.

**A later look at whole days tilts it, a little.** After the official test,
I re-ran the same nine files using the whole day instead of the first 5
million quotes. This was not part of the plan written in advance, so it does
not count as the result. On whole days the model beat the mid on squared
error 6 times, lost 2 and drew 1, and beat the weighted mid 8 times. But on
plain average distance it still lost on every single file. More data seems
to help it on big moves, never on the quiet majority.

## Why it might have failed

My best guess, which I have not tested: the model answers "where will the
price be after it next changes?" The test asks "where will it be after 10
quote changes?" Most of the time the price has not changed yet after 10
updates, so a non-zero lean is just error. On the first file the model's
largest lean was about 5 ticks, far too big for that horizon.

That explanation fits the numbers but it is a story told after the fact.
Whether the model wins on a given day, and why, is still unknown.

## Things that went wrong along the way

- **I almost duplicated work.** While preparing this, I started rebuilding a
  real-data evaluator from an out-of-date copy of the code, and only found
  the existing, pre-registered one when I tried to merge. I threw my version
  away and re-ran everything through the pre-registered one, so these results
  follow the rules written in advance.
- **Synthetic data was no help.** Before any of this, the model had only seen
  fake data from my own generator, where it also lost. That told me nothing
  about real markets, because the generator did not link price moves to queue
  sizes at all.

## Why this matters

It is easy to build something elaborate, test it on data you made up, and
believe it works. The honest test is real data, a fair split in time, a
deciding number fixed in advance, and a comparison against the dumbest thing
that could possibly work. Here the dumbest thing, the plain mid, held its own:
the model won half the time on one measure and never on the other. That is
worth knowing before anyone builds trading decisions on the fancier number.

## What this does not show

Ten files, two months, one exchange, crypto only, and only the first 5
million quotes of each day (between 3.6 and 14 hours of trading). One model setup,
fixed in advance and never tuned. No trading costs. It does not show that
micro-prices are useless in general; it shows that this one, tested this way,
was not reliably better than the mid.
