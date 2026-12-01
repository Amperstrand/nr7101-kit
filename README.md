# NR7101 field kit — one binary, flash a Zyxel NR7101 from a spare OpenWrt router

The `conwrt-aarch64-musl` binary in this repo is a static flash-host tool:
copy it to any aarch64 musl OpenWrt box (GL.iNet MT3000 verified) and it
drives the NR7101's zycast multicast flash — payload gates, pacing, and
bounded loops built in. The full provisioning story (topology choice,
stage-2 identity, the two-stage flash design) lives in
[Amperstrand/conwrt](https://github.com/Amperstrand/conwrt) —
`docs/PROVISIONING.md` is the user-facing guide; `docs/nr7101/` carries the
deep docs. This kit is the "clone one repo and flash today" artifact.

```
scp -O conwrt-aarch64-musl root@<flash-host>:/tmp/conwrt
sha256sum /tmp/conwrt   # must match expected.json (246c106d…)
```

## The recommended topology (S1): a spare port on a spare router

A spare OpenWrt router's br-lan is a dead-end LAN — nothing valuable
shares it — so a fresh unit's rogue DHCP lands somewhere harmless by
construction. Give the flash host a second runtime IP and run the sender
FROM the router:

```sh
ip addr add 192.168.1.2/24 dev br-lan        # runtime only
/tmp/conwrt zycast -i br-lan -t ras --loops 15 --delay-ms 10 \
    --confirm-specimen --expect-model 7101 /tmp/initramfs.bin
```

NO `--allow-raw`: the RAS gates are fixed — a genuine image passes them
(magic `0RDH` LE-stored + the nibble-packed model field `7101`); a
tar/sysupgrade container or wrong-model image is REFUSED before any
multicast. `--allow-raw` is for deliberate research payloads only.
Power-cycle the target via its own PoE injector (the NR7101 is
single-port PoE) ~20 s into the stream.

Alternative topologies (whole-LAN with the election overlay; laptop
direct ethernet) are documented in conwrt's `docs/PROVISIONING.md`.

## Preflight (the "is it working" list)

- [ ] target image sha256 recorded (proves delivery later)
- [ ] sender NOT already running: `pgrep` + 10 s of
      `tcpdump 'udp port 5631'` = 0 packets (two streams = flash-loop)
- [ ] one power-cycle path you control
- [ ] a capture running on the flash interface
- [ ] expected timings in view — the top user complaint is not knowing
      what "working" looks like

While it runs — the sender is fire-and-forget; the bootloader emits
NOTHING on entering its listen window; zero frames during the write is
NORMAL. Loop lines arrive ~76 s apart; 15 loops ≈ 19 min.

## The §1b discipline (the anti-brick rule)

NEVER power-cycle inside the write window — that is the wedge/brick
class. Sequence: start the sender (bounded loops, ≥ 15) → one power
cycle ~20 s in → hands COMPLETELY off until the sender ends + 10 min →
one final cycle → expect boot. Timings and the success/failure signal
table (LED states, PoE wobble, DAD/MLD first frames) are in
`expected.json` as data.

## Stage-2 identity (after the flash)

The stock stage-1 answers `ssh root@192.168.1.1` with an empty root
password. Build your identity overlay (your key, DHCP silenced, LAN
election or a static LAN IP) and sysupgrade — the exact commands are in
conwrt's `docs/PROVISIONING.md` §stage-2 and `docs/nr7101/NR7101-ZERO-TO-DATA.md`.

## Building the binary from source

The repo is public; the build is the standard aarch64 musl cross lane
(zig cc musl works; see conwrt's repo). The sha256 in `expected.json`
is the provenance pin — a self-built binary will differ, record yours.
