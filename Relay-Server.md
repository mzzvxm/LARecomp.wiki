# Relay Server

Host an online relay for LARecomp players. The relay is the matchmaker and packet relay for System Link over the internet. Source: `src/mc_engine/online/relay_server/relay_server.cpp` and `server.toml.example` in the same folder. Player side: [Online Play](Online-Play). The server list is described in [Master Server](Master-Server).

## What a relay does

- **Session directory:** hosts register their advertised game; clients query it.
- **Relay:** forwards emulated LAN broadcast and unicast game packets between peers. Each peer gets a unique virtual IP (vip) as its identity.
- **Rooms:** a room is the set of peers that exchanged game data (unicast on any port but the discovery port 1001) in the last 20 seconds. It splits by itself when that traffic stops. Rooms scope in-game broadcasts and group the dashboard.
- **The game's room list:** it has space for three rooms (two up to 1.0.4). Rooms where people are already playing and there's still a place come first, and the others take turns. The server browser lists every room.
- **Server browser:** the relay describes itself and its rooms to the in-game browser and announces itself to a master server so it is listed.
- **Mods:** it serves a folder of mods over HTTP so players can download them (see below).
- **Nick check:** optionally admits a gamertag only from a PC that proves it owns it.

Identity details from the code: a peer is keyed by the session id its client sends, not by its IP and port, so a NAT or VPN port change keeps the same vip. Fresh vips come from a counter saved in `relay_state.txt` next to the executable, so a vip handed out before a restart is never given to anyone else after it. Relay packets from an address that has not identified itself are dropped until its next heartbeat (at most about 5 seconds away).

## Download

Ready-made server programs come with every stable release. Open the [latest release](https://github.com/mzzvxm/LARecomp/releases/latest) and download `LARecomp-Servers` for Windows or Linux (x86-64). It holds the relay, the optional Rate My Ride and server list programs, `server.toml.example` and a short guide, `README.txt`. You only need the next section to build it yourself.

## Build

CMake target `larecomp_relay_server` (defined in `CMakeLists.txt`; standalone, no SDK). The source comments also give a standalone build:

```bash
clang++ -O2 -std=c++17 src/mc_engine/online/relay_server/relay_server.cpp -x c++ thirdparty/monocypher/monocypher.c -o larecomp-server.exe
```

On Windows it links Winsock2 through a pragma; elsewhere it uses POSIX sockets.

## Run

```text
larecomp_relay_server [--bind <ip>] [--port <n>]
larecomp_relay_server [bind_ip] [port]      (the older form)
```

| Argument | Default | Meaning |
|---|---|---|
| `--bind <ip>` | every interface | One local IPv4 address to listen on (the environment variable `LARECOMP_BIND` does the same when `--bind` is not given). The default is every interface, as before. A wrong value (a name other than `localhost`, IPv6, a multicast or 0.x address) stops the relay with a message; it never falls back to every interface. `--bind 127.0.0.1` keeps the relay and its dashboard on this PC, so a local test gives Windows Firewall nothing to ask. The UDP port follows `--bind`; the HTTP port (UDP port + 1) follows it only for a 127.x address and otherwise stays on every interface. |
| `--port <n>` | `31000` | UDP port. A value that is not 1 to 65535 stops the relay. |
| `bind_ip` | `0.0.0.0` | The older form: local address to listen on. `0.0.0.0`, `any`, `all` or `*` mean every interface, which is normal and what works for a public IP, a tunnel such as playit.gg, or Hamachi. Give a specific IP only to restrict the relay to one adapter. An invalid address logs a warning and falls back to all interfaces. |
| `port` | `31000` | UDP port. Players, or the tunnel, must use this port. |

Open **UDP 31000** (or your port) inbound on the host's firewall. The HTTP service listens on **TCP port + 1** (31001 by default). A relay bound to a loopback address keeps its HTTP service on loopback too.

If the bind fails the relay logs `bind <ip>:<port> failed (err N) -- port in use, or that IP is not a local adapter?` and exits.

## Files next to the executable

| File | Role |
|---|---|
| `server.toml` | Server description and options. Re-read every few seconds; edits show up without a restart. |
| `relay_icon.png` | Default icon (see `icon`). |
| `relay_name.txt` | Older way to set the name; `server.toml` wins when it has a name. The dashboard can rewrite it. |
| `relay_admin.key` | Private dashboard key. Keep it on the server. |
| `relay_bans.txt` | Banned addresses, kept across restarts. |
| `relay_state.txt` | The vip counter. Created by the relay. Keep it, so vips are never reused. |
| `mods/` | Mods offered for download (see `mods_dir`). |

## `server.toml`

Copy `server.toml.example` next to the relay executable as `server.toml`. The parser accepts a subset of TOML: one `key = value` per line, values in double quotes (escapes `\"`, `\\`, `\n`, `\t`) or bare, `#` comments, an optional UTF-8 byte order mark. Tables are not used. Strings are UTF-8; control characters are dropped.

| Key | Default | Limit | Meaning |
|---|---|---|---|
| `name` | none | 47 bytes | Server name shown in the browser. |
| `description` | `""` | 255 bytes | Description. `\n` makes a line break. |
| `region` | `""` | 23 bytes | Region label, for example `BR`. |
| `tags` | `""` | 95 bytes | Comma-separated tags. |
| `icon` | `relay_icon.png` | PNG, 64 KB, 512x512 at most | File name next to the executable. Must be a plain name; a name with a path separator, a colon or `..` falls back to `relay_icon.png`. |
| `public_address` | `""` | 63 characters for the host | `host[:port]` where players reach the relay when it is not the machine's own public IP and the relay port (a tunnel, a DNS name, a forwarded port). |
| `master` | `""` | | `host[:port]` of the master server to be listed on. Empty means not listed; players can still add the relay by address. Port defaults to 31003. |
| `mods_dir` | `mods` | plain folder name | Folder of mods. A name with a path separator, a colon or `..` falls back to `mods`. |
| `mods_required` | `""` | 1023 characters | Comma-separated mod names players must have, or `*` for every mod in `mods_dir`. Every other mod is optional. |
| `public_http_port` | relay port + 1 | 1 to 65535 | TCP port players reach the HTTP service on when a tunnel maps it elsewhere. Leave the line out otherwise. |
| `identity_master_key` | `""` | 64 hex digits | The master's public key. Setting it turns the nick check on. Empty means no check. A value that is not 64 hex digits logs `WARNING identity_master_key is not 64 hex digits: nicks are NOT checked`. |
| `identity_master` | `""` | | `host[:port]` where players get their proof. Empty means the `master` above. |
| `identity_names` | `""` | 1023 characters | Comma-separated `host:port` names players use to reach the relay, besides `public_address` and the machine's own IPs. A proof is only accepted for a name the relay knows as its own. |
| `identity_grace_sec` | `20` | 0 to 120 | Seconds a new game session plays before its gamertag must be proved. |
| `drain_max_sec` | `14400` | 1 to 31536000 | Maximum wait in seconds for players to leave during a drain. |
| `http_per_ip` | `16` | 1 to 32 | Concurrent HTTP connections per address, including downloads. Restart to apply. |
| `log_full_addresses` | `false` | true or false | Log full client addresses and ports. Leave off to mask addresses. |
| `search_routing` | `"all"` | all, shadow, hosts | Send LAN searches to everyone, to everyone while counting replies from non-hosts, or only to advertised hosts. |
| `limit_peer_pps` | `5000` | 0 to 10000000, 0 disables | Relayed packets one player may send per second, to anyone. Over it they are dropped. |
| `limit_discovery_pps` | `50` | 0 to 10000000, 0 disables | Of those, LAN searches (broadcasts on port 1001, routed by `search_routing`). |
| `limit_unanswered_pps` | `1000` | 0 to 10000000, 0 disables | Of those, packets to a player who has not answered the sender. |
| `limit_ip_pps` | `80000` | 0 to 10000000, 0 disables | Relayed packets per second from everyone sharing one IP address. |
| `limit_fanout_pps` | `100000` | 0 to 10000000, 0 disables | Broadcast copies sent per second across the whole relay. |
| `max_peers_per_ip` | `128` | 1 to 4096 | Simultaneous players sharing one IP address. |
| `online_version_min` | `2` | 0 to 4294967295 | The oldest online version the relay accepts. A game that does not send a version counts as version 1. |
| `online_version_max` | `4294967295` | 0 to 4294967295 | The newest online version the relay accepts. With both keys left out, the relay accepts version 2 and later. A game outside the range is refused on new registration and the relay counts it in `/status` (`version_refused`). An invalid value stops the relay at start, and a reload with one keeps the last good range. |
| `link_key_file` | `""` | file name | For two relays of your own that share friends and who's online. A file next to `server.toml` with the same 64 hex digits on both. Both need the same version and the same `identity_master_key`. |
| `link_hub` | `""` | `a.b.c.d:port` | On the relay that passes messages on, the other relay's address. Empty on the relay that keeps the friends. |
| `link_from` | `""` | | On the relay that keeps the friends, the other machine's address. Link packets from anywhere else are then ignored. |

The download's `server.toml.example` explains every line.

For example:

```toml
name = "My Server"
description = "Races every night.\nHouse rule: no ramming on purpose."
region = ""
tags = "cruise, races, drift"
icon = "relay_icon.png"
public_address = ""
master = ""
mods_dir = "mods"
mods_required = ""
identity_master_key = ""
identity_master = ""
identity_names = ""
identity_grace_sec = 20
```

At startup the relay logs what it read:

```text
server name: <name> | icon: <...>
server browser: region "<r>" | tags "<t>" | N-byte description | <...>
nick check: ON (master key <...>, proofs from <host>:<port>) | names: ...
nick check: off (no identity_master_key in server.toml)
```

### Rooms above 16 players

By default, `online_version_min = 2` allows rooms of up to 31 players. A race still takes at most 16 racers. A relay with these defaults refuses version 1 even in small rooms.

To admit version 1, set `online_version_min = 1` in `server.toml`. This caps **every room at 16 players**. Raising the minimum back to 2 stops new version 1 connections. The cap stays until the last version 1 player leaves. If an old file sets only `online_version_max = 1`, it accepts version 1 alone.

When upgrading a relay, change `limit_unanswered_pps = 200` to `limit_unanswered_pps = 1000` if the old value is still in your file.

Players with version checks see **Different version** and an explanation when they try to join. Earlier clients may just see an unresponsive server. See [Online Play](Online-Play#session-size).

## Being listed

LARecomp's official server list shows only the official servers for now. Your friends add your relay by its address; to list relays of your own, run a [Master Server](Master-Server) and set `master` to it.

With `master` set, the relay announces itself to the master every 30 seconds over UDP, using the details in `server.toml`. The master does not list an address on the relay's word: it queries the announced address and lists it only when the answer carries a valid proof. A relay that stops answering drops off after about 100 seconds. Log lines: `master announce: sending to <host>:<port> as <host>:<port>`, or `master announce: <error>`, or `master announce: socket failed (err N); this relay will not be listed`.

If the machine's public address is not reachable at the relay port, set `public_address`; otherwise the master may probe an address players cannot use.

## Hosting mods

Put one sub-folder per mod inside `mods_dir`, with the same layout as the game's mod folder (`mods/<mod>/...`). The relay builds a manifest, hashes the files, and serves them to players over HTTP; the in-game [Mod Browser](Mod-Browser) and the server browser use it.

Rules from the code:

- Folders and files whose names start with `.` are ignored.
- Programs and scripts (`.exe`, `.dll`, `.bat` and similar) are never served. The log says `skipped <dir>/<mod>/<file>: programs and scripts are never served`.
- Names the manifest cannot hold are skipped: `name not allowed in the manifest`.
- Limits: 64 mods, 20,000 files, 4 GiB in total. At most 16 downloads run at once.
- Files whose size and write time did not change keep their hash, so rebuilds are quick. The first manifest is built at startup (hashing a large set takes a second or two); later rebuilds run on their own thread.
- Each mod may carry a `mod.toml` shown in the browsers (see [Mod Browser](Mod-Browser)).

HTTP paths, public (no key): `GET /mods/manifest` and `GET /mods/file/<mod>/<path>`.

Log lines: `mods: N required, M optional, K files, <size> (crc ........)`, `mods: none (<dir>/ next to the exe)`, `mods: required mod "<name>" is not in <dir>/`, `mods: required mod "<name>" listed, but <dir>/ does not exist`, `mods: could not read <path>; skipped`.

## Forged and flooding peers

The relay is exposed on a public UDP port, so it checks who it forwards for (`src/mc_engine/online/relay_server/relay_server.cpp`):

- A register from an address the relay has not seen only becomes a peer once that address echoes a ping the relay sends back. A forged source address can therefore neither take a vip nor pose as someone else. Unproven addresses wait in a pending table: at most 4096 in all and 256 per IP, each for 5 seconds, with at most one ping per pending address every 250 ms.
- The peer table holds 4096 peers.
- A session id moves to a new address only after the old address has stayed silent.
- Relayed traffic has token buckets for each player, discovery, unanswered traffic, shared addresses and broadcast copies. Over the limit, packets are dropped and counted in `dropped=`.
- The dashboard's `/api/state` carries each player's busiest second, `peak_pps`, `peak_disc_pps` and `peak_cold_pps`, to tune the per-player limits. The limits and the rest of `server.toml` are re-read every few seconds, so a change needs no restart.

Stateless queries share a ceiling of 20,000 answers per second across all addresses, in addition to 120 queries per second per address.

### Friends limits

Each player can have 100 friends, 20 outgoing requests, 20 pending codes, 50 incoming requests and 150 blocked players. The relay budgets 20 friends messages per second per peer. These limits apply per player.

| Action | Limit |
|---|---|
| New requests | 10 per hour and 30 per 24 hours |
| Different codes tried | 10 per hour |
| Invitations | 20 per hour and 3 per minute to the same player |
| Joins through friends | 30 per hour |
| List updates, profile lookups and picture lookups | 30 per minute for each action |

## Nick check

To make gamertags exclusive on your relay:

1. Run a [Master Server](Master-Server). On start it prints its public key, which is also served at `http://<master>:31003/identity/v1/pubkey`.
2. Put that 64-digit key in `identity_master_key`.
3. If players should get their proof from a different master than the one listing the relay, set `identity_master`.
4. If players reach the relay by names other than `public_address` and the machine's own IPs, list them in `identity_names`.

Behavior: a register with a gamertag is only answered when its source IP proved it owns the nick. The relay logs `nick "<n>" verified from <ip> (key <...>)`, `nick proof for "<n>" from <ip> refused (status N, signed for "<name>")` and `REFUSED gt="<n>" from <ip>: nick not verified on this relay`. Each new game session gets `identity_grace_sec` seconds first, once per session, with at most 6 new sessions per IP per minute. Without `identity_master_key`, anyone plays under any gamertag.

## Admin dashboard

The panel uses the relay's TCP port (UDP port plus one). The dashboard and its API accept local connections only. Mod downloads use the same port and can be public.

1. Read `relay_admin.key` in the relay data folder. The startup log gives the path. Keep the key and full URL private.
2. On the server, open `http://127.0.0.1:31001/?key=KEY` with your key in place of `KEY`. For remote access, run `ssh -N -L 127.0.0.1:31001:127.0.0.1:31001 user@server` on your computer and open the same address there. Substitute your SSH login and host. The local port must match the relay’s TCP port. If you change it, use the same number in both places in the command and in the browser. Close the SSH connection when done. Never expose the panel through a public proxy.
3. Open **Sessions** to inspect rooms or **Players** to select a player. **Kick** disconnects them. **Ban address** affects everyone at that address. Manage saved bans under **Bans**. Make changes from the dashboard itself. The relay rejects changes from other pages.

Releases after 1.0.4 can also talk to your players. Type under **Message players**, pick **Everyone** or one session, and press **Send**. It shows up in their chat as SERVER. Players in the menus miss it, and if you linked two relays, each panel only reaches its own players.

| Path | Effect |
|---|---|
| `/` | The dashboard page. It reads the key from its URL. |
| `/api/state` | JSON snapshot, updated every 500 ms while requested. |
| `POST /api/kick?ip=<ip>&key=...` | Drop a peer with a short cooldown. |
| `POST /api/ban?ip=<ip>&key=...` | Block an IP. |
| `POST /api/unban?ip=<ip>&key=...` | Remove a ban. |
| `POST /api/say?text=<text>&key=...` | Send a chat line as SERVER, up to 240 bytes. Add `room=<vip>` to send it to one session. |
| `POST /api/name?name=<text>&key=...` | Rewrite `relay_name.txt`; a name in `server.toml` takes precedence. |

The key survives restarts. The relay saves bans in `relay_bans.txt`.

## Reading the log

| Line | Meaning |
|---|---|
| `matchmaker+relay listening on <ip>:<port>` | Up. |
| `vip allocator: next <vip> (resumed from <file>)` or `new state file` | The vip counter. |
| `new peer <addr> vip=<vip>` | A client registered. |
| `peer <vip> gt="<n>" moved <a> -> <b> (same game, same vip)` | NAT or port change; identity kept. |
| `peer <vip> gt="<n>" from <addr>: re-adopted its vip` | A client returned after a relay restart. |
| `WARNING peer gt="<n>" from <addr> claims vip <vip>, which is ...; giving it a new one` | A vip claim that could not be honored. |
| `REGISTER vip=<vip> gt="<n>" ... host=<0/1> <a>/<b>` | A session was registered. |
| `relay from unidentified <addr> dropped, waiting for its heartbeat` | A packet from an unknown source. |
| `admin KICK <ip>` / `admin BAN <ip>` | Dashboard action. |
| `peers=N hosts=N (active=N) \| rx=... relayed=... sendfail=... dropped=...` | Periodic counters. |
| `FLOW <vip> -> BCAST ...` / `FLOW <vip> -> <vip> port=...` | Traffic flows, logged once per unique flow. |

## Checklist

1. Open UDP 31000 for players. Open TCP 31001 for public mod downloads if you offer them.
2. If behind a tunnel, set `public_address` (and `public_http_port` if the HTTP port is mapped elsewhere).
3. Copy `server.toml.example` to `server.toml` and edit.
4. Give your players the relay's address: they add it in the server browser. Set `master` only to be listed on a master server you run.
5. Optional: run a master, copy its key into `identity_master_key`.
6. Optional: run the [Rate My Ride Server](Rate-My-Ride-Server) on the same machine, TCP 31002.

## Not documented in the source

- Maximum number of players per relay.
- The wire protocol beyond the constants in `src/mc_engine/online/protocol/`. The relay's protocol version is 5.
