# Legion Miner Releases

Prebuilt binaries for Legion Miner, a multi algorithm miner with self-organizing
Legion farm coordination.

Grab a build from the releases page on [GitLab](https://gitlab.com/whiskyrelaxing-group/legion-miner-releases/-/releases) or [GitHub](https://github.com/whiskyrelaxing/legion-miner-releases/releases); they carry the same files.
Each release carries:

| file | platform |
|---|---|
| `legion-miner-linux-x86_64` | Linux x86_64 (glibc) |
| `legion-miner-linux-x86_64-musl` | Linux x86_64 (static, any distro or container) |
| `legion-miner-linux-aarch64-musl` | arm64 Linux, static (also termux) |
| `legion-miner-android-arm64.tar.gz` | Android arm64 (native) |
| `legion-miner-windows-x86_64.exe` | Windows x86_64 |
| `legion-miner-macos-*` | macOS (arm64 and x86_64) |
| `checksums.sha256` | sha256 of every file above |

Every platform also ships as a `.tar.gz` carrying the binary under a plain name,
for mining os integrations that install from an archive.

Verify a download:

    sha256sum -c checksums.sha256

## Usage

    legion-miner --pool pool.example.com:4444 --user <wallet> --clean

The Legion is on by default; `--standalone` mines alone. Boxes only pair with
others mining the same algorithm at the same pool or node, so Legions for
different coins stay separate on one network. Within a Legion, boxes form
companies: a captain takes its node's work to the members that follow it over
the same gossip and submits their blocks, credited to the finder. Ranks follow
the work, a sergeant over its own sticks and cpu, a lieutenant over the network
miners on its pool, a captain over a company, and the boxes settle them among
themselves. `--captain` makes a box lead whenever it is up, taking the company
over from a captain that did not ask to lead, and `--no-captain` keeps a box
out of the running, say one that hosts other work. Every block a box finds, or
submits for a member, gets a banner in its log.

A node that stops answering does not strand the Legion. A captain keeps the
lead through thirty seconds of silence, so a node restarted costs the company
nothing, then hands it to a box whose node answers. A box left without a node
says so on its status line with how long it has been, shows as `no node` on
the page, and is counted on the Legion line. After a minute with no work it
stops mining what it holds, and starts again when its node, or a captain, has
work for it.

Every flag takes two dashes, there are no short forms. Run
`legion-miner --help` for the full option set. `--clean` condenses the console
to a stats line and events.

The default thread count is computed for the machine AND the algorithm. RandomX
wants each thread's 2 MB scratchpad resident, so it gets (total L2 + L3) / 2 MB
clamped to the logical core count. sha256d's working set is an 80 byte header
and a 32 byte midstate, so it gets every logical core: measured on a 7840U that
is 16 threads rather than 12, worth 19%. `--threads` overrides either.

`--list-ifaces` shows every network interface a Legion heartbeat could leave
by, and why the others cannot:

    INTERFACE          ADDRESS          BROADCAST        WHY
    lo                 127.0.0.1        -                loopback
    tailscale0         100.66.188.88    -                no broadcast address
    wlp1s0             192.168.9.133    192.168.9.255    usable

By default a heartbeat goes out of every usable one, which finds peers wherever
they are, including across a bridge. A box with docker or vm interfaces can
narrow that with `--legion-iface <name>`, repeated for more than one. A name
that matches nothing is refused at startup rather than leaving the miner
broadcasting to nowhere. `--legion-peer host:48711`, one per box, reaches
boxes a broadcast cannot, across subnets or a vpn. Across the internet,
`--legion-peer tcp://host` links over tcp instead, and every box in that Legion
takes the same `--legion-secret`, which is also what lets a box accept those
links on tcp/48711. Naming one box is enough, the rest link to each other from
the roster it hands out, and where two boxes cannot link, a box linked to both
passes their company links and finds between them. Both ends prove they hold the secret before any gossip
flows and every frame is tagged with it, so a box that merely reaches the port
cannot join.

Background mining (`--background`) drops every mining thread to the lowest
scheduling priority, nice 19 on Linux and macOS, idle priority class on Windows,
so the miner yields the moment anything else wants the cpu. That is the whole
feature: the scheduler does this better than a polling loop can, so there is no
idle detection, no cpu cap, and no auto pause.

`--hash-feed` emits the `[hash]` visualizer feed, a few sampled hash prefixes a
second for a front end that draws them. Off by default, and paced to a total
rate rather than one per worker, so it reads the same on eight threads as on
sixty four.

## Algorithms

`--algo` selects one, defaulting to rx/0.

| algo | used by |
|---|---|
| `rx/0` | Monero, Tari, Salvium, and other stock RandomX chains |
| `rx/2` | RandomX v2, rx/0's dataset under the v2 vm; Auriq's cpu lane |
| `rx/sfx` | Safex |
| `rx/wow` | Wownero |
| `sha256d` | Bitcoin, Kvanta5, and Veil's asic lane |
| `scrypt` | Litecoin and Dogecoin |
| `xel/v3` | Xelis; `--algo xelis` names it too |
| `progpow` | Veil's gpu lane: a gpu when there is a usable one, cpu if not |
| `progpow-gpu` | the same lane, refusing to run without a gpu |
| `progpow-cpu` | the same lane, on the cpu deliberately |

Every algorithm is validated against real blocks from its own chain rather than
against published vectors: the tests reconstruct a mined block's hashing input
and reproduce the proof of work the network accepted. Nothing ships without that,
with one exception for now: no chain runs RandomX v2 yet, so rx/2 is held to
upstream's published v2 answers, in light and full mode, until a chain's blocks
can take their place.

RandomX comes from tevador/RandomX, vendored as a submodule pinned past v2.0.1
to upstream's 9d3e606, which carries the fixes since that release. The three
RandomX variants are separate builds of that source with their own parameters,
isolated at link time so they can live in one binary; v2 is a mode of the stock
build, so rx/2 shares rx/0's build and dataset. ProgPoW and
ethash come from the vendored implementation Veil's node validates with, and
XelisHash from the library Xelis's node validates with, at the revision its
release pins.

## Coins

`--coin` selects the chain for solo mining against a node; `--list-coins`
prints this table from the binary.

| chain | --coin | lanes | notes |
|---|---|---|---|
| Salvium | `salvium` | rx/0 | the default |
| Monero | `monero` | rx/0 | also the Tari merge mining proxy, pointed at by `--daemon` |
| Wownero | `wownero` | rx/wow | |
| Safex | `safex` | rx/sfx | |
| Veil | `veil` | rx/0, sha256d, progpow | one lane per run, named with `--algo`; the node needs `-miningaddress` |
| Bitcoin | `bitcoin` | sha256d | needs `--payout-address` and an asic to matter |
| Litecoin | `litecoin` | scrypt | needs `--payout-address` |
| Dogecoin | `dogecoin` | scrypt | needs `--payout-address` |
| Xelis | `xelis` | xel/v3 | the node's work feed; `--wallet` is the `xel:` address paid |
| Tari | `tari` | rx/0 | its own RandomX lane, from the node's mining endpoint; the node pays its own address |
| Kvanta5 | `kvanta5` | sha256d | pays only a P2QR or P2SH address, checked at startup |

Veil runs three proof of work lanes in parallel, each with its own difficulty,
and `--algo` picks which one to mine:

    legion-miner --coin veil --algo sha256d --daemon http://127.0.0.1:58812 \
      --rpc-user <user> --rpc-pass <pass>

A Bitcoin derived chain hands out the ingredients of a block rather than a
header, so the miner builds the block and `--wallet`, which `--payout-address`
also names, says who it pays.
The node itself checks the address, so a typo is a startup error. `--zmq` on
the node's zmq feed brings a new block to the miners the moment the node has it.

Litecoin can carry Dogecoin with it. `--merge dogecoin` tries every scrypt hash
against both chains: the Litecoin coinbase claims the Dogecoin block, each
chain's own bar decides whether a share is its block, and each block goes to
its own node. The merged chain's node is named with `--merge-daemon`,
`--merge-rpc-user`, and `--merge-rpc-pass`, and its blocks pay
`--merge-payout-address`. Left without a payout address, either node's wallet
supplies one. With `--stratum-port` the box is the merge mining pool for a
scrypt asic, a Goldshell say, which never knows a second chain rides along:

    legion-miner --coin litecoin --daemon http://127.0.0.1:9332 \
      --rpc-user <user> --rpc-pass <pass> \
      --merge dogecoin --merge-daemon http://127.0.0.1:22555 \
      --merge-rpc-user <user> --merge-rpc-pass <pass> --stratum-port 3335

Xelis hands out work itself, over a websocket on its node's rpc port, with no
pool in between. `--daemon` names the node and `--wallet` the `xel:` address a
block pays, which is checked before the node is asked. Each box holds its own
feed and the Legion splits the search between them. The node pings its miners
every five seconds, which is how a node between blocks is told from one that
has gone quiet:

    legion-miner --coin xelis --daemon http://127.0.0.1:8080 --wallet xel:<address>

Tari has a RandomX lane of its own beside the one it merges with Monero, and
its base node serves that lane to miners itself. Switch it on under
`[base_node]` in the node's config with `xmrig_proxy_enabled = true`, an
`xmrig_proxy_address` the miners can reach, and the
`xmrig_proxy_wallet_payment_address` its blocks pay. The node cuts each block
and pays that address, so the miner names no wallet:

    legion-miner --coin tari --daemon http://127.0.0.1:18085

Kvanta5 is a Bitcoin derived chain with one rule a miner has to know: every
output, the coinbase's included, must pay P2SH or its quantum resistant P2QR,
and its nodes reject a block paying anything else. The miner refuses at startup
a `--payout-address` that is neither, and `getnewaddress` in a Kvanta5 wallet
gives a P2QR one:

    legion-miner --coin kvanta5 --daemon http://127.0.0.1:55550 \
      --rpc-user <user> --rpc-pass <pass> --payout-address <address> \
      --zmq tcp://127.0.0.1:55551

A pool says "accepted" for a share and for a block alike, so a pool miner on its
own cannot tell which it just sent. Given `--zmq` on your own node's feed it
can: the node publishes the bar the next block has to beat, and a share past
that bar is a block, with its banner in the log, its count on the page, and its
place on the Scoreboard against the network. Without a node, pool mode counts
shares and the best share seen, as before.

## Usb asics

GekkoScience Compac F and Compac A2 sticks mine Bitcoin, Kvanta5, and Veil's
sha256d lane. `--asic auto` is the default: a box with sticks parks its cpu and splits
the work by what each stick measurably does. The Compac F's reset line and the
A2's usb interface are root only, so a stick run starts under `sudo` and gives
root back as soon as the sticks are open; no udev rules or group changes.
`--list-sticks` shows what a machine has.

## A pool for your network miners

`--stratum-port PORT` makes a box the solo pool for the network miners on your
lan, against your own node, sharing its Legion slice. It serves the stratum
Bitaxes, Antminers, Goldshells, and LuckyMiners speak for Bitcoin, Kvanta5,
Litecoin, and Dogecoin; xmrig's protocol for Salvium, Monero, Wownero, Safex, and Veil's
randomx lane; T-Rex's dialect for Veil's ProgPoW lane; and for Veil's sha256d
lane the plain Bitcoin stratum, so an AxeOS unit, a Bitaxe, a Lucky Miner, or a
NerdQaxe, mines Veil while the miner builds each Veil block itself, with the
SHA256dv dialect of cpuminer-opt-veil on the port after. Every miner gets a
coinbase of its own, version rolling where the chain allows it, and a share
difficulty that tunes itself to each miner. Veil's blocks pay the node wallet's
mining address, made there if it has none, or `--wallet`.

Antminers cannot mine Veil this way, since cgminer refuses the empty extranonce
Veil requires. Veil leaves only eleven version bits to roll where Bitcoin leaves
sixteen, so an AxeOS unit on an older firmware runs a Veil job again before its
firmware replaces it and about two thirds of its hashing repeats; the miner
credits what is new and logs the rest.

    legion-miner --coin veil --algo sha256d --daemon http://127.0.0.1:58812 \
      --rpc-user <user> --rpc-pass <pass> --stratum-port 3330

    legion-miner --coin monero --daemon http://127.0.0.1:18081 --wallet <address> \
      --stratum-port 3333

## Dashboard

`--stats-html PATH` writes a self contained page a browser can open, readable
on a phone, that refreshes in place; any static web server serves it. It is a
menu of views: Dashboard with the Legion's cards and the map of the search,
Miners with each box's rate, trend, share of the space, and blocks, and the
network miners under the box they mine through, Hosts with each box's
temperature, clock, power, hashes per joule, memory, and uptime, Scoreboard
with the block finds and the Legion's ten best shares, each against the
network's bar when it was found, and History with the Legion's rate over the
last day and week. One company is the page itself; a bar of companies across
the top appears only when there are several. Block finds link to the coin's
explorer where one is known, and `--explorer-url` takes a template with
`{height}` for a chain that is not listed.

Each miner keeps its own block and share totals in a
`<binary>-stats-<cluster>.dat` beside the binary, with the trends, the week,
and the scoreboard beside it, so a restart or an upgrade loses none of them.
Every miner advertises only its OWN totals over gossip, so peers restore each
other but nobody can vouch for a box's own history.

A Windows box reports its memory and clock on the Hosts view, a Mac its memory.
Their temperature and power, and a Mac's clock, sit behind a kernel driver or a
root only tool those systems do not ship, so the page leaves them blank.

## Gpu

`--algo progpow` mines Veil's ProgPoW lane on a gpu through Vulkan, which is
already present on a stock desktop, so nothing has to be installed. The cpu is a
fallback and hundreds of times slower; `--algo progpow-gpu` refuses to start
without a gpu rather than quietly crawling.

`--list-gpus` reports every device and whether it could actually mine, which
answers the real question rather than just listing hardware. `--gpu` picks one
by that number, several as a comma separated list, or `all`:

    legion-miner --coin veil --algo progpow --gpu all \
      --daemon http://127.0.0.1:58812 --rpc-user <user> --rpc-pass <pass>

Each gpu gets its own worker and its own slice of the nonce space, so two cards
divide the work between them.

Two discrete cards add up. An integrated gpu alongside a discrete one usually
does not: its dag lives in system memory, and the bandwidth it pulls from there
costs the discrete card about as much as the integrated one contributes.

The dag is 4.71 GiB and each gpu needs that much of its own memory. It is
generated on the device from a small light cache, about a minute the first time
a machine sees an epoch, then cached to disk and reloaded in seconds. An epoch
lasts 8175 blocks, roughly 5.7 days.

The shader is generated for the device it will run on, so a gpu whose buffers or
subgroups are shaped unusually gets a shader that suits it. Before mining, one
nonce is hashed on the gpu and on the cpu and the two have to agree: a gpu that
disagrees drops to the portable path, or refuses to mine, rather than hashing at
full speed and finding nothing.

## Upgrading

Keep a desktop build current in place, no reinstall:

    legion-miner --check-upgrade   # report if a newer build exists
    legion-miner --upgrade         # download, verify, and swap it in

The check compares this binary's checksum against the latest release, so a
rebuilt release of the same version is still detected.

Legion Miner is closed source. The binaries are free to use.
