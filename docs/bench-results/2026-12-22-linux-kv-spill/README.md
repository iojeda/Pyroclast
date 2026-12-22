# Streamed KV (PR #25) on Linux

PR #25 at `0cb3c06`, on its own base (0.2.0), measured on 22 December. Not measured on top of 0.2.2 or 0.3.0.

**PC:** Radeon RX 7900 XTX (PCIe 4.0 x8 in this PC), power limit 272 W, Ryzen 9 9950X, 123 GB RAM, Linux 7.3.4 (Manjaro), ROCm 7.2.4.
NemoChonk Nano 95B MXFP4_MOE with its MTP draft head, `--reserve 4`, f16 KV. The card's junction reached 101 C during the session.

## Correct

| | Result |
| --- | --- |
| `spill-test` | NemoChonk and Qwen4 f16, nvfp4, q4_0, int8: all pass |
| `check --at 8500 --chunk 4096 --kv-spill 1 --kv-window 2` | identical to the last bit for 2 to 8 tokens per pass |
| `same --at 8500`, same options | 200 of 200 tokens identical at temperatures 0, 0.7 and 1 |
| `cargo test --release` | 75 passed, 0 failed, 3 ignored |

`check` and `same` ran with `PYROCLAST_SPILL_SUMS=1`.

## Speed

`bench --tg 256`, built-in text, tokens per second. 64K: median of 3 rounds. 500K and 1M: one round each.
Off: no options. On: `--kv-spill 6 --kv-window 8`; at 1M `--kv-spill 10`. 500K used `--ctx 524288`, 1M `--ctx 1048576`.

| Prompt | | off | on |
| --- | --- | ---: | ---: |
| 65,536 | reading | 4,230 | 2,707 |
| 500,000 | reading | 3,086 | 873 |
| 1,000,000 | reading | 2,336 | 733 |
| 65,536 | writing | 144 | 164 |
| 500,000 | writing | 271 | 230 |
| 1,000,000 | writing | 185 | 200 |

- Reading is 1.6 to 3.5 times slower with the option on.
- Writing moves both ways. The long prompts repeat the built-in text, so about 7.7 tokens come per pass; do not take those writing numbers as typical.
- At 1M, more of the missing experts are on the card with the option on (83.8% against 65.7% while writing).
- On a 24 GB card NemoChonk read 1,000,000 tokens with the option **off** too.
