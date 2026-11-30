# StakeHabit

On-chain accountability for Gno.land: **stake ugnot on a habit, check in every window, and miss one — your stake funds everyone who stayed consistent.**

New Year's resolutions die because quitting is free. StakeHabit makes skipping cost something: your escrowed stake is forfeited to the participants who actually showed up.

**Live deployment:** https://latest.testnets.gno.land/r/g1gejvp2qwwe09pjv7zhdye544ktvensvmk7p6eh/stakehabit

[![Gno.land](https://img.shields.io/badge/Gno.land-Onyx_testnet-blue)](https://gno.land)

## How it works

1. **Create a habit** — pick a title, a check-in window (in blocks), a number of windows, and send the stake in ugnot with the transaction. The stake is escrowed by the realm.
2. **Join** — anyone can join a running habit by sending exactly the same stake before it ends.
3. **Check in** — once per window. The current window is derived from block height, so it is fully deterministic.
4. **Settle** — after the last window, anyone can settle:
   - participants who checked in every window split the forfeited stakes equally (plus their own stake back);
   - if nobody missed (or nobody showed), everyone is refunded;
   - events (`HabitCreated`, `Joined`, `CheckIn`, `Forfeited`, `Rewarded`, `Refunded`) are emitted for off-chain trackers.

Everything is visible on gnoweb: the realm's `Render(path)` renders the habit list, and each habit gets its own page with participants and check-in counts.

## Try it (gnokey)

```sh
# create a habit: window of 100 blocks, 3 windows, 100000 ugnot stake
gnokey maketx call \
  -pkgpath "gno.land/r/g1gejvp2qwwe09pjv7zhdye544ktvensvmk7p6eh/stakehabit" \
  -func CreateHabit -args "morning run" -args 100 -args 3 \
  -send 100000ugnot -gas-fee 500000ugnot -gas-wanted 8000000 \
  -chainid onyx-1 -remote https://rpc.latest.testnets.gno.land:443 <yourkey>

# join with exactly the stake, check in once per window, then settle:
#   -func Join       -args 0 -send 100000ugnot
#   -func CheckIn    -args 0
#   -func Settle     -args 0
```

Browse at https://latest.testnets.gno.land/r/g1gejvp2qwwe09pjv7zhdye544ktvensvmk7p6eh/stakehabit — habit `0` lives at `...stakehabit:0`.

## Repository layout

```
realm/
├── stakehabit.gno        # the realm: escrow, windows, check-ins, settlement
├── stakehabit_test.gno   # lifecycle tests (gno test)
└── gnomod.toml
```

## Development

```sh
gno test ./...   # all tests pass on Gno v1.8.0 (onyx testnet compatible)
```

## Design notes

- **Deterministic windows** — windows are computed from block height (`(height - start) / interval`), not wall-clock time, so behavior is reproducible and testable.
- **Escrow safety** — the realm only ever spends coins that were actually sent to it (`unsafe.OriginSend()` escrow at create/join; `BankerTypeRealmSend` payouts at settle). No coin issuance, no funds at risk beyond each participant's own stake.
- **No privileged accounts** — anyone can settle; settlement is permissionless and idempotent (guarded by `closed`).

## License

MIT
