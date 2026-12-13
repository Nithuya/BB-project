# Structure of the Wily Coyote counter (research notes)

Notes on `tickIter n` (the core target IteratesSafe, WC-133), from computer experiments,
2026-12-13. Nothing here is proved. Reproduce with `tools/iterate_ticks.c`.

## Facts observed (n up to 2,097,152)

- **No iterate is dangerous** up to n = 2²¹. The word is then 70 cells long; length ≈ 4.8·ln n ≈ 3.3·log₂ n.
- **It is a binary counter at the low end.** Each tick acts like n ↦ n + 1 on the low digits:
  - the first ~2j cells determine n mod 2ʲ, and n mod 2ʲ determines the first ~2j cells;
  - cells 2 and 3 are the two lowest bits of n (cell = 1 for bit 1, 2 for bit 0);
  - the depth where the tick's scan dies follows the 2-adic digits of n: depth 3 on exactly ¼ of ticks, 4 on ⅛, 6 on 1/16, 8 on 1/32.
- **Digits are alternating pairs.** At n = 2ᵏ − 1 the word starts `111` followed by `(21)…`; the carry turns it into `122(12)…`. Long alternating runs are never dangerous: the danger automaton dies within 4 cells on `1212`.
- **But it is not a finite-state encoding of n.** The number of distinct "continuation behaviours" (Myhill–Nerode-style states) of the map n ↦ word grows by about 30 per binary digit (12, 20, 30, 46, 67, 103, 134, 167, 197 at levels 3–11). The layout depends on markers that move over time.
- **Blocks and markers.** From n ≈ 2¹³ the low alternating block stops growing at about cell 31; higher digits sit beyond markers (`222`, `111` patterns) in an irregular high part.
- **Deep ticks drive a slow high-level process.** Only ticks whose scan reaches the high end can change it, and only they can create danger. There are about 4 per doubling of n (7 up to 2⁴, 39 up to 2¹², 79 up to 2²¹). Each rewrites the high part irregularly; see `macro` lists in the experiments.

## The cell picture (WC-141 to WC-145)

Information in a tick only flows left to right, so a tick is a chain of identical one-cell
machines (`cellStep` in Targets.lean). Each cell receives one signal per tick (nothing; the
scan arriving in automaton state 0, 1 or 2; the scan died on the previous cell; make j new
cells), updates its value and passes one signal on. Consequences, all checked numerically:

- From cell 3 on, each cell's stream of signals is one fixed function of the previous
  cell's stream (`cellOut`). The counter is a single stream map iterated over cells.
- Every stream becomes periodic with a power-of-two period, from about the time the cell is
  created: periods 4, 8, 8, 16, 32, 32, 32, 64, 128, … up to 2048 for cell 24.
- Danger happens only at the right edge: the first signal to reach a blank cell. It is
  always arrive 0 (creates `2`), arrive 1 (creates `1 1 2 2`) or died (creates `2 2`), never
  arrive 2. The last created cell is a 2 and flips whenever the scan dies just before it, so
  the danger condition is a parity of those flips.
- Each cell is reached less often than the one before (about 20% fewer events per cell).
  Run-length compression of a cell's events gives only about a factor 3, so "bounded
  information" is not yet visible in this encoding.

Reproduce with `tools/cell_streams.c`.

## What this suggests

The low part is a provably safe binary counter. The open problem is the **high-level process**: the sequence of high parts at deep ticks. It advances about 4·log₂ n times and looks Collatz-like rather than structured. A proof of IteratesSafe likely needs a description of that process, or an invariant on high parts that every deep tick preserves (DeepTicksSafe, WC-118).

Next experiments worth doing: extract the high part at each deep tick as its own sequence and look for a rule (a second-level counter, or a map with arithmetic meaning).
