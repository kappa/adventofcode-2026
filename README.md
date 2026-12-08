# Advent of Code 2026 in Epsilon

Solutions to [Advent of Code 2026](https://adventofcode.com/2026) written in
EPSILON (ЭПСИЛОН), a machine-oriented programming language created in 1967 at the
Siberian Division of the Soviet Academy of Sciences.

They run on [kappa/epsilon](https://github.com/kappa/epsilon), a translator
reconstructed from the 1972 reference manual that executes programs on ФЭСМ, a
45-bit virtual machine.

## Layout

One directory per day, one file per puzzle part:

```
01/1.eps   part 1
01/2.eps   part 2
```

Programs read the puzzle input from standard input:

```sh
epsilon run 01/1.eps < 01/input
```

## .lvimrc

EPSILON keywords and identifiers are by default in Cyrillic, so the
keyboard spends most of the time in the Russian layout. The `.lvimrc`
sets Vim's `langmap` to map the ЙЦУКЕН keys to their QWERTY positions,
so Normal-mode commands (`hjkl`, `dd`, `:w`, …) work without switching
the layout back. It is picked up by a local vimrc plugin such as
[vim-localvimrc](https://github.com/embear/vim-localvimrc).
