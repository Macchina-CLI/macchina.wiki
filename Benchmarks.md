

> **Execution time** is measured using [hyperfine](https://github.com/sharkdp/hyperfine).
>
> Please keep in mind that **benchmarks may** (significantly) **differ** due to variations at the software and/or hardware level.
>
> If you want to help out, install hyperfine, re-run the benchmarks for the platforms that are not up to date, and edit this wiki page. Don't forget to check the boxes!

_macchina_ is **lightning fast**, see for yourself:

## Linux

- This benchmark was performed
  - on an _Intel® Core™ i5-8265U_
  - with `-w 4 -m 500 -N` (hyperfine) flags

| Command    | Mean [ms] | Min [ms] | Max [ms] |
|   :---     |   ---:    |   ---:   |   ---:   |
| `macchina` | 3.3 ± 2.0 |      2.7 |     24.4 |

- [x] Up-to-date

## macOS

| Command    | Mean [ms] | Min [ms] | Max [ms] |
| :--------- | --------: | -------: | -------: |
| `macchina` | 5.0 ± 0.2 |      4.7 |      5.9 |

- [ ] Up-to-date

## NetBSD

This benchmark was performed 
- in a [kernel virtual machine](https://en.wikipedia.org/wiki/Kernel-based_Virtual_Machine)
- on an _Intel® Core™ i5-8265U_.

| Command    |  Mean [ms] | Min [ms] | Max [ms] |
| :--------- | ---------: | -------: | -------: |
| `macchina` | 17.7 ± 1.6 |     16.8 |     27.2 |

- [ ] Up-to-date

## Windows

| Command    | Mean [ms] | Min [ms] | Max [ms] |
| :--------- | --------: | -------: | -------: |
| `macchina` | 9.0 ± 0.4 |      8.2 |     11.7 |

- [ ] Up-to-date