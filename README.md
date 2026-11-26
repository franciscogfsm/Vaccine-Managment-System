<div align="center">

<img src="docs/assets/banner.svg" width="820" alt="Vaccine Manager: batches and inoculations from the command line">

# Vaccine Management System

**Vaccine batches and inoculations, from the command line.**

Add batches, give doses from the batch that expires first, move the clock forward<br>
and watch stock expire. Fast hash tables, zero global variables, errors in English or Portuguese.

[![Stars](https://img.shields.io/github/stars/franciscogfsm/Vaccine-Managment-System?style=flat&color=E3B341)](https://github.com/franciscogfsm/Vaccine-Managment-System/stargazers)
[![Licence](https://img.shields.io/github/license/franciscogfsm/Vaccine-Managment-System?style=flat&label=licence&color=A42E2B)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/franciscogfsm/Vaccine-Managment-System?style=flat&label=updated&color=2EA043)](https://github.com/franciscogfsm/Vaccine-Managment-System/commits)
[![Top language](https://img.shields.io/github/languages/top/franciscogfsm/Vaccine-Managment-System?style=flat&color=0969DA)](https://github.com/franciscogfsm/Vaccine-Managment-System)
[![Built at IST](https://img.shields.io/badge/built%20at-T%C3%A9cnico%20Lisboa-009DE0?style=flat)](https://tecnico.ulisboa.pt)

<sub>Introdução aos Algoritmos e Estruturas de Dados 2024/2025 · Instituto Superior Técnico</sub>

</div>

## What it does

- **Batches.** Each has a unique id, a vaccine name, an expiry date and a number of doses.
- **Smart dosing.** A dose always comes from the valid batch with the earliest date.
- **Records.** Every inoculation is kept per person and can be listed or deleted.
- **Simulated time.** Move the date forward and expired batches stop being used.
- **Friendly input.** Names with spaces, quoted or not.
- **Two languages.** Run with `pt` for Portuguese error messages.
- **No globals.** All state is passed explicitly.

## Commands

| Command | Action |
| --- | --- |
| `c` | Add a vaccine batch |
| `l` | List vaccines, all or by name |
| `a` | Apply a dose to a person |
| `r` | Remove a batch's availability |
| `d` | Delete inoculation records |
| `u` | List inoculations |
| `t` | Advance the simulated date |
| `q` | Quit |

## Run it

```bash
gcc -O3 -Wall -Wextra -Werror -Wno-unused-result -o proj *.c
./proj          # English messages
./proj pt       # Portuguese messages
```

The course's public tests are in [`public-tests/`](public-tests); run them with its `Makefile`.

## Layout

```
main.c                 entry point and command loop
commands.c             one handler per command
vaccine_table.c        vaccine hash table
lots_table.c           batches by id
aplications_table.c    inoculation records
functions.c            dates, parsing, validation
structs.h constants.h  shared types and limits
public-tests/          course test inputs and expected outputs
```

## Licence

[MIT](LICENSE) © Francisco Martins. The tests in `public-tests/` were provided by the course.
