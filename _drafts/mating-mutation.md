---
layout: post
title: "Bug experiment 1: mating ignores the mutation genes"
---

*Draft, first half. Results and caveats come once the runs finish.*

Every norn carries two loci in its reproductive organ for this: **chance of mutation** and **degree of mutation**.
Genes can raise or lower them like any other locus, and they are meant to set how much a baby's genome mutates
when its parents mate. In Docking Station they do nothing. Here is why, and what happens to a population once
they work.

## The bug

Each locus holds a number between 0 and 1. The genetics code that builds the baby's genome wants a whole number
between 0 and 255. So when a norn mates, the engine has to turn the one into the other: multiply by 255, then
round down.

It skips the multiplication. It only rounds down. So a chance of 0.7 becomes 0, a chance of 0.2 becomes 0, and
everything else becomes 0 too, except exactly 1.0. Both parents always hand the crossover a chance of 0 and a
degree of 0, whatever their genes say.

What's left is each gene's own **mutability** byte (the one you set in the Genetics Kit), so mutations still
happen, but:

- **How often:** the chance locus was meant to make mutations up to about 250 times more likely on top of a
  gene's mutability. At 0 it adds nothing, so every norn mutates at the lowest rate its genes allow.
- **How big:** a mutation flips some bits of one byte, and the degree locus decides how many. At 0, nearly every
  mutation flips only the lowest bit, so a value moves by 1 (say 128 to 129) instead of jumping.
- **Genes that steer it are dead:** any gene or chemical you add to change mutation rates has no effect on
  natural matings.

There is a second, smaller slip in the same code: the crossover uses the rates of whichever parent it *starts*
copying from for every gene, rather than the rates of the parent each gene comes from. With both rates stuck at 0
it makes no difference. Once the first bug is fixed, it does, so the experiment fixes both.

Not affected: `GENE CROS` from CAOS. It passes its own numbers straight in, so agents and tools that breed
norns by script get the mutation rates they ask for.

## How it was found

This project is a rebuild of the Docking Station engine, worked out from the game's own `engine.exe` and tested
against the running game. Copying the mating code over showed it: the father's side (`DonateSperm`) and the
mother's (`AcceptSperm`) both read the two loci and pass them through the float-to-integer conversion with
nothing in between. The conversion keeps only the whole-number part, so 0.7 becomes 0.

To make sure it really behaves like that in the game and isn't a misreading, we ran 64 crossovers in the
running game with a debugger watching, recorded the parents, the random seed and the baby's genome, and replayed
them in the rebuild. All 64 came out the same, byte for byte. A natural mating hands the crossover 0 and 0 every
time.

Community Edition's changelog lists the same fix ("the chance and degree of mutation at natural conception are
ignored"), which is a nice independent confirmation.

The rebuild keeps the bug by default, so it plays like DS. It also has a switch to fix it, which makes the
question easy to ask: **what would Albia have looked like if this had worked?**

## The experiment

<!-- TODO after the runs: setup (start world, 20 seeds per arm, up to 2M ticks, same seeds in both arms),
     then the results with charts: mutations per born norn, lineage drift, births, generations reached,
     lifespan, extinction time, causes of death. Report medians and spread, not single runs. -->

## Caveats

<!-- TODO: one start world; headless (no hand), so no player selection; what "dud" means here; the effect
     size depends on the start genomes' loci values; anything odd in the runs. -->
