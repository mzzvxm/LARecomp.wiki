# Rate My Ride Server

The shared server for Rate My Ride, leaderboards and the [Online Tournament](Online-Tournament). Players rate and buy each other's rides, share boards and run the weekly tournament through it. Without it, Rate My Ride uses a local store on each PC and the boards are local. Source: `src/mc_engine/online/rate_my_ride/rmr_server_main.cpp`. Player settings are in [Online Play](Online-Play#rate-my-ride-and-leaderboards).

## Build and run

Ready-made: this program is in the `LARecomp-Servers` download of the [latest release](https://github.com/mzzvxm/LARecomp/releases/latest), for Windows and Linux (x86-64). To build it yourself:

CMake target `larecomp_rmr_server` (standalone, no SDK; sources are the Rate My Ride and leaderboard protocol and store files).

```text
larecomp_rmr_server [--port 31002] [--bind <ip>] [--data <dir>]
```

| Option | Default | Meaning |
|---|---|---|
| `--port`, `-p` | `31002` | TCP port. An invalid value prints `invalid port '<x>'`. |
| `--bind <ip>` | every interface | One local IPv4 address to listen on (the environment variable `LARECOMP_BIND` does the same when `--bind` is not given). A wrong value stops the server with a message; it never falls back to every interface. `--bind 127.0.0.1` keeps the server on this PC. |
| `--data`, `-d` | `rmr_data` next to the executable | Data folder. It survives restarts. |
| `--help`, `-h` | | Print usage. An unknown argument prints `unknown argument '<x>' (try --help)`. |

Run it on the same machine as the [Relay Server](Relay-Server). Players with online enabled reach it at the relay's address on TCP 31002 (`rmr_server_port`), or at another host named in `rmr_server`. Open **TCP 31002** inbound on the host's firewall, like UDP 31000 for the relay. If nothing answers on that port, players use the official server.

## Limits

Both daily limits apply. Players sharing a public IP share the address allowance. Each owner also has a separate allowance. The day changes at midnight UTC.

| Action | Per address | Per owner |
|---|---|---|
| New rides | 1,000 (`--new-rides-per-address-per-day`) | 20 (`--new-rides-per-owner-per-day`) |
| Writes, including uploads, overwrites and owner data | 2,500 (`--writes-per-address-per-day`) | 50 (`--writes-per-owner-per-day`) |
| Ratings and purchases together | 25,000 (`--ratings-per-address-per-day`) | 500 (`--ratings-per-owner-per-day`) |
| New leaderboard rows | 25,000 (`--new-lb-rows-per-address-per-day`) | 500 (`--new-lb-rows-per-owner-per-day`) |

Updating an existing leaderboard row does not use a new row. Storage defaults to 10,000 rides (`--max-rides`) and 2 GiB of ride files (`--max-ride-bytes`). Leaderboards allow 1,024 views (`--max-lb-views`), 200,000 rows (`--max-lb-rows`) and 64 MiB (`--max-lb-bytes`).

The HTTP listener accepts up to 768 open connections and requests a listen backlog of 128. Status requests on the two game endpoints share the per-address control limit. A request over that limit returns HTTP 429.

## Data

| Path | Contents |
|---|---|
| `<dir>/rmr.sqlite3` | Rate My Ride records. |
| `<dir>/` | The uploaded files. |
| `<dir>/leaderboards/leaderboards.sqlite3` | Leaderboards. |
| `<dir>/tournament.txt` | Optional overrides for the running tournament, written by the operator. See [Online Tournament](Online-Tournament#tournamenttxt-optional-written-by-you). |
| `<dir>/tournament.sqlite3` | Tournament weeks and prizes. |

Back up the whole folder.

## HTTP endpoints

| Request | Meaning |
|---|---|
| `GET /rmr/v1` | Plain-text status, handy from a browser. |
| `POST /rmr/v1` | One game request (binary; see `rmr_protocol.h`). |
| `GET /lb/v1` | Leaderboards status. |
| `POST /lb/v1` | One leaderboard request (binary; see `leaderboards/lb_protocol.h`). |

## Log

Each request is logged with a timestamp, the peer address and a one-line summary (`[<time>] <peer>  <line>`, leaderboard requests prefixed `lb`). Startup logs `Rate My Ride server on TCP <port>, data in <dir>` and summaries of the store and the boards. On stop it logs `stopped (<summaries>)`; the server stops on a termination signal.

## Player identity

The server checks writes against the owner's token. See [Online Play](Online-Play#nick-check-and-identity).
