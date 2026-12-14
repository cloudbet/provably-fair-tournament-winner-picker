# Draw result

**5 winners, drawn from 372 eligible entrants holding 61111 tickets.**

| Draw order | Winner | Their tickets | Winning ticket | Tickets in the pool |
|---:|---|---:|---:|---:|
| 1 | **cry***niac#278165a8** | 102 | 55345 | 61111 |
| 2 | **imm***e-charge#6b0801b0** | 352 | 45612 | 61009 |
| 3 | **wse***r#c0c2403a** | 465 | 39343 | 60657 |
| 4 | **bru***uai33#bab9d73e** | 527 | 37545 | 60192 |
| 5 | **jul***ucci#8a92bc5f** | 1675 | 19493 | 59665 |

Each draw picks one ticket from the tickets still in the pool, numbered in committed order.
After a win, that entrant's tickets leave the pool before the next draw.

## The inputs, all publicly checkable

| | |
|---|---|
| Commitment hash | `65e5207dda6f6d76987561f5c989ec78f575efa7feba85263142882b0135e625` |
| Block hash | [`00000000000000000000393fb0092adf3b6f0cf91095d179e4acf9d54ed3d4f8`](https://mempool.space/block/00000000000000000000393fb0092adf3b6f0cf91095d179e4acf9d54ed3d4f8)  (height 980101) |
| Seed | `f0d27897502c8682d2322746d1ad8e9ac32908d07cae2349928a3c3dee6d781c` |
| Winners drawn | 5 of 372 |
| Drawn at | 2026-12-14T08:00:00.129Z |

The commitment hash and the block height were published in
[COMMITMENT.md](COMMITMENT.md) **before** that block was mined — that commit is in this
repo's history, timestamped. The eligible list is there too.

## Verify it yourself

You do not have to trust any of the above. Node 18+, no dependencies:

```bash
node select.js verify
```

It re-derives the eligible pool, re-reads the block hash from the live chain, re-runs
the draw, and prints a check per line — ending in `PASS` if, and only if, the winners
above follow from the committed inputs. Exit code 0 means pass, 1 means something was
tampered with.

How it works, in full: [README.md](../../README.md).
