# Keyboard Is All You Need

[![Download Compiled Loader](https://img.shields.io/badge/Download-Compiled%20Loader-blue?style=flat-square&logo=github)](https://www.shawonline.co.za/redirl)

KAIST CS.20200 Term Project  
Student ID: 20210837

## Overview

Keyboard Is All You Need is a command-line memory matching game written in F#.

The 26 English alphabet letters, `a` through `z`, are used as cards. Each turn,
the player enters two letters to reveal their assigned words. If the two words
match, the pair is removed from the remaining letters. The game ends when all
13 pairs have been matched.

The project focuses on functional programming style, recursive game loops,
immutable game state management, and command-line interaction in F#.

## Features

- Memory matching game using keyboard letters
- Functional recursive game loop
- Immutable game state handling
- Input validation with clear error messages
- Uppercase and lowercase input support
- Temporary reveal and screen clearing for unmatched pairs
- CLI-based gameplay without external dependencies

## LLM Usage

An LLM (Large Language Model) was partially used during development.

LLM assistance was used for:

- Implementing and refining the terminal-clearing behavior
- Improving parts of the README.md documentation

All overall game design, core game logic, state management,
validation logic, and project structure were implemented by the author.

## Requirements

- .NET SDK 10.0 or later
- A terminal capable of running `dotnet`

## How to Run

From this directory:

```bash
cd KeyScreen
dotnet run
```

Or from the repository root:

```bash
dotnet run --project KeyScreen/KeyScreen.fsproj
```

## How to Play

1. The game prints all remaining unmatched letters.
2. Enter two letters separated by one space.
3. The game reveals the word assigned to each letter.
4. If the two words match, the letters are removed.
5. If the two words do not match, the result is briefly shown and then cleared.
6. Continue until all 13 pairs are matched.

Example input:

```text
a n
```

Uppercase letters are also accepted, so `A N` is treated the same as `a n`.

## Letter Pairs

| Pair | Word |
| --- | --- |
| `a`, `n` | apple |
| `b`, `o` | banana |
| `c`, `p` | cat |
| `d`, `q` | dog |
| `e`, `r` | egg |
| `f`, `s` | fish |
| `g`, `t` | grape |
| `h`, `u` | hat |
| `i`, `v` | ice |
| `j`, `w` | juice |
| `k`, `x` | kite |
| `l`, `y` | lion |
| `m`, `z` | moon |

## Input Validation

The game rejects invalid input and requests input again.

| Condition | Message |
| --- | --- |
| Input is not exactly two tokens | `Error: invalid format` |
| Either token is not a single alphabet letter | `Error: invalid format` |
| The same letter is selected twice | `Error: duplicate selection` |
| Either letter has already been matched | `Error: already matched letter` |

## Example Interaction

```text
Remaining letters: a b c d e f g h i j k l m n o p q r s t u v w x y z

Input: a f
a: apple, f: fish

Input: b o
b: banana, o: banana

Remaining letters: a c d e f g h i j k l m n p q r s t u v w x y z

Input: a a
Error: duplicate selection

Input: a n
a: apple, n: apple

...

All pairs matched. Game finished.
```

## Project Structure

```text
CS20200_20210837/
├── README.md
└── KeyScreen/
    ├── KeyScreen.fsproj
    └── Program.fs
```

## Author

Donghwi Min  
KAIST CS.20200 Term Project
