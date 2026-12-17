# chan_sofia

`chan_sofia` is the Sofia-SIP based SIP channel driver for GABPBX. It is the
modern SIP implementation in the project and is designed to replace `chan_sip`
while preserving the public compatibility surface that existing systems depend
on.

The driver uses the Sofia-SIP NUA API for SIP stack handling and integrates
that stack with the GABPBX channel, RTP, realtime, AMI, CLI, dialplan function,
SRTP and bridging layers.

## Beyond `chan_sip`

`chan_sofia` is a drop-in replacement, but it is not limited to what `chan_sip`
did — a real SIP stack underneath let it pick up modern SIP features that
`chan_sip` never had. Highlights (each is documented in its own section below):

- **Registration & routing:** SIP Outbound (RFC 5626), Path (RFC 3327),
  Service-Route (RFC 3608) and GRUU — the registration extensions that make a
  PBX work cleanly behind edge proxies and SBCs.
- **Presence & voicemail:** outbound **PUBLISH (RFC 3903)** to a central presence
  server, a **generic outbound SUBSCRIBE** for any event package, an **outbound
  MWI SUBSCRIBE watcher**, and both **solicited and unsolicited MWI**.
- **Call signalling:** reliable provisionals / PRACK (RFC 3262), in-dialog UPDATE
  (RFC 3311), Q.850 Reason on BYE/CANCEL (RFC 3326), REFER transfer and
  out-of-dialog SIP MESSAGE.
- **Security:** mutual TLS (client-cert verification), TLS hardening, and digest
  auth with SHA-256 alongside MD5.
- **Diagnostics:** per-call **SIP history with a verbose call-analysis pass**
  (outcome, failure reason, timeline, negotiated codecs) and a capture filter,
  plus `sip notify`, `sip qualify peer`, `sip show channel` and
  `sip show channelstats`.

These are not on the `chan_sip` feature list — they are the reason to move.

## Design Goal

The primary goal is simple: make `chan_sofia` a drop-in `chan_sip`
replacement without copying avoidable historical bugs.

Operationally that means:

- Existing dialplans keep using `SIP`.
- Existing peers can stay in the `sippeers` realtime family.
- Existing `sip show ...` CLI habits continue to work.
- Existing SIP AMI action names continue to work.
- Existing dialplan functions keep their `SIP...` names.
- New behavior should use Sofia-SIP where the library already solves the SIP
  protocol problem better than local hand-written parsing.

## Resource Footprint and Performance vs chan_sip

All figures below are traceable to the source of each driver. They are
intended as a deployment-planning baseline, not a benchmark.

### Threads

`chan_sofia` spawns exactly four module-level threads at load time, in
`load_module` in `channels/chan_sofia.c`:

| Thread | Role |
| :-- | :-- |
| `sofia_thread` (`sofia_thread_func` calling `su_root_run`) | NUA event loop. All inbound and outbound SIP traffic — INVITE, REGISTER, OPTIONS, NOTIFY, PRACK, BYE, CANCEL — is dispatched here. Sofia-SIP's `tport_*` layer multiplexes UDP, TCP, TLS, WS and WSS sockets on the same loop. |
| `sofia_sched` (`ast_sched_thread_create`) | Managed scheduler thread for timed callbacks: T.38 5-second reINVITE abort, REFER transferer-leg BYE defer (32 s safety net), qualify retry, the RFC 3261 §14.1 re-INVITE retry after a `491`. |
| `sofia_reg_thread` (`sofia_reg_thread_func`) | Outbound REGISTER refresh when `chan_sofia` acts as a UAC against upstream providers. |
| `sofia_qualify_tid` (`sofia_qualify_thread`) | Periodic OPTIONS keepalive scheduling: a registered peer at its binding, a static `host=` peer at the address its INVITE goes to (a static peer whose probe got no answer at all is refused calls with `CHANUNAVAIL` until it answers again). |

There are no per-peer, per-call, per-contact or per-connection thread
creations anywhere else in `chan_sofia`. `grep -nE 'ast_pthread_create|pthread_create'`
against the source returns only the four sites above.

`chan_sip` for comparison creates:

- 1 monitor thread (`do_monitor`, `channels/chan_sip.c`) — analogous to
  `sofia_thread`.
- A detached worker thread per persistent SIP TCP/TLS session
  (`sip_tcp_worker_fn` in `channels/chan_sip.c`). This thread stays
  alive for the lifetime of the TLS connection. A deployment with N
  registered TLS endpoints carries N additional threads here.
- A detached short-lived thread per Park (`sip_park_thread` at
  `channels/chan_sip.c`) and per Pickup (`sip_pickup_thread` in
  `channels/chan_sip.c`). These do not accumulate.

Practical consequence: scaling to several thousand TLS endpoints multiplies
the `chan_sip` thread count by that endpoint count plus a constant. On
`chan_sofia` the thread count is constant. Each Linux thread carries an 8 KB
minimum pthread stack plus kernel scheduler state, so the per-thread cost
adds up at large endpoint counts.

### Memory per peer

`struct sofia_peer` (`channels/sofia/include/chan_sofia_internal.h`) carries:

- `AST_DECLARE_STRING_FIELDS(...)` with about two dozen string fields
  (`name`, `secret`, `md5secret`, `context`, `host`, `defaultuser`,
  `fromuser`, `fromdomain`, `regexten`, `callbackextension`,
  `subscribecontext`, `accountcode`, `disallowed_methods`, `callerid`,
  `cid_name`, `cid_num`, `cid_tag`, `nonce`, `outboundproxy`, `srtpcipher`,
  `mohinterpret`, `mohsuggest`, `language`, `parkinglot`,
  `lockuseragent_prefixes`). Pooled storage: empty fields point at a shared
  empty string; populated fields use `length + 1` bytes from the per-struct
  pool. Typical pool footprint: 256-1024 bytes depending on the peer's
  configuration.
- A few dozen `int` fields covering NAT mode, DTMF mode, codec preferences,
  encryption, call counters, session timer parameters, transfer policy, MWI,
  qualify and RTP timeouts.
- Three `struct ast_sockaddr` slots (`addr`, `src_addr`, `defaddr`),
  136 bytes each.
- Three `struct timeval` slots for qualify and response timing.
- One `ast_mutex_t`.
- Pointers to optional structures: `struct ast_ha *ha`,
  `struct ast_ha *contactha`, `struct ast_ha *directmediaha`,
  `struct ast_dnsmgr_entry *dnsmgr`, `struct ast_variable *chanvars`,
  `struct ao2_container *contacts`, `nua_handle_t *nh`,
  `nua_handle_t *qualify_nh`, `nua_handle_t *mwi_subscription_handle`.

Headline estimate for a configured peer that is not yet registered and has
no auxiliary lists: about 2-3 KB.

Each registered contact is a separate `struct sofia_contact`
(`channels/sofia/include/chan_sofia_internal.h`):

```c
struct sofia_contact {
    char contact_uri[256];
    char host[64];
    int port;
    char transport[8];
    char user_agent[64];
    time_t expires;
    struct ast_sockaddr src_addr;
    int active_calls;
};
```

About 640 bytes per contact including the `ao2` ref-count header and hash
slot in `peer->contacts`. Six contacts under a peer therefore add roughly
3.8 KB on top of the bare peer cost.

Optional per-peer structures add memory only when used:

- Each `permit` or `deny` ACL rule in `ha`, `contactha` or `directmediaha`
  is roughly 24 bytes.
- A `dnsmgr` entry exists only when the peer's `host=` is a hostname rather
  than an IP literal.
- Each `setvar=` or `header=` entry on a peer adds an `ast_variable` node
  (about 40 bytes plus the name and value strings).

Sofia-SIP allocates `nua_handle_t` storage in its own `su_home`. A registered
peer typically owns one main handle. A peer with `qualify=yes` carries a
second handle for OPTIONS. A peer with mailboxes carries a handle for MWI
SUBSCRIBE. Each handle is on the order of 1-2 KB inside Sofia-SIP.

`chan_sip`'s `struct sip_peer` (`channels/sip/include/sip.h`) defines
around 60 typed fields plus its own `AST_DECLARE_STRING_FIELDS` block and
embedded buffers. Bare cost is similar in order of magnitude (a few KB),
with the main difference being that `chan_sip` inlines a single contact-
oriented address into `sip_peer` while `chan_sofia` separates the contact
into its own refcounted object.

### Memory per active call

`struct sofia_pvt` (`channels/sofia/include/chan_sofia_internal.h`) carries about 40
typed fields, an `AST_DECLARE_STRING_FIELDS` block with around 20 strings,
several embedded `ast_sockaddr` slots, fork bookkeeping, scheduler IDs, and
pointers to the RTP and SRTP contexts. Direct cost: about 3-5 KB.

Each active call also carries:

- An `ast_channel` from the GABPBX core (about 4-6 KB).
- An `ast_rtp_instance` for audio (about 4-8 KB).
- A second `ast_rtp_instance` when video is in the SDP.
- One `nua_handle_t` (about 1-2 KB inside Sofia-SIP).
- An `srtp` and optional `vsrtp` context when `encryption=yes` (about 2 KB
  each).

Total per active audio call: roughly 15-25 KB.

When `chan_sofia` forks an outbound INVITE to multiple live contacts (the
typical desk-phone-plus-softphone case), the master `sofia_pvt` is created
once and child `sofia_pvt` objects are spawned per contact at
`sofia_call()` in `channels/chan_sofia.c`. Each child carries its own `nua_handle_t`
and SDP/SRTP state but does not own the `ast_channel`; only the master
participates in the `peer->inUse` counter. A ring to six contacts therefore
costs roughly six times the per-child overhead (about 35 KB transient
extra) and counts as one ringing call against `call-limit`.

### Throughput and scaling ceiling

Both drivers serialise SIP request dispatch through a single thread
(`do_monitor` in `chan_sip`, `sofia_thread` in `chan_sofia`). That means SIP
throughput per process is CPU-bound on one core in both cases. Sofia-SIP's
implementation is generally faster than the equivalent hand-rolled paths in
`chan_sip` and avoids the per-connection thread context-switch cost on
TCP/TLS, but the architectural ceiling is the same: one core per SIP loop.

Deployments that need to scale SIP throughput beyond what one CPU core
provides typically front the PBX with an SBC and shard endpoints across PBX
instances. That model is unchanged by the choice of SIP driver.

### Keeping the single thread fast: O(1) state and bounded offload

The single-thread ceiling above is exactly why the per-event cost on that thread
matters. `chan_sofia` keeps that cost low the way Kamailio keeps its location and
dialog stores fast — O(1) data structures — and is beginning to take blocking work
off the thread the way Kamailio (asynchronous usrloc/workers) and FreeSWITCH
(thread pools) do.

**O(1) peer and dialog lookups.** Peers and active dialogs are held in real hash
tables with proper hash functions, so a deployment with thousands of registered
peers and a high call rate never degrades the per-event cost to a linear scan. The
bucket caps are sized for a load factor well below 1 into tens of thousands of
peers and high concurrent-dialog/presence volume (all prime — primes give an even
bucket distribution and drop the modulo's dependence on the hash's low bits):

```c
#define MAX_PEER_BUCKETS        65521  /* prime < 2^16: ~50k peers at load factor < 1 */
#define MAX_PEER_IPPORT_BUCKETS 16381  /* prime: by-source-IP trunk index (static-host trunks only) */
#define MAX_DIALOG_BUCKETS      32749  /* prime: concurrent-dialog headroom */
/* presence 65521, publications 32749, blacklist 4093 — all prime */
```

The bucket array is allocated once and lives for the process; because it is
`calloc`'d, an empty large table costs almost no resident memory (the unused
buckets stay on lazy zero pages) and fills in only as it is used.

**Fast string hashing — XXH3-64.** Every one of those tables (and every other
`ao2` container in the core: device state, channels, formats, …) is keyed through
`ast_str_hash`. GabPBX hashes it with **XXH3 (64-bit, xxHash 0.8.3)** instead of the
classic byte-at-a-time multiply hash:

| | classic byte-wise hash | XXH3-64 (this build) |
|---|---|---|
| processing | one byte per step | wide 8-byte words + strong final avalanche |
| short-key speed | baseline | markedly faster (fewer steps per key) |
| distribution | good at prime sizes, weak in the low bits | excellent at every table size |

On real-world short keys (peer names, contexts, device names) XXH3-64 is the
fastest of the candidates measured while matching the others on collision rate, so
lookups get cheaper with no distribution trade-off. The implementation is a small,
self-contained, dependency-free header (`include/gabpbx/xxh3_64.h`, XXH3-64 only)
with the hot path fully inlined — no external library and no extra build flags. The
case-insensitive variant (`ast_str_case_hash`) folds keys to ASCII-lowercase in
fixed stack windows, so it never allocates.

Measure it on your own build and hardware:

```
*CLI> core test hash [iterations]
String hash benchmark
  algorithm  : XXH3-64 (xxHash 0.8.3)
  iterations : 5000000  (cycling 20 sample keys, avg 12.1 bytes)
  ast_str_hash      :   104.28 Mhash/s   1257 MB/s   9.59 ns/hash
  ast_str_case_hash :    56.03 Mhash/s    675 MB/s  17.85 ns/hash
```

You can inspect live table health (load, longest chain, collisions, chi-squared)
with `core show ao2` and, for chan_sofia's own tables, `sip show hashstats`.

**Bounded REGISTER offload pool (`register_pool`, default OFF).** The one place a
slow back end can stall the whole signaling thread is the realtime-database write
that follows each REGISTER: under a registration storm against a slow database,
every queued INVITE and OPTIONS waits behind those writes. With `register_pool=yes`
the realtime-DB writes for REGISTER are handed to a small fixed pool of worker
lanes keyed by AOR — per-AOR ordering is preserved while the signaling thread
returns immediately. The pool is bounded (fixed lane count and a fixed in-flight
cap, so it cannot grow without limit under load), ships behind a kill-switch that
is **OFF by default** (behavior is byte-for-byte the legacy inline path until you
enable it), and is reversible at runtime with `sofia reload`.

This is Phase 1 — it offloads only the database write, and it ships "dark" so the
win can be measured on a real deployment before it is trusted. The direction is a
signaling thread that never blocks on the database, which is what lets Kamailio and
FreeSWITCH absorb carrier-scale registration churn; later phases move more of the
REGISTER path onto the bounded pool as the Phase 1 numbers justify it.

### Where chan_sofia clearly wins

- Large fleets of TLS endpoints — `chan_sip` carries a thread per
  connection, `chan_sofia` does not.
- Phones behind misbehaving NATs that rotate the source port on every
  REGISTER — `chan_sofia` stores each Contact in a separate refcounted
  object and evicts the oldest when `max_contacts` is reached, while still
  counting the call as one regardless of how many parallel rings fire.
- Multi-device users on the same SIP credentials — `chan_sofia` forks the
  outbound INVITE in parallel and the first device that answers wins; the
  `call-limit` counter sees the call as one, not as the number of contacts.

### Where the choice is closer

- Single-core SIP throughput, since both drivers ultimately funnel through
  one thread.
- Per-peer config size for a peer with rich `setvar`/`header`/ACL lists —
  both drivers allocate variable-size auxiliary lists; the bulk of the cost
  is the user-supplied content, not the driver.

## Mutual Exclusion With chan_sip

`chan_sofia` and `chan_sip` must not be loaded at the same time.

They register the same public names:

- Channel technology: `SIP`
- CLI commands: `sip show peers`, `sip show peer`, `sip set debug`, etc.
- AMI actions: `SIPpeers`, `SIPshowpeer`, `SIPqualifypeer`, etc.
- Realtime family: `sippeers`
- Dialplan functions: `SIPPEER`, `SIPCHANINFO`, `SIP_HEADER`,
  `CHECKSIPDOMAIN`

Use one SIP driver per GABPBX process.

Recommended `modules.conf`:

```ini
noload => chan_sip.so
load => chan_sofia.so
```

Restart GABPBX after changing the active SIP driver. Do not rely on a simple
module reload when switching between `chan_sip` and `chan_sofia`.

## Concurrency and Reliability

`chan_sofia` runs all SIP signalling on a single Sofia-SIP event-loop thread.
That thread owns the mutable peer and dialog state, and configuration reload is
dispatched onto the same thread, so signalling and reload never run at the same
time. Every other thread — dialplan, CLI, AMI, bridge/RTP, the scheduler, and
the registration and qualify helpers — only reads that state, and does so under
a lock.

The lock order is hard and never inverted:

```
channel-lock -> pvt-lock -> peer-family (the peer ao2 lock and the peer mutex)
```

The model is written down as a single authoritative block at the top of
`channels/chan_sofia.c`; every inline lock note in the file is an instance of
it. The rules that keep the driver safe under load:

- Freeable peer data (string fields, ACL lists, channel variables) read off the
  SIP thread is copied under the peer lock before use, because a configuration
  reload can free and rebuild it. The two global ACL lists, `localnet` and the
  contact ACL, have dedicated read-write locks for the same reason — so
  `sip reload` is safe while calls are active.
- An in-dialog request or response carries its dialog as the handle context, but
  a hangup on the channel thread can free that dialog at the same moment. The
  dispatcher revalidates the dialog and holds a reference for the whole handler,
  so the re-INVITE, REFER, INFO, ACK, MESSAGE, BYE and CANCEL handlers can never
  dereference a freed dialog.
- A lock is never held across a blocking or channel-locking call (the SIP stack,
  DNS, music-on-hold, channel-variable application). Such values are copied
  first, the lock is released, then the call is made.

These paths are verified with a repeatable stress procedure: a SIP call flood
together with a `sip reload` loop, run under a thread-debug (`DEBUG_THREADS`)
build so held locks and lock order can be inspected with `core show locks`. The
current driver passes that load with no crash, deadlock or memory error.

Every out-of-dialog request the driver answers is also a memory question. Sofia-SIP
creates a fresh handle for each such request and, once the application has been
given it, never frees it, whatever the final status. `chan_sofia` therefore destroys
that handle itself as soon as the final response is queued — a REGISTER, an
OPTIONS, a MESSAGE, an out-of-dialog INFO, REFER or NOTIFY, a rejected SUBSCRIBE,
an INVITE rejected before its dialog object exists — through one guarded helper that
never touches a handle bound to a live dialog. The only handles kept are the ones
something owns: the flow watch of a tcp/tls/ws/wss binding, a pending delayed
challenge, a subscription, a call. Since 1.9.7 a registrar's live handle count is
verified to stay flat under REGISTER floods, where it used to grow by one per
REGISTER.

## Source Map

`chan_sofia` is built as one loadable module (`chan_sofia.so`) from a driver core plus a set of
cohesive subsystem modules under `channels/sofia/`. The build links `chan_sofia.o` together with
every `channels/sofia/*.c` automatically (a wildcard rule in `channels/Makefile`), so a new module
file is picked up without touching the build system.

`channels/chan_sofia.c` is the **driver core**: the channel technology vtable (call/answer/hangup/
indicate/read/write/bridge), module load/unload, the single `sofia_thread` bootstrap, the
`sofia_event_callback` dispatcher (the handle-magic discriminator that keeps call dialogs, peers and
subscriptions from being confused — the central safety seam), digest authentication, the call/dialog
request handlers (INVITE/ACK/BYE/CANCEL/RE-INVITE/REFER/INFO/MESSAGE), inbound REGISTER processing,
and the configuration and peer lifecycle. These share the per-call and per-peer state too closely to
separate, so they stay together.

The subsystems that form clean functional boundaries live in their own files:

```text
channels/chan_sofia.c                 Driver core (vtable, event dispatch, auth, call/register/config)
channels/sofia/sofia_sdp.c            SDP offer/answer: parse, generate, hold, crypto attributes
channels/sofia/sofia_t38.c            T.38 fax negotiation state machine
channels/sofia/sofia_presence.c       Presence / BLF SUBSCRIBE -> NOTIFY engine
channels/sofia/sofia_publish.c        Outbound PUBLISH (RFC 3903) publisher
channels/sofia/sofia_subscribe.c      Outbound MWI SUBSCRIBE (watcher) -> local MWI inject
channels/sofia/sofia_ami.c            AMI manager actions (SIPpeers/SIPshowpeer/SIPshowregistry/...)
channels/sofia/sofia_cli.c            CLI commands (sip show peers/settings/registry, set debug, ...)
channels/sofia/sofia_blacklist.c      Failed-auth blacklist engine
channels/sofia/sdp_crypto.c           SDP a=crypto (SDES) attribute handling
channels/sofia/srtp.c                 SRTP key/policy lifecycle
channels/sofia/include/                Per-module API headers + chan_sofia_internal.h (shared model)
configs/sofia.conf.sample
doc/realtime_sippeers.txt
doc/realtime_sipregs.txt
configs/res_pgsql.conf.sample
```

`channels/sofia/include/chan_sofia_internal.h` holds the types and declarations shared across the
driver core and the subsystem modules (the peer, per-call and configuration structs, the model
constants and enums, and the cross-module function prototypes). Each module keeps its own internal
state private and exposes only the narrow API the rest of the driver calls.

Supporting subsystems used by `chan_sofia`:

```text
main/rtp_engine.c
main/udptl.c
main/manager.c
main/pbx.c
main/channel.c
main/bridging.c
main/dnsmgr.c
main/dsp.c
res/res_srtp.c
codecs/codec_opus.c
```

## Build Requirements

`chan_sofia` links against Sofia-SIP:

```text
lsofia-sip-ua
```

The current make rules use:

```text
-I/usr/local/include/sofia-sip-1.13
-L/usr/local/lib -lsofia-sip-ua
```

Install Sofia-SIP into `/usr/local` unless you also adjust the build rules.

Typical Sofia-SIP build:

```sh
cd ../sofia-sip
./configure --prefix=/usr/local
make
make install
ldconfig
```

The commands above assume the Sofia-SIP sources sit beside the GABPBX tree, that is, `../sofia-sip` from the
GABPBX tree.

If you see this build error:

```text
[CC] chan_sofia.c -> chan_sofia.o
chan_sofia.c:120:10: fatal error: sofia-sip/nua.h: No such file or directory
  120 | #include <sofia-sip/nua.h>
      |          ^~~~~~~~~~~~~~~~~
compilation terminated.
make[1]: *** [/opt/gabpbx/Makefile.rules:108: chan_sofia.o] Error 1
make: *** [Makefile:369: channels] Error 2
```

then Sofia-SIP headers are missing from the compiler include path. Install
Sofia-SIP to `/usr/local`, then verify:

```sh
test -f /usr/local/include/sofia-sip-1.13/sofia-sip/nua.h
test -f /usr/local/lib/libsofia-sip-ua.so || test -f /usr/local/lib/libsofia-sip-ua.a
ldconfig -p | grep sofia-sip-ua
```

After that, build GABPBX again:

```sh
cd /opt/gabpbx
./configure
make menuselect
make -j$(nproc)
make install
```

Inside `make menuselect`, enable or verify before running the final build:

```text
Channel Drivers -> chan_sofia
```

For Opus media with `chan_sofia`, also enable:

```text
Codec Translators -> codec_opus
```

## Runtime Verification

Start GABPBX:

```sh
gabpbx -vvvc
```

Or connect to an existing instance:

```sh
gabpbx -r
```

Useful checks:

```text
*CLI> module show like sofia
*CLI> sip show settings
*CLI> sip show peers
*CLI> sip show peer <peer>
*CLI> sip show channels
```

If `chan_sofia.so` does not load, check:

- `chan_sip.so` is not already loaded.
- Sofia-SIP headers are in `/usr/local/include/sofia-sip-1.13`.
- `libsofia-sip-ua` is in `/usr/local/lib`.
- `ldconfig` has been run after installing Sofia-SIP.
- `res_srtp.so` is loaded if SRTP/encryption is required.

## Configuration File

Main file:

```text
/etc/gabpbx/sofia.conf
```

Sample:

```text
configs/sofia.conf.sample
```

The file follows the `sip.conf` style. The intent is to let operators migrate
from `chan_sip` with minimal changes.

Minimal configuration:

```ini
[general]
context=default
bindaddr=0.0.0.0
bindport=5060
allowguest=no
realm=gabpbx

[phone100]
type=peer
host=dynamic
secret=change-this-secret
context=internal
disallow=all
allow=opus
allow=alaw
allow=ulaw
dtmfmode=auto
nat=force_rport,comedia
directmedia=no
maxcontacts=3
call-limit=3
```

Dialplan use remains compatible:

```ini
exten => 100,1,Dial(SIP/phone100,30)
```

A call always goes through a peer declared in `sofia.conf` or in the realtime
table: `SIP/<peer>`, `SIP/<peer>/<number>` or `SIP/<number>@<peer>`. A target
that names no peer (a host name, an address, `user:secret@host`) is refused and
no INVITE leaves (`Sofia: call to '<target>' refused: it is not a declared
peer`, DIALSTATUS `CHANUNAVAIL`); `chan_sip` would call it as a host.

Some older comments or examples may refer to `SOFIA/...`; for the drop-in
driver interface, prefer the public `SIP/...` technology.

### More options, as in `sip.conf`

Most of the `sip.conf` vocabulary is documented with the feature it drives, further down this page.
These are the remaining options `chan_sofia` reads, with what each one does in `chan_sofia` (not in
`chan_sip`). `[general]` options are parsed in `sofia_parse_general_config()`, peer options in
`sofia_apply_peer_variables()` (realtime) and `sofia_parse_peer_config()` (file), all in
`channels/chan_sofia.c`; a `[general]` value marked as a peer default is copied to every peer that
does not set its own.

| Option | Scope | Default | What it does |
|---|---|---|---|
| `allowexternaldomains` | `[general]` | `yes` | With `no` and at least one local domain (`domain=` or `autodomain`), an INVITE whose Request-URI host, or a REFER whose Refer-To host, is not a local domain gets `403`. With `no` and no local domain it is set back to `yes` with a warning. |
| `amaflags` | peer | channel default | `default`, `omit`, `billing` or `documentation`, copied to the AMA flags of the peer's calls. |
| `autodomain` | `[general]` | `no` | On every load adds to the local domains the bind addresses (`bindaddr`, `tlsbindaddr`, `wsbindaddr`, unless empty or a wildcard), `externaddr` and the host name. Local domains feed `allowexternaldomains`, `domainsasrealm`, `CHECKSIPDOMAIN()` and the presence domain check. |
| `buggymwi` | peer | `no` | Sends the MWI body line as `Voice-Message: N/M`, without the ` (0/0)` suffix some phones cannot parse. |
| `cid_number`, `fullname` (alias `cid_name`) | peer | empty | The peer's caller-ID number and name: on an inbound call they replace the `From` ones under `apply_peer_callerid=yes` when no trusted RPID/PAI was accepted; on an outbound call they are the `From`/RPID fallback when the channel's connected line has none (before `fromuser`). |
| `cos_audio`, `cos_video` | `[general]` | `0` | 802.1p priority (`SO_PRIORITY`) of each call's audio / video RTP socket. |
| `default_allowtransfer` (alias `allowtransfer`) | `[general]`, peer default | `yes` | A REFER on a call of a peer with `allowtransfer=no` gets `603 Declined` and the manager event `TransferRejected`. |
| `default_mohinterpret` (alias `mohinterpret`) | `[general]`, peer default | empty | Music-on-hold class played to the peer when the other side holds the call. |
| `default_mohsuggest` (alias `mohsuggest`) | `[general]`, peer default | empty | Music-on-hold class suggested to the other side when the peer holds the call (re-INVITE or UPDATE). |
| `default_srtpcipher` (alias `srtpcipher`) | `[general]`, peer default | `AES_CM_128_HMAC_SHA1_80` | Comma-separated SDES suites, offered in that order as `a=crypto` lines to an `encryption=yes` peer; unknown names are skipped with a warning. |
| `defaultexpiry` (alias `defaultexpirey`) | `[general]`, peer default | `120` | Expiry given to an inbound REGISTER that asks for none (no `;expires`, no `Expires`), and the `Expires` of a `register =>` line without `~expiry`. Per peer: `expiresecs`. |
| `domain` | `[general]` | none | `domain=<host>[,<context>]`, one line per local domain (as in `chan_sip`). Local domains feed `CHECKSIPDOMAIN()`, `allowexternaldomains`, `domainsasrealm` and the presence domain check; with at least one, a REGISTER whose address-of-record (`To`) is in another domain is refused before any account is looked up, with the answers of an unknown name (RFC 3261 §10.3, step 5). The context is read and not used (in `chan_sip` it receives guest calls; `chan_sofia` challenges every unknown caller), and a notice at load says so. `sip show domains` lists them. |
| `domainsasrealm` | `[general]` | `no` | The digest realm is the `From` host if it is a local domain, else the `To` host if it is, else `realm`. |
| `dynamic_exclude_static` (alias `dynamic_excludes_static`) | `[general]` | `no` | Every peer whose `host=` is an IP address adds a `deny` of that address to the global contact ACL, so nobody can register a Contact there. Once that ACL has any rule, a REGISTER Contact whose host is not an IP address is refused too (as is the placeholder host of a WebRTC client). |
| `externtcpport`, `externtlsport` | `[general]` | bind port | The port written with `externaddr` in our `Contact` and `From` toward a peer outside `localnet` with `transport=tcp` / `tls`, and in the MWI `Message-Account`. |
| `match_auth_username` | `[general]` | `no` | The account of an inbound REGISTER or INVITE is the `username` of its `Authorization` (or `Proxy-Authorization`), not the `From` user. |
| `maxcallbitrate` | `[general]`, peer | `384` | Writes `b=CT:<value>` after `m=video` in the SDP we send; `0` writes none. Only SDPs with video. |
| `maxexpiry` (alias `maxexpirey`) | `[general]` | `3600` | Caps the expiry granted to each REGISTER Contact, and bounds how long a stored realtime registration is trusted when the peer is loaded. |
| `maxforwards` | `[general]`, peer | `70` | `Max-Forwards` of the INVITEs, re-INVITEs and REGISTERs we send (1-255). |
| `minexpiry` (alias `minexpirey`) | `[general]` | `60` | A REGISTER Contact or a presence SUBSCRIBE asking for less (and not `0`) gets `423 Interval Too Brief` with `Min-Expires`; a REGISTER also raises `RegisterIntervalRejected`. |
| `mwi_expiry` (aliases `mwiexpiry`, `mwiexpirey`) | `[general]` | `3600` | Cap and default of the expiry of an inbound MWI SUBSCRIBE, and the `Expires` of an outbound `mwi_subscribe=`. |
| `notifymime` (alias `notifymimetype`) | `[general]` | `application/simple-message-summary` | `Content-Type` of every MWI NOTIFY, solicited or not. |
| `publish_transport` | `[general]` | UDP | `;transport=` (`tcp`, `tls`, `ws`, `wss`) of outbound PUBLISHes; forced to `tls` when `publish_server` is `sips:` or TLS. |
| `regcontext` | `[general]` | empty (off) | On every `200` to a REGISTER adds `exten => <regexten or name>,1,Noop(<peer>)` to this context (several joined with `&`, each with its own `@context`), and removes it when the peer unregisters. The context must exist in the dialplan. |
| `regextenonqualify` | `[general]` | `no` | Also adds and removes that extension when qualify finds the peer reachable or unreachable. |
| `register_pool_workers` | `[general]` | `0` (CPUs/2+1, 2-16) | Threads of the pool that takes the realtime REGISTER writes off the SIP thread (`register_pool=yes`). Fixed at the first load: a change needs a restart. |
| `rtsavesysname` | `[general]` | `no` | Realtime registration updates also write `regserver=<systemname>`. |
| `sip_capture_id` | `[general]` | `200` | HEP capture-agent id sent with `sip_capture_address`. |
| `storesipcause` | `[general]` | `no` | `yes`: every SIP response a call's dialog receives from the far end (any method, 1xx included) is kept in `MASTER_CHANNEL(HASH(SIP_CAUSE\|<channel name>))` as `SIP <code> <phrase>`; after a `Dial`, `${HASH(SIP_CAUSE\|<dialed channel>)}` on the calling channel says what the called side answered. A response the stack made itself (timeout, transport error) is not kept. |
| `t1min` | `[general]` | `100` ms | Floor of `timert1` (and of a peer's), and the base of `timerb` when that one is invalid. A change of T1 or Timer B needs a restart. |
| `t38_maxdatagram` (alias `global_t38_maxdatagram`) | `[general]`, peer default | none | When larger than the far end's `T38FaxMaxDatagram`, replaces it; it never lowers it. |
| `tlscertdir` (alias `tlscertfile`) | `[general]` | empty | Certificate directory, or the certificate file itself. Without a usable certificate the TLS and WSS listeners are disabled with an ERROR. A change needs a restart. |
| `tlsverifyserver` (alias `tlsverify`) | `[general]` | `no` | Verifies the server certificate (chain, subject, date) of the TLS connections we open. WSS has its own TLS set-up, not governed by it. A change needs a restart. |
| `tos_audio`, `tos_video` | `[general]` | `0` | TOS/DSCP (IPv6 traffic class) of each call's audio / video RTP socket. |
| `tos_sip` | `[general]` | `0` | TOS of the SIP transport sockets, set when the SIP stack starts; a reload does not change it. |
| `trunkname` | peer | — | Clears the peer's caller-ID name; a later `fullname`, `cid_name` or `callerid` sets it again. |

Read for `sip.conf` compatibility and with no effect: `autocreatepeer`, `compactheaders`, `cos_sip`,
`cos_text`, `directrtpsetup`, `legacy_useroption_parsing`, `mwi_from`, `notifyringing`, `tos_text`;
`matchexternaddrlocally` (alias `matchexterniplocally`) and `subscribe_network_change_event` are only
shown by `sip show settings`.

## Architecture

At runtime, `chan_sofia` is built around these major pieces:

- A Sofia-SIP NUA root and event thread.
- Peer storage in `ao2_container`.
- Dialog storage in `ao2_container`.
- Contact storage per peer for multi-contact registration.
- RTP glue registered with the GABPBX RTP engine.
- UDPTL glue for T.38/Fax related paths.
- A scheduler thread for timed operations that must not block the SIP stack.
- Registration and qualify worker threads.
- CLI command registration under the existing `sip ...` namespace.
- AMI action registration under the existing `SIP...` namespace.
- Dialplan applications and functions for SIP compatibility.

Threading note:

Sofia-SIP handles and NUA operations must run on the Sofia thread. AMI actions
that need to touch Sofia-SIP dispatch work back to the Sofia root thread
instead of calling NUA directly from the manager thread.

## Compatibility Surface

`chan_sofia` preserves the important external names:

```text
Channel technology: SIP
Realtime family:   sippeers
Config style:      sip.conf compatible, using sofia.conf
CLI namespace:     sip ...
AMI namespace:     SIP...
Dialplan funcs:    SIPPEER, SIPCHANINFO, SIP_HEADER, CHECKSIPDOMAIN, CHANNEL() SIP items
```

Migration rule:

```text
Existing dialplan and monitoring should keep working when it depends on the
public SIP names, but behavior should be verified in staging before production.
```

### Channel names and call pickup

`chan_sofia` names a call's channel as `chan_sip` does, `SIP/<device>-<8 hex digits>`
with a per-call serial (`sip_new()` in `channels/chan_sip.c`):

- an inbound call is named after the peer it was matched to (by name, address or
  digest), or after the From domain when no peer matched;
- an outbound call is named after the dialled host (`SIP/bob`, `SIP/600@trunk` and
  `SIP/trunk/600` give `SIP/bob-...`, `SIP/trunk-...`, `SIP/trunk-...`).

Two calls of one device never share a name, and what takes the device from the
channel name by cutting at its last `-` gets the right device, also for a peer whose
name has a `-`: `PickupChan`, `SoftHangup`, the attended-transfer callback, the
parking return and the device-state updates of the core. `SIPCHANINFO(peername)` is
not affected.

Call pickup works as with `chan_sip`:

- **Group pickup.** An INVITE to the `features.conf` `pickupexten` does not run the
  dialplan: it takes a ringing channel whose `callgroup` shares a group with the
  caller's `pickupgroup` (set per peer in `sofia.conf` or realtime). A failed pickup
  is answered `403`; with `allowoverlap=yes` a beginning of the `pickupexten` gets
  `484`.
- **Directed pickup** from the dialplan: `PickupChan(SIP/<peer>)` takes the ringing
  channel named exactly so (a full channel name such as `SIP/bob-0000001a`), then a
  ringing `SIP/<peer>-<suffix>`. The name is never used as a bare prefix, so
  `PickupChan(SIP/bob-2)` does not take `SIP/bob-20`. Several devices can be listed
  with `&`, and the `p` option matches any channel whose name starts with the given
  text. `Pickup(<exten>@<context>)` takes a ringing call to that extension in that
  context.

## SIP Protocol Coverage

Current source implements or routes the important SIP methods through
Sofia-SIP:

- `REGISTER`
- `INVITE`
- `ACK`
- `BYE`
- `CANCEL`
- `OPTIONS`
- `SUBSCRIBE`
- `NOTIFY`
- `REFER`
- `MESSAGE`
- `INFO`
- `PUBLISH`
- `PRACK`
- `UPDATE`

Primary implemented call flows:

- In-dialog `UPDATE` (RFC 3311): an inbound `UPDATE` on a confirmed dialog is
  answered directly — a no-SDP `UPDATE` is a target-refresh (`200 OK` with no
  body), and an `UPDATE` carrying an SDP offer is renegotiated like a re-INVITE
  (validate-then-commit; `488` if unacceptable) with an SDP answer. The `200`
  reflects the peer's session-timer policy (RFC 4028) and carries the GRUU
  target-refresh Contact when `gruu` is enabled. Glare (an offer we already have
  in flight) returns `491`, and an offer before the dialog is confirmed returns
  `500` with `Retry-After`. `UPDATE` is advertised in `Allow`.

- Session refresh (RFC 4028). When `chan_sofia` is the refresher it refreshes with an `UPDATE`
  without SDP if the peer's `Allow` lists `UPDATE`, otherwise with a re-INVITE carrying the
  current SDP (never the first INVITE's offer; an unchanged SDP keeps its `o=` version, RFC 3264
  §8). A peer that refuses the `UPDATE` gets re-INVITEs from then on. `[general] session-minse`
  (at least 90) is the minimum the SIP stack enforces on a first INVITE: a lower
  `Session-Expires` is answered `422` with that `Min-SE`. A peer's own, larger `session-minse`
  gets the same `422` with its value when the INVITE says `Supported: timer`; a request without
  it (INVITE, re-INVITE or UPDATE) is accepted at the interval it asked for, never raised
  (RFC 4028 section 9).

- Dynamic endpoint registration.
- Inbound calls from peers.
- Outbound calls to peers and trunks.
- Direct media decisions.
- RTP setup and codec negotiation.
- SIP REFER based transfers.
- Qualify probes.
- MWI SUBSCRIBE handling.
- Outbound registration to upstream registrars.
- Q.850 `Reason` header (RFC 3326) when `use_q850_reason=yes` in `[general]`: the
  `BYE`/`CANCEL` chan_sofia sends carries `Reason: Q.850;cause=N;text="..."` built
  from the channel hangup cause, and a received Q.850 `Reason` on an inbound
  `BYE`/`CANCEL` is mapped back to the AST hangup cause for CDR fidelity. Default
  off; shown in `sip show settings`. (Not added to INVITE-rejection responses — a
  sofia-sip limitation.)

### When an outbound call fails

A final error response to an outbound INVITE reaches the dialplan as it does with `chan_sip`:

- `486`, `600`, `603` and a `3xx` give `DIALSTATUS=BUSY`. A `300`, `301` or `302` whose `Contact` names a
  destination is first put on the channel as a call forward, so `Dial()` follows it (see "Call forwarding
  set on the phone").
- `400`, `410`, `480`, `482`, `500`, `502`, `503`, `504`, and a `401`/`407` that could not be
  answered, give `CONGESTION`.
- A `484` hangs up with cause 28 when `allowoverlap=yes`, else 1; a `487` is a normal clearing.
- Any other error gives `CHANUNAVAIL`.
- `${HANGUPCAUSE}` is the status mapped to its Q.850 cause (`486` → 17, `603` → 21, `503` → 34,
  `480` → 19, `404` → 1, `488` → 58). For `BUSY` and `CONGESTION` with `use_q850_reason=yes`, the
  cause of a received `Reason: Q.850` is kept instead.
- A call the SIP stack could not deliver (no answer, transport error, DNS failure) gives
  `CHANUNAVAIL` with cause 18, as `chan_sip` does when it cannot deliver the INVITE.
- A call forked to several registered devices reports the best final response of its branches:
  a `6xx` if there is one, else one of the lowest class (RFC 3261 §16.7).
- A forked call ends only once every branch has been sent and has failed. A binding that fails at
  once (a dead WebSocket flow, a DNS error) no longer ends the call before the account's other
  devices are even called.
- A `6xx` from one device (`603 Decline`, `600 Busy Everywhere`) ends the ringing on all of them
  (RFC 3261 §16.7 step 5). The other devices get a CANCEL carrying `Reason: SIP;cause=<6xx>;text=...`
  (RFC 3326), plus the Q.850 value with `use_q850_reason=yes`, and no further device is rung or
  woken by push. The caller gets the `6xx` once they have answered the CANCEL; a device that never
  does is given up by the SIP stack after 32 s (64×T1, RFC 3261 §9.1). A device that answers `200`
  before taking the CANCEL still gets the call. A `4xx`/`5xx` from one device does not stop the
  others.
- On a call already answered, a refused re-INVITE (hold, session refresh, identity update) keeps
  the call (RFC 3261 §14.1) unless the response ends the dialog (RFC 5057, e.g. `481`, `408`,
  `404`, `410`, `480`-`485`); then the call ends with the status's cause.
- One re-INVITE of ours at a time (1.9.22). What is asked while one is in flight waits and goes when
  the slot frees, in this order: a T.38 offer, a directmedia target, the hold direction last asked
  for, the latest connected-line identity, the session refresh — as `chan_sip` defers a re-INVITE
  (`SIP_NEEDREINVITE`). A `491` to any of them is offered again after the RFC 3261 §14.1 delay (at
  most 3 in a row). A refused session refresh gets one more attempt halfway to the moment the peer
  may end the session (expiry minus min(32 s, interval/3), RFC 4028 §10); with `UPDATE` refreshes a
  refused re-INVITE re-arms our refresh instead of stopping it. A resume the peer refuses is logged.
- A plain-SIP SDP answer has exactly the m= lines of the offer, in its order, the lines not taken at
  port 0 (RFC 3264 §6, §8.2); an offer with more than 16 lines is refused with `488`. Our later
  offers keep the session's lines in place and add new streams at the end (§8, §8.1); at the end of
  an image-only fax the audio comes back on the image line (§8.3.3). WebRTC answers keep their own
  mirror.
- A session the SIP stack ends by itself ends the channel too, with cause 18 (no user response):
  a `2xx` never ACKed (`BYE` "ACK Timeout" after 64×T1, RFC 3261 §13.3.1.4), a session the peer,
  as refresher, let expire (`BYE` "Session timeout", RFC 4028 §10), and an inbound INVITE whose
  reliable provisional was never PRACKed (the stack answers `504`).

Before, every failure was `CHANUNAVAIL` with no cause, so the dialplan could not tell a busy
destination from an unreachable one.

## Transport Support

Supported transports on the listener side:

```text
udp
tcp
tls
ws
wss
```

### Connection Keepalive

For connection-oriented transports (TCP, TLS, WS, WSS) the OS socket is kept alive with
`SO_KEEPALIVE` (about 30 seconds) by default — the same socket-level keepalive chan_sip
set per session — so a TCP/TLS phone behind NAT keeps a live socket out of the box.

For an application-level keepalive that *also* refreshes the NAT mapping, enable a periodic
CRLF on idle connections:

```ini
tcp_keepalive = 30   ; seconds between CRLF keepalives on an idle connection (0 = off)
tcp_pingpong  = 10   ; seconds to wait for a pong before closing a dead connection (0 = off)
```

`tcp_keepalive` sends a double-CRLF ping (RFC 5626 §3.5.1) on idle **TCP** connections; TLS
and WS rely on the `SO_KEEPALIVE` socket option above. `tcp_pingpong` adds dead-connection
detection and requires `tcp_keepalive` (it is ignored, with a warning, on its own). Both are
off by default; changing either takes effect on the next `sip reload`.

### Where transport is controlled

`chan_sofia` does **not** gate per-peer inbound transport. The per-peer
`transport=` directive is accepted at config-parse and realtime-load time
purely for `chan_sip` drop-in template compatibility — it is read but not
applied. Operators upgrading from `chan_sip` can leave existing
`transport=udp`, `transport=udp,tcp`, or empty `transport=` rows in place
without behavioural change and without log noise on cache rebuilds.

Two layers actually determine which transport a SIP message uses:

1. **Per-listener bindings** at `[general]` — `bindport`, `tcpbindaddr`,
   `tlsbindaddr`, `wsbindaddr`, `wssbindaddr` and their `*_enabled` flags.
   These define which sockets the server opens and accepts on. Configure
   only the listeners the deployment needs.
2. **Per-Contact at REGISTER-time** — the inbound `Contact:` URL scheme
   (`sip:` / `sips:` / `;transport=tls` parameter) carries the transport
   the registering UA wants you to use for outbound messages to it.
   `chan_sofia` stores the per-contact transport derived from the URL and
   uses it when routing back to that contact.

If a deployment wants transport-based security (e.g. "this peer must use
TLS"), the supported model is:

- Run a dedicated TLS-only listener on its own bindport.
- Put the peer's `host=<ip>` or `permit/deny` ACL on the IP address that
  reaches that listener.
- Optionally combine with `lockuseragent` + `lockuseragent_prefixes` to
  pin the device family.

This mirrors the FreeSWITCH model (profile-level listener + `cidr=` user
attribute + `tls-only` at profile level) and replaces the `chan_sip`
per-peer `transport=` allowlist, which ran after socket-accept + parse +
peer-lookup and provided no real attack-surface reduction.

Listener options include:

```ini
bindaddr=0.0.0.0
bindport=5060

tlsbindaddr=0.0.0.0
tlsbindport=5061
tlscertfile=/etc/gabpbx/keys

wsbindaddr=0.0.0.0
wsbindport=5066

wssbindaddr=0.0.0.0
wssbindport=7443
```

### Listening addresses, interfaces and IPv6 (1.9.25, Sofia-SIP 2.1.x)

What a listener listens on follows the network as it changes, with no restart:

| Setting | Listens on |
| --- | --- |
| `bindaddr=0.0.0.0` | every IPv4 address of the host, one socket per transport on the wildcard address |
| `bindaddr=::` (also `[::]`, `*`, empty) | every IPv4 and IPv6 address (as `chan_sip`'s `bindaddr=::`) |
| `bindaddr=192.0.2.1` / `bindaddr=2001:db8::1` | that address only, bound even before the host has it |
| `bindinterface=eth0,tun0` | only what arrives on those interfaces, matched by name each time |

- An interface created later, a second address on an interface, an address that changes, or several tunnels sharing
  a local address are served as soon as they are there.
- A response leaves from the address its request arrived on (RFC 3581 §4). A request to a registered device leaves
  from the address the device registered to, else from the one the routing table picks; its `Via` names it.
- `tlsbindaddr`, `wsbindaddr` and `wssbindaddr` take the same values for their own listener.
- `bindinterface` is for the UDP+TCP listener and the default of the others; `tlsbindinterface`, `wsbindinterface`
  and `wssbindinterface` set one listener apart, and `any` lifts the restriction. What the host sends to itself
  arrives on `lo`. A changed key needs a restart (`sip reload` refuses it); `sip show settings` shows
  "Bind Interface". With a Sofia-SIP older than 2.1.0 an ERROR says the listeners are not restricted.

**IPv6 with `bindaddr=::`:**
- Registration, qualify and calls work over IPv6 on the five transports; a peer with `host=2001:db8::5` is qualified,
  called and matched by that address.
- Media sockets take both families; each leg gets the SDP of its own family (`c=IN IP6 2001:db8::1`), and the PBX
  relays media between an IPv4 leg and an IPv6 leg.
- `externaddr`/`externip`/`externhost` are not applied to IPv6 peers; `media_address` is one address for every
  call, so leave it unset on a box that serves both families.
- **Access lists:** as in `chan_sip`, IPv6 rules apply only to IPv6 addresses and IPv4 rules only to IPv4 ones. An
  account with only IPv4 rules accepts any IPv6 source. Before enabling IPv6, add an IPv6 rule to each list that must
  stay closed, for example `deny=0.0.0.0/0.0.0.0`, `deny=::/0`, `permit=192.0.2.0/24`, `permit=2001:db8:5::/48`.
- The blacklist counts an IPv6 source under its own address.

```ini
[general]
bindaddr=::
bindport=5060
tlsbindaddr=::
tlsbindport=5061
;bindinterface=eth0,lo
```

### TCP And TLS Listener Configuration

`chan_sofia` uses Sofia-SIP transport binding directly:

- `bindaddr` and `bindport` build the primary `sip:` listener.
- Sofia-SIP opens SIP UDP and SIP TCP on that `sip:` listener.
- `tlsbindaddr` and `tlsbindport` build the separate `sips:` TLS listener.
- `tlscertfile` is the certificate **directory**, or the real cert+key **file**:
  when it names a file, `chan_sofia` derives the directory and soft-links the
  name Sofia-SIP expects (`agent.pem`) to that file (and `cafile.pem` to
  `tlscafile`), so an externally managed certificate can be used without
  renaming it. The WSS certificate is auto-linked from the TLS one (`wss.pem` to
  `agent.pem`). `ca-bundle.crt` is not created: without it WSS takes its chain
  from `wss.pem`, so the real certificate file must hold the full chain starting
  at the server certificate (the key may come first). A `ca-bundle.crt` that an
  earlier version linked to the chain-only CA file is removed at startup (WSS
  served its chain without the intermediate certificate). Links are created only
  when missing and never overwrite.
- `tlsenable` / `wsenable` / `wssenable` (default `yes`) explicitly enable or
  disable each listener even when its bind port is set.
- **Certificate immunity:** a TLS/WSS listener with no usable certificate is
  disabled with a logged error instead of failing the whole driver; UDP, TCP
  and WS keep serving and the module still loads.

Current `chan_sofia` configuration intentionally does not use the old
`chan_sip` keys `tcpenable` and `tcpbindaddr`. Do not rely on those keys for
`chan_sofia` unless the source parser is extended to read them.

Example with SIP TCP on port `60000` and SIP TLS on port `60001`:

```ini
[general]
bindaddr=0.0.0.0
bindport=60000

tlsbindaddr=0.0.0.0
tlsbindport=60001
tlscertfile=/etc/gabpbx/keys
```

Because the primary `sip:` listener opens both UDP and TCP, this example also
opens UDP on `60000`. If a deployment needs UDP and TCP on different ports,
that is a code feature request, not only a configuration change.

### TLS Hardening

The TLS listener accepts three optional hardening knobs. `tls_ciphers` and
`tls_verify_depth` are off by default, so leaving them unset keeps
Sofia-SIP's own default with no change in behaviour; `tls_min_version`
defaults to `1.2` (see below).

```ini
[general]
tls_min_version  = 1.2                       ; minimum TLS version: 1.0, 1.1, 1.2 or 1.3 (default 1.2)
tls_ciphers      = ECDHE+AESGCM:!aNULL:!MD5  ; OpenSSL cipher list
tls_verify_depth = 3                         ; maximum peer certificate chain depth
```

- `tls_min_version` sets the minimum accepted TLS version and enables that
  version **and every higher one**. It **defaults to `1.2`** (TLS 1.2 and TLS
  1.3 accepted, TLS 1.0 and TLS 1.1 refused) — an `openssl s_client -tls1_1`
  attempt is rejected with a protocol-version alert. Set `1.0` or `1.1` only
  to interoperate with legacy endpoints that cannot negotiate TLS 1.2.
  (Earlier builds defaulted to TLS 1.3 only, which rejected endpoints that
  cap at TLS 1.2.)
- `tls_ciphers` is passed verbatim to OpenSSL; the default is
  `!eNULL:!aNULL:!EXP:!LOW:!MD5:ALL:@STRENGTH`.
- `tls_verify_depth` bounds the certificate chain length (Sofia-SIP default is 2) and
  pairs with `tlsverify`.

Mutual TLS (mTLS) — verify the **client** certificate on the inbound listener:

```ini
[general]
tlsverify        = yes   ; verify the server cert on OUTBOUND TLS connections
tlsverifyclient  = yes   ; verify the client cert on the INBOUND TLS listener (mTLS)
```

- `tlsverify` (outbound) and `tlsverifyclient` (inbound) are combined into one
  verification policy: set both to require certificates in **both** directions.
- With `tlsverifyclient = yes`, a client that does not present a certificate trusted by
  the CA material in `tlscertfile` fails the TLS handshake before any SIP is processed.
- Per-subject pinning (an allowlist of accepted certificate subjects) is a planned
  follow-up.

These harden the **TLS listener only** — the WSS listener builds its own context (which
already disables SSLv2, SSLv3 and TLS 1.0) and ignores these keys. Changing any of
`tlsverify`, `tlsverifyclient`, `tls_min_version`, `tls_ciphers` or `tls_verify_depth` requires
`systemctl restart gabpbx`; a `sip reload` refuses the change with a
"listener config changed" message because the TLS context is built when the listener is
created.

Peers can then select the desired signaling transport:

```ini
[phone-tcp]
type=peer
host=dynamic
transport=tcp

[phone-tls]
type=peer
host=dynamic
transport=tls
```

TLS expects:

```text
agent.pem
cafile.pem
```

For a test system, create a self-signed certificate like this:

```sh
install -d -m 750 /etc/gabpbx/keys
openssl req -x509 -newkey rsa:2048 -sha256 -days 3650 -nodes \
  -subj "/CN=pbx.example.net" \
  -addext "subjectAltName=DNS:pbx.example.net,IP:203.0.113.10" \
  -keyout /etc/gabpbx/keys/agent.key \
  -out /etc/gabpbx/keys/agent.crt
cat /etc/gabpbx/keys/agent.crt /etc/gabpbx/keys/agent.key > /etc/gabpbx/keys/agent.pem
cp /etc/gabpbx/keys/agent.crt /etc/gabpbx/keys/cafile.pem
chmod 600 /etc/gabpbx/keys/agent.key
chmod 640 /etc/gabpbx/keys/agent.pem /etc/gabpbx/keys/cafile.pem /etc/gabpbx/keys/agent.crt
```

For production, replace the self-signed certificate with a certificate signed
by a trusted CA and keep the private key readable only by the GABPBX runtime
user.

After changing listener ports, restart GABPBX. A Sofia listener port change is
not a safe reload-only operation.

Verify runtime settings:

```text
*CLI> sip show settings
```

Expected fields for the example above:

```text
Bind Address:           0.0.0.0
Bind Port:              60000
TLS Bind Port:          60001
```

Verify operating-system sockets:

```sh
ss -lntup | grep -E ':(60000|60001)'
```

Verify the TLS handshake:

```sh
openssl s_client -connect 127.0.0.1:60001 -servername pbx.example.net -brief </dev/null
```

WSS support reuses TLS material and includes helper behavior for expected WSS
certificate file layout.

Important WebSocket note:

WebRTC media (DTLS-SRTP, ICE-lite, rtcp-mux and BUNDLE) is implemented as of
1.1.2: a browser registers over WSS and holds two-way audio and two-way video
(VP8/H.264). See [[WebRTC]].

For browser-facing deployments, put `chan_sofia` behind a reverse proxy that
enforces:

- TLS policy
- Origin allowlist
- WebSocket subprotocol policy
- Public HTTPS/WSS entrypoint

### NAT external address (`externip` / `media_address`)

For a PBX behind NAT, `externaddr` (a static public IP) or `externhost` (a DDNS name,
re-resolved periodically) is advertised in SDP/Contact for peers outside the
`localnet` ranges. `externip` is accepted as a `chan_sip`-compatible alias of
`externaddr`:

```ini
[general]
externip   = 203.0.113.1        ; chan_sip name; same as externaddr
localnet   = 192.168.0.0/24
```

`media_address` advertises a **different** address in the SDP `c=`/`o=` lines (audio,
video and T.38) than the one used for signalling — for multi-homed hosts where media
must leave a different interface:

```ini
[general]
media_address = 198.51.100.20
```

It is **advertise-only**: the RTP sockets still bind `bindaddr`; only the address
offered to the far end changes. `media_address` wins over `externaddr`/`externip` (a
deliberate operator override) while direct-media redirection still takes precedence.
The value is validated as an IP (a port is stripped; IPv6 is emitted unbracketed in
SDP); an invalid value is ignored with a warning.

### Our address toward a peer (`host=<name>`)

The address offered in the SDP `o=`/`c=` and in the `Contact` of an outbound INVITE is the local
address the kernel routes toward the peer; `externaddr` and `media_address` then apply as above.
For a peer whose `host=` is a DNS name, the peer address is the one the name resolved to when the
peer was loaded (refreshed by dnsmgr when it is enabled): the first A/AAAA record, which is where
the INVITE goes, because its Request-URI carries the port (RFC 3263 §4.2) — as in `chan_sip`. A
name that did not resolve at load is looked up again when the call is placed (`chan_sip` refuses
that call). An unregistered `host=dynamic` peer with `defaultip=` uses that address — also once its
registrations, kept by `ignoreregexpire`, have all expired and the expiry sweep has unregistered
it; one without `defaultip=` and without push wake-up is refused before any signalling with cause 20
(`UNREGISTERED`), as in `chan_sip`. When no address is known at all (a name that still does not
resolve), no route is asked for: the call takes `bindaddr` (or `externaddr`, when configured)
directly, without the `acl.c: Cannot connect` warning it used to log on every such call.

Before, a name was not resolved for this: with `bindaddr=0.0.0.0` the INVITE offered
`c=IN IP4 0.0.0.0` and a `Contact` at `0.0.0.0`, which providers answer with `488 Not Acceptable
Here` (RFC 3264 §8.4: `c=0.0.0.0` means no media is to be sent).

## Registration

`chan_sofia` supports dynamic peer registration with multi-contact storage.

A reload that turns a registered peer from `host=dynamic` into a static host drops its
registrations, as `sip unregister` does (AMI `PeerStatus` `Unregistered`, `Cause: Reload`), so
calls go to the configured host; a reload the other way forgets the old host address.

Core options:

```ini
host=dynamic
max_contacts=6
minexpiry=60
maxexpiry=3600
defaultexpiry=120
```

Behavior:

- Only a `host=dynamic` peer registers, as in `chan_sip`. A peer with a fixed `host=` takes its
  address from it, so its REGISTER is refused after the ACL check and before authentication, with
  `Peer '<name>' is trying to register, but not configured as host=dynamic` in the log: it gets the
  answers of a wrong password, as any request that cannot authenticate. Unlike `chan_sip`, this
  refusal never counts toward the blacklist, so an address shared with a trunk or other devices is
  not banned (after enough credentialed tries a static account can therefore be told apart).
- `REGISTER` can create or update peer contact entries.
- Multiple contacts can be stored for the same peer.
- `max_contacts` limits how many active contacts a peer may use (range
  `1..6`). Matching `chan_sip` behaviour, when the cap is reached and a new
  Contact URI arrives, the contact with the earliest expiry (LRU by
  `expires`) is evicted and the new one is linked. The phone keeps a valid
  registration; the stale row is dropped. This is the chan_sip parity path;
  older builds returned 403 on the rejected REGISTER which broke phones that
  rotate source ports between REGISTERs.
- The per-eviction trace `Sofia: peer '<name>' at max_contacts=N — evicting
  oldest contact <uri>` is gated behind `sip set debug`; production runs
  silent. Turn it on with `sip set debug on` (global) or `sip set debug peer
  <name>` (scoped to a single peer) when investigating REGISTER churn.
- The per-REGISTER summary "`Registered SIP …` / `Unregistered SIP …` /
  `contact moved …`" lines are gated by `VERBOSITY_ATLEAST(6)`; default
  verbose levels stay quiet. Bump the level with `core set verbose 6` to
  surface them. AMI `PeerStatus` events fire on a separate path and remain
  available regardless of these display gates.
- A REGISTER from the same Contact URI as an existing entry refreshes the
  `expires` value in place (no eviction needed).
- Requested expiry below `minexpiry` can be rejected with `423 Interval Too
  Brief`.
- Requested expiry above `maxexpiry` can be capped.
- Expiry `0` unregisters.
- Registration state can be saved through realtime.

### Per-Contact registration (RFC 3261 §10.3)

Each `Contact` in a REGISTER is an independent binding, so a peer that
registers several devices under one account is handled per the RFC 3261 §10.3
registrar rules:

- Each Contact binds, refreshes and de-registers on its own. A REGISTER that
  carries one Contact does not disturb the peer's other bindings.
- Each binding honours **its own** `;expires` Contact parameter (falling back
  to the request `Expires` header, then `defaultexpiry`), clamped to
  `minexpiry`/`maxexpiry`.
- `expires=0` on a single Contact removes **only that binding**; the peer's
  other contacts stay registered. A `Contact: *` with `Expires: 0` clears
  them all.
- The `200 OK` echoes back each surviving binding with its own remaining
  expiry, and with the URI parameters its Contact carried.
- A binding keeps the URI parameters of its Contact (`rinstance`, `line`,
  RFC 8599 `pn-*`, ...). A call to `SIP/<peer>` is a request to the registered
  Contact, so its Request-URI and its `To` carry them (RFC 3261 section 16.6),
  as in `chan_sip`. `transport` is the exception: it is taken from the transport
  the device really uses. `maddr` is also left out, because it would route the
  request away from the binding. A call to `SIP/<exten>@<peer>` names another
  user and carries none, as in `chan_sip`. A 3CX trunk answered `403` with
  "Caller is not identified" until the INVITE carried both its registered
  `rinstance` and our port in the `From` (see *Identity Headers*), as `chan_sip`
  sends them.
- The peer's own address (the one `qualify` probes, the NAT next hop and the
  realtime row) follows a binding that stays when a device leaves — its
  `expires=0`, its expiry or its closed TCP/WebSocket flow — preferring a binding
  that has not expired; the new address is qualified at once.

`sip show peer <name> detail` reflects the per-binding state — `AVAILABLE`
for a live binding, `EXPIRED` for one past its expiry, and `IN-CALL` while a
binding carries an active call.

**All-expired no-route guard.** A call placed to a peer whose bindings have
**all** expired returns `CHANUNAVAIL` instead of being routed to a stale
binding, so a call is never forked into a contact that is known to be gone.

### Outbound registration (`register =>`)

`chan_sofia` registers to an upstream registrar from a `register =>` line in `[general]`, with
the `chan_sip` syntax:

```ini
register => [peer?][transport://]user[@domain][:secret[:authuser]]@host[:port][/extension][~expiry]

register => myuser:mypassword@sip.provider.example
register => tcp://myuser:mypassword@sip.provider.example/1000~600
; SIP domain different from the proxy of the line:
register => 0033123456789@sip-domain.example:mypassword@line1.proxy.example
```

- `user` names the line; it shows up as a peer of that name (`sip show peer <user> detail`).
- `@domain` is the registration domain when it is not the host the REGISTER is sent to: To and
  From are `sip:user@domain`, the Request-URI `sip:domain` (`sip:domain:port` with a domain port,
  written `user@domain:port:secret:authuser@host`), and the packet goes to `host:port`. With an
  `outboundproxy`, the REGISTER follows its Route as every other request does.
- `authuser` is the digest username when it is not `user`; `transport` is `udp` (default), `tcp`
  or `tls` (default port 5061); `/extension` is the user part of the Contact, the one the provider
  calls back (same as `callbackextension`; `s` without it, as in `chan_sip`); `~expiry` is the
  `Expires` asked for. Incoming calls on the trunk arrive on that Contact user (see *The extension
  of an incoming call* below).
- `peer?` is accepted for `chan_sip` compatibility and ignored: the line is its own peer.
- The secret must not contain `:`; put it in double quotes when it contains `@`, `/` or `?`.

Every REGISTER carries `Expires`: the line's `~expiry`, else `[general] defaultexpiry`. The
Request-URI never carries the user (RFC 3261 §10.2). A `423 Interval Too Brief` is answered with
the registrar's `Min-Expires`.

A `401`/`407` challenge is answered with the line's credentials, at most three times per attempt;
credentials the registrar has already refused are not sent again. A failed attempt (timeout,
`5xx`, refused credentials) is retried every `registertimeout` seconds, up to `registerattempts`
REGISTERs (`0` = forever; a successful registration resets the count). `403 Forbidden` and
`404 Not Found` give the registration up until the next reload, as in `chan_sip`.

```ini
registertimeout=20
registerattempts=0
```

`registertimeout` is the application-level retry interval for outbound registration. It is not
the same as a SIP transaction timeout.

`sip reload` follows the file: a line it adds or changes is registered within `registertimeout`
seconds (the old binding is de-registered first), a line that is not registered is tried again,
and a registered, unchanged line is left alone.

`sip show registry` lists the lines: `Host` is where the REGISTER is sent, `Username` is
`user[@domain[:port]]`. The AMI action `SIPshowregistry` returns the same, with `Domain` and
`DomainPort` as in `chan_sip`.

### Connection-oriented binding flow-close (RFC 5626)

For a connection-oriented binding — `WSS`, `WS`, `TLS` or `TCP` — `chan_sofia`
removes the binding promptly when its underlying connection closes, instead of
letting it linger until the SIP registration `expires`. The registrar watches the
transport connection and, when it is torn down, drops the contact reached over that
connection and corrects the routing state immediately. This is the RFC 5626 "flow"
model: a binding is tied to the flow that created it, so a closed flow is a dead
binding.

This matters most for WebSocket browser clients, which reconnect often — a page
refresh tears down the old WSS connection and opens a new one. Without flow-close the
old Contact would sit stale, and reachable in routing, until its registration expiry,
so a call could be routed into a dead socket. With flow-close the stale binding is
gone the moment the socket closes and only the live connection's Contact remains.

```ini
[general]
flowclose_emit_unregister = no    ; default: silent flow-close
```

`flowclose_emit_unregister` (per-peer, or in `[general]`; default `no`) controls only
the **external side-effects** of a flow-close — the AMI `PeerStatus` event, the
BLF / hint device-state update, and `regexten` cleanup:

- **`no` (default)** — the binding is removed and routing state is corrected
  silently. A browser refresh therefore does not flap the BLF lamp or emit an
  unregister event for what is really a momentary reconnect.
- **`yes`** — each flow-close additionally fires the full unregister side-effects
  (an explicit `PeerStatus` / device-state update each time a flow closes), for
  deployments that want an event per connection drop.

The binding is **always** removed and the routing state is **always** corrected
regardless of the option; `flowclose_emit_unregister` changes only whether the
external unregister notifications fire.

### Registration Outcome Logging

Every REGISTER attempt is logged at `NOTICE` with the account, the source IP and
the `User-Agent`, so the registering handset can be identified from the log alone:

```text
Sofia REGISTER OK: user='1001' ip=203.0.113.7:5060 useragent='Example SIP Phone 2.1'
Sofia REGISTER REJECT (unknown peer): user='9999' ip=203.0.113.7:41020 useragent='probe-tool/1.0'
```

- **Failures always log** — `REJECT` with the reason: `unknown peer`, `ACL`,
  `auth`, `interval too brief`, `user-agent lock`, or `max contacts`.
- **Successes log once per account, then only when something changes** — the
  `NOTICE` is emitted on the first REGISTER an account completes, and afterwards
  only when the source **IP address** or the `User-Agent` differs from the one
  last reported. The source **port is deliberately ignored**: a handset behind
  NAT picks a new one on every refresh, and a browser client whose WebSocket
  flow closes comes straight back with a new `Contact`, so both really do add,
  move and remove bindings on every REGISTER — gating on "did a binding change?"
  alone let them repeat an identical line every minute, all day.
- **Everything else goes to `debug`, with the same text** — routine refreshes at
  `core set debug 2`, and the `flow closed` line at `core set debug 1` — so the
  full stream is one command away when you are chasing a registration problem.
- **Failures are never de-duplicated**: every `REJECT` is a `NOTICE`.
- The line is `NOTICE` (not a `sip set debug` or verbose trace), so it appears at
  default log levels, and is independent of the AMI `PeerStatus` event — the AMI
  events and the device-state updates still fire on **every** transition, so a
  monitoring consumer sees exactly what it saw before.

### Monitoring Outbound Registrations

`sip show registry` lists every outbound registration the PBX maintains (one per
`register =>` line) and its live state:

```text
Host                          Username          Refresh   State
sip.provider.com:5060         myuser            3590      Registered
192.0.2.47:60000              test              0         Unregistered (3 attempts)
```

- **Refresh** — seconds until the next refresh (`0` when not registered).
- **State** — `Registered` or `Unregistered`; the `(N attempts)` hint appears when an
  upstream keeps rejecting the digest, which usually means the trunk `secret` is wrong.

The same data is available to automation through the AMI `SofiaShowRegistry` action.

### Forcing a Re-registration

`sip unregister <peer>` force-expires a dynamic peer's inbound registration, so the
phone has to register again:

```text
*CLI> sip unregister 1001
Unregistered peer '1001'
```

It clears the peer's contact bindings, marks it unregistered and emits the
`PeerStatus: Unregistered` AMI event and the device-state change (so any BLF lamp
watching the peer updates immediately) — without sending anything to the phone. It
operates on in-RAM peers only; a realtime peer's database binding is left untouched
(the peer simply re-registers, or prune it from realtime separately). Peer-name
tab-completion is supported.

### Instance advertisement on outbound REGISTER (`gruu`)

When this server registers to an upstream registrar **as a client** (a
`register =>` trunk: `host` set, `secret` set, not `host=dynamic`), `gruu=yes`
adds a stable `+sip.instance` parameter to the outbound REGISTER Contact
(RFC 5626 §4.1):

```ini
[mytrunk]
type=peer
host=registrar.example.com
defaultuser=...
secret=...
gruu=yes
```

The REGISTER Contact then carries a stable instance URN:

```text
Contact: <sip:*@198.51.100.10:60000>;+sip.instance="<urn:uuid:eef0159c-cd0e-...>"
```

The URN is derived from this server's Entity ID and the peer name, so it is
unique per peer and stable across restarts. A GRUU-capable registrar or a
federation layer can then uniquely identify this UA instance — which matters
because chan_sofia registers Contacts under a wildcard user, so the instance is
the only stable discriminator.

The REGISTER also advertises `Supported: gruu` (RFC 5627 §4.1) — merged with the
stack's default `timer, 100rel` — which alerts the registrar to mint a GRUU. When
a GRUU-capable registrar returns a `pub-gruu` (and a rotating `temp-gruu`) for our
instance in the REGISTER `200 OK` Contact (RFC 5627 §5.2), chan_sofia learns and
stores them; `sip show peer` shows them:

```text
GRUU      : advertised (+sip.instance)
Pub-GRUU  : sip:alice@example.com;gr=urn:uuid:eef0159c-cd0e-...
Temp-GRUU : sip:tgruu.7hs==jd7vn...@example.com;gr
```

The learned GRUUs are kept as opaque URIs and cleared when the registration goes
inactive (unregister/expiry/failure). It does not enable reg-id or the RFC 5626
outbound flow and sends no validation/keepalive `OPTIONS`.

With `use_gruu_contact=yes` (the default when `gruu=yes`), chan_sofia then **uses
the learned `pub-gruu` as the Contact** of outbound calls and re-INVITEs placed
through the peer (RFC 5627 §4.4) — so the far end routes in-dialog and
target-refresh requests back to this exact instance via the registrar — and calls
on the peer also advertise `Supported: gruu` in their requests and responses. Set
`use_gruu_contact=no` to keep advertising/learning the GRUU but fall back to the
normal `sip:user@our-ip` Contact (an interop kill-switch). Default off; opt-in per
peer.

### Service-Route on outbound REGISTER (`service_route`)

When this server registers to an upstream registrar (a `register =>` trunk) that
returns a **`Service-Route`** header in the REGISTER `200 OK` (RFC 3608),
`service_route=yes` ingests that route set and pre-loads it as a `Route` on
outbound `INVITE`s through the peer, so calls traverse the registrar's service
proxy chain (Kamailio-as-proxy / IMS-style deployments):

```ini
[mytrunk]
type=peer
host=registrar.example.com
secret=...
service_route=yes
```

The learned route is shown in `sip show peer` and is updated from the latest
`200`, cleared when the registrar stops returning it or on de-registration. It is
applied **after** any `outboundproxy` route (RFC 3608 §6.1 ordering), only while
the trunk is registered. Scope: outbound `INVITE`s only — the registrar's domain;
`PUBLISH`/`SUBSCRIBE` (which may target a different domain) are a documented
follow-on. Default off; opt-in per peer (applying a Service-Route diverts outbound
routing, so enable it only when your upstream uses it).

### Path on inbound REGISTER (`path`)

When a dynamic peer registers **through** an edge proxy / SBC that inserts a
**`Path`** header (RFC 3327), `path=yes` makes this server (as the registrar)
accept and store that Path with the contact and pre-load it as a `Route` on the
requests it sends back **to** that device — so they traverse the edge proxy to the
NATed device:

```ini
[myphone]
type=friend
host=dynamic
secret=...
path=yes
```

The stored Path is shown per-contact in `sip show peer`, echoed in the REGISTER
`200 OK`, and used as a `Route` on outbound `INVITE`s to the device (including each
contact of a multi-contact peer). If a `Path` is present but the device did **not**
advertise `Supported: path`, the REGISTER is rejected `420 Bad Extension` with
`Unsupported: path` (RFC 3327 §5.3). Default off — accepting a Path is a trust
decision (RFC 3327 §7). v1 applies the Path to `INVITE`s; `NOTIFY`/`OPTIONS`/
`MESSAGE` are a documented follow-on.


### Reliable provisional responses / PRACK (`rel100`, RFC 3262)

Basic 100rel/PRACK already works out of the box: chan_sofia advertises
`Supported: 100rel`, PRACKs a reliable provisional a far end sends on an outbound
call, and its `183 Session Progress` early-media response is sent **reliably**
whenever the caller advertises `Supported: 100rel`.

`rel100=yes` (per-peer, default off) extends that to the **other** provisionals:
`180 Ringing` (and any non-183 1xx) is then sent reliably too — with
`Require: 100rel` + `RSeq`, awaiting the caller's `PRACK` — for gateways/carriers
that want reliable ringing.

```ini
[mygateway]
type=peer
host=gw.example.com
rel100=yes
```

Default off because a few UACs advertise `Supported: 100rel` but mishandle a
reliable `180`; the resulting PRACK timeout would fail the INVITE. Shown in
`sip show peer`.


### SIP Outbound on register=> trunks (`sip_outbound`, RFC 5626)

When a peer registers **outbound** to an upstream registrar (a non-dynamic `host`
plus a `secret`), `sip_outbound=yes` makes the REGISTER advertise
`Supported: outbound, path` and carry a stable `+sip.instance` (a UUID URN derived
from the server EID and peer name, persistent across restarts) plus `reg-id=1` on
the Contact — so a SIP-Outbound-capable registrar/edge proxy maintains the
client-initiated flow and routes inbound calls back over it (RFC 5626 §4.2.1):

```ini
[mytrunk]
type=peer
host=sip.example.com
defaultuser=...
secret=...
sip_outbound=yes
tcp_keepalive=30   ; if the trunk is TCP/TLS
```

This uses manual signalling, not the sofia-sip outbound engine (no STUN/OPTIONS
probing). The keep-alive that holds the flow open is the connection-oriented CRLF
ping — set `tcp_keepalive` (and `tcp_pingpong`) for TCP/TLS trunks; a warning is
logged if the registrar confirms outbound (`Require: outbound` in the 200) but no
keep-alive is configured or it is slower than the registrar's `Flow-Timer`. The
runtime state (confirmed + Flow-Timer) is shown in `sip show peer`. Shares the
`+sip.instance` with `gruu=yes`; default off (opt-in). UDP STUN keep-alive and
multi-flow registration are a documented follow-on.

## Realtime

The primary realtime family is:

```text
sippeers
```

Example `extconfig.conf` style:

```ini
sippeers => pgsql,general,sippeers
```

Registration state can optionally be separated:

```ini
sipregs => pgsql,general,sipregs
```

When `sipregs` is configured separately, peer configuration remains in
`sippeers` and registration state can be written to `sipregs`.

Read:

```text
doc/realtime_sippeers.txt
doc/realtime_sipregs.txt
```

Runtime cache management:

```text
*CLI> sip prune realtime peer <name>
*CLI> sip prune realtime peer all
*CLI> sip prune realtime peer like <pattern>
*CLI> sip prune realtime all
```

Use this when a realtime peer is edited in SQL and the in-memory cached copy
must be dropped without restarting GABPBX.

### When the realtime database cannot be read

Since 1.9.22 the realtime engines (`res_config_pgsql`, `res_config_sqlite3`) tell the core when a lookup
could not run — the connection is down, or the server refused the query for its own reasons (PostgreSQL
SQLSTATE classes 08, 25, 40, 53, 55P03, 57, 58, XX; for SQLite anything but an error of the query itself).
A name with no row is still "no such account". With a lookup that failed, `chan_sofia` answers
`503 Service Unavailable` with `Retry-After` to REGISTER, INVITE, MESSAGE and SUBSCRIBE (presence, MWI)
instead of the answers an unknown name gets (`401`, then `403` to the credentialed retry and a blacklist
count): no digest check runs, nothing is blacklisted, the guest path is never taken, and the UA waits and
tries again (RFC 3261 §21.5.4; RFC 5626 §4.2.1).

```ini
[general]
realtime_retry_after = 20   ; each 503 carries a Retry-After between N/2 and N seconds; 0 sends none
```

After a failure, the lookups of peers not in memory skip the backend for 2 s (or as long as the failed
lookup took, up to 60 s). Accounts already in memory keep their normal answers. The realtime by-address
lookup stops at the first step the backend could not answer (a weaker step must not stand in for it). An
INVITE whose From account could not be read and that is matched only by its source address to a peer
that is neither a trunk (`insecure=port`) nor the exact address and port gets the `503` unless
the credentials are that peer's: another account behind the same address must not be checked against it.

## Authentication

Digest authentication supports:

```text
MD5
SHA-256
```

Implemented behavior:

- `qop=auth`
- RFC 2069 fallback when the client omits `qop`
- nonce TTL
- stale nonce challenge
- a nonce is good once: with `qop` its count must grow, without `qop` the next request that brings it gets `401`
  with `stale=true` (RFC 7616 section 5.5). A REGISTER may repeat one only as the same REGISTER (same source,
  Call-ID, Contact, Expires and headers) and while it only refreshes a registration that is there
- the nonce is bound to the address it was given to
- the nonce is bound to the realm and the method, never to the account name, so a replayed nonce
  gets the same answer for an existing and a non-existent account
- configurable algorithm offer (`auth_algorithms`, see below)
- anti-downgrade verification (only an offered algorithm is accepted)
- the digest `uri=` must name the same scheme, user, host and port as the Request-URI, or the request
  gets `400`. For a `REGISTER`, a port on one side only is accepted: its Request-URI names only the
  registrar's domain (RFC 3261 section 10.2), and in SIP the two need not be equivalent (section
  22.4, item 6). Some PBXs that register to a non-default port answer a challenge with
  `REGISTER sip:pbx.example.com` and `uri="sip:pbx.example.com:5080"`. Two different ports still get `400`
- one answer for every request that cannot authenticate, whatever the name: a name that is not an
  account, an address the account's `deny`/`permit` refuses, a `REGISTER` for a non-dynamic account
  and a wrong password all get `401` with a challenge when they carry no credentials (RFC 3261
  section 22.2) and `403` when the credentials are not accepted (section 22.1), with the same work
  and the same blacklist counting, for `REGISTER`, `INVITE`, `MESSAGE` and `SUBSCRIBE`;
  `allowsubscribe=no` and the `path=yes` `420` come after the digest. `alwaysauthreject` always
  takes its default (`yes`); `no` is logged and ignored
- AMI `AuthFailure` event for the `401` of the User-Agent allowlist (`lockuseragent`)

Relevant options:

```ini
realm=gabpbx
auth_algorithms=md5
alwaysauthreject=yes      ; always on: "no" is ignored
nonce_ttl_seconds=3600
force_invite_auth=no
```

Security defaults should favor not revealing whether an account exists.

### Who enters without a password

There is nothing to configure. A request enters without a digest only from a **valid address** of its account (the
real source of the packet, never what the request says):

- its static host and port (`host=<address>`; `port=`, 5060 when not set). For a host given by name, the address it
  resolves to and, for a call that names the account, any other address the name has;
- a registration of a `host=dynamic` account that has not lapsed: the address and the port its REGISTER came from.
  Every registered device counts;
- any port of that address only with `insecure=port`; and, for a static account set to `transport=tcp`, `tls`,
  `ws` or `wss`, a request that arrives over a connection;
- or such an address of another account with the same, non-empty `accountcode`, whatever the host of the account
  named: a PBX at a static address may present the calls of its extensions (accounts of its `accountcode` whose host
  is where calls to them are sent) under their own names;
- after a restart, the registration stored for the account before it, until the device registers again.

`defaultip` is never an address of the account. From a valid address no digest is asked, whether the account has a
`secret` or not. Otherwise:

| The request comes from | What happens |
|---|---|
| exactly the address of another account (a trunk, another PBX) | the call is that account's |
| any other address, and the account is `host=dynamic` with a `secret` | it answers its digest and enters |
| any other address, and the account is `host=dynamic` with no `secret` | the answers of a name that is not an account (`401`, `403`) |
| any other address, and the account has a static host (`host=<address>` or `host=<name>`) | the answers of a name that is not an account (`401`, `403`), even with the right `secret` |

The `secret` of an account with a static host is never used for a request that reaches the PBX: such an account
enters only from its host or a valid address of an account of its `accountcode`, and that address stands for it. Its `secret` is still used to answer the `401`/`407` of that
host when the PBX calls it.

A call whose `From` names no `type=friend`/`user` account (a caller ID, or a `type=peer` account) is taken by its
address: the account `From` names when it is at that address; else the account that has exactly that address; else
the account that takes every port of it (`insecure=port`), unless the request claims to be an account that is at
that address too; else the `host=dynamic` account named in the credentials or in `From`, with its digest; else an
unknown caller.
No account is taken for another one behind the same address.

`insecure=invite` is read and decides nothing. `force_invite_auth=yes` asks every `host=dynamic` account that has a
`secret` for its digest on every INVITE, also from its own address: an address can be forged over UDP by whoever
knows it (RFC 7616 section 3.3). `SUBSCRIBE` and `MESSAGE`: a `host=dynamic` account with a `secret` answers its
digest; any other account is taken only from a valid address.

A `host=dynamic` account registers only with its `secret` (or `md5secret`). With neither, its REGISTER always gets
the answers of a name that is not an account and counts for the blacklist, and the account has no address at all.

The account a request names is looked up with its URI user part `%`-decoded, as `chan_sip` does with
`pedantic=yes` (RFC 3261 §19.1.4, §10.3 step 5): `sip:a%C3%B1o200@…` is the account `año200`.

A request that is refused, or given to the account whose address it is, writes a NOTICE
(`source check: INVITE as '<account>' from <address>, <other account|foreign|unknown> address: ...`) and the
`SourceCheck` manager event.

### Outbound Authentication (Trunks)

chan_sofia authenticates *its own* outbound requests to an upstream that challenges
them — both the periodic REGISTER from a `register =>` line and every outbound INVITE
placed through a peer trunk. When the provider answers `401 Unauthorized` or `407
Proxy Authentication Required`, the driver computes the digest from the trunk peer's
credentials and resends the request with an `Authorization` / `Proxy-Authorization`
header, and the call or registration proceeds. A single response that carries both a
`WWW-Authenticate` (registrar/endpoint) and a `Proxy-Authenticate` (proxy) challenge
is answered in one step.

The credentials are the trunk peer's `defaultuser`/`username` and `secret` (for a
`register =>` directive, the `user:password` it carries). Use a **plaintext**
`secret=`: a pre-hashed `md5secret=` cannot authenticate outbound because the
cleartext password is required to compute the response — `md5secret` stays available
for inbound authentication. Outbound attempts are bounded per request, so a wrong
credential can never drive an endless challenge loop.

### Digest Algorithm Offer (`auth_algorithms`)

`chan_sofia` builds the `WWW-Authenticate` challenge itself, so the algorithm(s)
it advertises are operator-selectable in `[general]`. This is a **global** switch:
the same offer is made to every peer — there is no per-peer override.

| `auth_algorithms` | Challenge advertises                         |
| :---------------- | :------------------------------------------- |
| `both`            | `MD5` and `SHA-256` (MD5 listed first)       |
| `md5`             | `MD5` only                                   |
| `sha256`          | `SHA-256` only (RFC 7616; refuses MD5)       |

Verification is **anti-downgrade**: the server accepts only an algorithm it
actually offered. A client that answers with an un-advertised algorithm — or that
omits `algorithm=` (which implies MD5) when MD5 was not offered — is rejected with
`400 Bad Request`. A `sha256`-only deployment therefore cannot be coerced back to
MD5.

The built-in default is `md5` (also without the line, or with an invalid value), and
the shipped `sofia.conf` sets it too: `chan_sip` only ever challenges with MD5, and many
handsets support nothing else. Set `both` or `sha256` to opt into SHA-256. With `both`, a
peer whose credential is an `md5secret` answers a SHA-256 digest differently from every
other name (it is re-challenged with MD5 only), which tells a scanner which names are
such accounts; with `md5` a SHA-256 answer is refused alike (`400`) for every name.

> A peer configured with `md5secret` (a pre-hashed MD5 credential) and no plaintext
> `secret` can only authenticate with MD5; keep `auth_algorithms` at `md5` or `both`
> for such peers.

### Lock User-Agent (Per-Peer Hardening)

`chan_sofia` carries `chan_sip`'s `lockuseragent` flag: when it is on, only the
User-Agents the operator has declared may register the peer.

The allowlist is the peer's own `useragent` value (realtime column `useragent`;
`lockuseragent_prefixes` is a `sofia.conf`-only alias for the same field), a
comma-separated list of **prefixes**. There is no capture-on-first-REGISTER
anchor: the driver never invents an allowlist.

| `lockuseragent` | `lockuseragent_prefixes` | Behaviour                                                                                                                                                          |
| :-------------- | :----------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `no` (default)  | any value                | No gate. Default.                                                                                                                                                  |
| `yes`           | empty                    | **No restriction** (`chan_sip` parity: `register_verify()` in `channels/chan_sip.c` short-circuits on an empty peer `useragent`). Turning the flag on alone changes nothing.                  |
| `yes`           | non-empty                | Prefix-list mode. A REGISTER passes when its `User-Agent:` header starts (case-insensitive) with ANY listed prefix; no match is rejected.                           |

Configuration:

```ini
[peer-with-two-devices]
type=peer
host=dynamic
secret=...
lockuseragent=yes
useragent=Acme SIP-T,Acme GRP,SomeSoftphone/
```

Properties:

- Comma-separated, case-insensitive prefix match.
- The list is the storage; tokenisation/trim/match happens at REGISTER-time, so
  edits via `module reload chan_sofia.so` (config-file) or realtime UPDATE +
  `sip prune realtime peer <name>` take effect on the very next REGISTER with
  no restart.
- On rejection the existing silent 401 challenge fires (the attacker cannot
  distinguish UA-mismatch from bad-secret), accompanied by an AMI
  `LockUserAgentReject` event with `MatchPolicy: prefix-list` and the
  configured `Prefixes:` payload (strict-anchor mode emits `MatchPolicy:
  strict-anchor` and an empty `Prefixes:` field).
- Setting `lockuseragent=no` disables the gate regardless of the prefix list;
  the master switch remains the same.

Use cases:

- One subscriber with two devices on the same SIP credentials (desk phone +
  softphone) — list both UA prefixes.
- Vendor-family lockdowns (any Yealink T-series, any Grandstream GRP-series).
- Stricter than IP allowlists when SIP credentials are exposed but the UA
  string of the legitimate device is known and not trivially spoofable in the
  field.

Display surface:

- `sip show peer <name>` shows `Lock user-agent`, `Locked UA` (strict mode
  only, once captured), and `UA prefixes` (prefix mode only, when set).
- AMI `SIPshowpeer` emits `Lockuseragent`, `LockedUserAgent`, and
  `LockUserAgentPrefixes` fields.

## Blacklist

`chan_sofia` includes a local SIP blacklist for repeated bad registration or
authentication behavior.

Current behavior:

- Default table size: 1024 entries (`sofia_blacklist_max`).
- Default lock threshold: 5 failures.
- Counted failures: failed authentication or registration, and a guest INVITE (no peer matched) to
  an extension that does not exist in the default context, which is how a scanner probes
  extensions. A call from a matched peer (it passed its ACL and comes from a valid address of its
  account, or answered its digest) is never counted for a missing extension: the trunk gets its
  `404` without banning its own address.
- Data structure: `ao2_container`.
- A locked IP's new requests are dropped before authentication, routing and the dialplan, but not
  silently: the SIP stack has already opened a transaction for each one and closes it with an
  answer. An `INVITE` gets `100 Trying` and `480 Temporarily Unavailable`; `REGISTER`, `SUBSCRIBE`,
  `NOTIFY`, `MESSAGE` and `INFO` get `500`; `OPTIONS` (`200`) and an out-of-dialog `BYE` (`481`) are
  answered by the stack before the blacklist is consulted.
- Requests inside a call that is already up are let through, so phones that share a public address
  with a locked source keep their calls.
- A `REGISTER` that authenticates and binds at least one `Contact` deletes the failure count of its
  address, as `chan_sip` does, so the failures of another device behind the same address do not
  lock out the accounts that register there. An address already banned stays banned until its ban
  expires; a de-registration or a query clears nothing.
- When the table is full, the entry with the oldest `last_seen` is evicted
  (LRU) to make room for the new offender. The previous "FULL → reject"
  behaviour let an attacker rotating IPs past the cap escape blacklisting
  entirely; LRU eviction keeps the defence working under sustained attack
  at the cost of forgetting the least-recently-seen offender. A
  `NOTICE`-level log entry is written on every eviction so the operator
  can size `sofia_blacklist_max` appropriately if the eviction rate is
  high.

CLI:

```text
*CLI> sip show blacklist
*CLI> sip blacklist search <IP>
*CLI> sip blacklist delete <IP>
*CLI> sip blacklist clear
```

Configuration (`[general]` in `sofia.conf`):

```ini
; blacklist_ban - minutes a blocked IP stays banned after its last failure (and how
; long an accumulating failure counter is remembered). Default 1440 (24h).
; 0 = banning disabled entirely. Applied live on `sofia reload` (no restart).
blacklist_ban = 1440
```

A locked address is therefore not invisible: it still learns that a SIP server answers on the
port. What the lock stops is every attempt to authenticate, register or call from that address for
`blacklist_ban` minutes.

## NAT And Addressing

Important options:

```ini
externaddr=203.0.113.1
externhost=pbx.example.net
externrefresh=10
localnet=192.168.0.0/24
localnet=10.0.0.0/8
nat=force_rport,comedia
directmedia=no
```

Behavior:

- Local peers matching `localnet` keep local SDP addresses.
- Peers outside local networks can receive external SDP addresses.
- `force_rport` supports symmetric response routing.
- `comedia` supports learning RTP source addresses from received media.
- `directmedia=no` keeps RTP anchored through GABPBX.

NAT-aware in-dialog and SDP routing (chan_sip parity):

- Inbound INVITE matching falls back to a source-IP search of `peers` when
  the From-username does not name a configured peer. This lets `host=<ip>`
  trunks be identified by their SBC source address even when the carrier
  uses the dialled number as the From-user. Without this fallback the call
  would be answered like any name that cannot authenticate (a 401 the trunk
  cannot answer). A provider whose INVITEs come from addresses no peer
  matches needs a peer per source address.
- The SDP `c=` host on incoming responses is replaced with `peer->src_addr`
  for peers with `nat=force_rport` or `comedia` when the advertised host is
  a private LAN address. RTP is then sent to the public NAT-mapped source
  the phone actually registered from instead of the unroutable LAN address
  many NAT'd UAs leak in their SDP.
- The outbound INVITE handle disables sofia-sip's auto-ACK for NAT'd peers
  and emits a manual `ACK` pinned to `peer->src_addr` via `NUTAG_PROXY`.
  Without this override the 2xx-ACK would route to the LAN address in the
  200 OK `Contact:` URI and never arrive, leaving the phone to retransmit
  200 OK until the dialog dies. The same NUTAG_PROXY override is applied
  to in-dialog `BYE` and `REFER`.
- The outbound INVITE to a registered NAT'd peer (and each forked-contact
  INVITE, plus any directmedia re-INVITE) is itself routed to the contact's
  learned public source via an operation-level `NUTAG_PROXY`, while the
  Request-URI keeps the (private) `Contact`. A registered PBX or phone behind
  NAT advertises a private LAN address in its `Contact`; without this override
  the call INVITE would be sent to that private address and black-hole, so the
  device never rings. The proxy is applied on the request operation itself -
  not only at handle creation, which does not steer the initial INVITE in this
  stack - and is copied onto the winning leg after a parallel fork so later
  re-INVITEs keep routing to the public source. The Request-URI is left as the
  Contact, matching `chan_sip` (which sends to the registered source); a
  non-NAT peer is unaffected.

DNS manager integration:

- Hostname-based peers can use async DNS tracking.
- Address changes can produce AMI `DnsManagerUpdate`.

## Media And Codecs

`chan_sofia` integrates with the GABPBX RTP engine.

Supported media behavior:

- Codec offer/answer processing.
- Static RTP payloads for classic codecs.
- Dynamic RTP payloads for codecs such as Opus.
- DTMF mode handling.
- Inband DTMF through DSP when configured.
- RTP timeout, hold timeout and keepalive.
- RTCP (RFC 3550) on every non-WebRTC audio leg, RTP/AVP and RTP/SAVP: sender/receiver reports
  on the RTP port + 1, the peer's reports read (`sip show channelstats`). WebRTC legs use
  rtcp-mux. Natively (p2p) bridged legs send no reports, as with `chan_sip`. A leg's media stop
  when its channel hangs up, also while a blind transfer's deferred BYE keeps the dialog open.
  While a leg's media go directly between the endpoints (`directmedia`), and during a T.38 fax
  without audio, its RTCP is paused, and it resumes when the audio returns to the PBX or the fax
  is refused or ends, as `chan_sip` does.
- Direct media policy.
- Hold detection and bridge hold signaling.

Common peer media options:

```ini
disallow=all
allow=opus
allow=alaw
allow=ulaw
dtmfmode=auto
directmedia=no
rtptimeout=30
rtpholdtimeout=300
rtpkeepalive=0
```

Opus requires `codec_opus` and `libopus`. The codec module provides the Opus
translator and runtime CLI:

```text
*CLI> opus show
```

### Which audio codec a call uses (1.9.26)

`allow=` / `disallow=` are the codecs of an account, for the calls it receives **and** the calls it places: an INVITE
from it that offers none of them gets `488`. An account without them has the list of `[general]`, and so has a call
that matches no account (as `chan_sip`).

- **A call the PBX places** (the called leg) offers the account's codecs in the order of its `allow=` lines.
- **A call the PBX receives**, on a leg that is not WebRTC:
  - its codec is the first one of the caller's offer that the account allows: the order is the caller's, `allow=`
    only says what is acceptable (RFC 3264 §6.1);
  - the answer names that one codec and `telephone-event`, and so does every later SDP on that leg (RFC 3264 §6.1 and
    §10.2: a channel takes one codec at a time, and an answer must list only what will be accepted); a hold or a
    re-INVITE that still lists the codec keeps it.
- **The caller follows the called leg**, so that nothing is transcoded. When the called leg answers on another codec
  that the caller also offered and its account allows:
  - a caller not answered yet is answered with that codec;
  - a caller already answered (an IVR, a queue, a `183` with SDP) gets one re-INVITE that offers it (RFC 3264 §8.3.2).
    Refused, the call goes on transcoded and that codec is not offered again; a `491` is retried (RFC 3261 §14.1).

  A caller that offered one codec only (most carriers) is never re-INVITEd. Two inbound legs bridged together do not
  follow each other; nothing changes during T.38 or while the media go direct.
- If the two legs end on different codecs, the PBX transcodes. The RTP bridge joins two legs only when they use the
  same codec.

**WebRTC legs** are not part of this: they are answered with every common codec in the order of `allow=`, they never
follow, and the PBX transcodes when the other leg uses another codec. For Opus end to end between softphones put
`opus` first in the `allow=` of those accounts.

`preferred_codec_only` now only narrows the offers the PBX sends and the answers of WebRTC legs.

### DTMF handling (`dtmfmode`, chan_sip parity)

`dtmfmode` selects how DTMF digits are carried, and `chan_sofia` follows
`chan_sip` semantics end to end:

```ini
dtmfmode=auto        ; rfc2833 | info | inband | auto
```

- **`rfc2833`** — out-of-band telephone-event (RFC 4733/2833). The
  `telephone-event` payload is offered in SDP **only** for the RFC 2833 modes
  (`rfc2833`, and the RFC 2833 branch of `auto`); `info` and `inband` do not
  advertise it. The negotiated RTP DTMF property (`AST_RTP_PROPERTY_DTMF`) is
  set to the mode actually negotiated for the call, which can differ from the
  configured value.
- **`info`** — DTMF is carried in SIP `INFO`. Inbound `INFO` bodies are parsed
  in both the `application/dtmf-relay` and numeric forms, including the numeric
  `Signal=` values (`10` → `*`, `11` → `#`, `12`-`15` → `A`-`D`) and a `Flash`
  signal.
- **`inband`** — in-band tone detection through the GABPBX DSP.
- **`auto`** — resolved at SDP commit: if the far end offered
  `telephone-event` the call uses RFC 2833, otherwise it falls back to in-band
  DSP detection. The DSP is reconfigured in place when the mode is resolved,
  without being freed under a live call, so a fax tone (CNG) already being
  detected is preserved.

The `SIPDtmfMode()` dialplan application re-syncs the DTMF mode on a live
channel, and `AST_OPTION_DIGIT_DETECT` (used by applications that toggle digit
detection at runtime) is honoured.

### Ringback and call-progress tones

While the callee is alerted, an inbound call that is still ringing for its own INVITE gets a
`180 Ringing` and the caller's phone plays its own ringback; `progressinband` decides when the
tone is also sent in-band, as in `chan_sip`. A caller that the dialplan has already answered (a
menu option that dials an extension, a ring group, a queue, a transfer) can no longer receive a
provisional response (RFC 3261 §17.2.1), so `chan_sofia` sends no SIP message and the core plays
the ring tone of the channel's tone zone in-band, exactly as with `chan_sip`. `Busy()` and
`Congestion()` after `Answer()` play the busy and congestion tones the same way instead of
sending a 486 or 503 into the established dialog, and a stop-tones indication stops them.
The tones come from `indications.conf`: set `country=` in its `[general]` section to the local
zone (the stock file says `us`), or `CHANNEL(tonezone)` for a single call.

## SRTP And Encryption

SRTP support uses the GABPBX SRTP layer and helper code under
`channels/sofia`.

Important options:

```ini
encryption=no
srtpcipher=
srtp_per_suite_keys=no
```

Operational notes:

- `res_srtp.so` must be loaded for SRTP.
- Unset encryption fields should behave as disabled.
- If encryption is enabled but SRTP setup fails, call setup should fail clearly.
- Per-suite fresh key policy is available as a stronger `chan_sofia` option.
- Replay protection (RFC 3711 §3.3.2), `rtp.conf` `[general]` `srtpreplayprotection=yes` (default):
  a packet behind the replay window — typically a late one from the previous network path after
  a Wi-Fi/mobile handover — and a duplicate are discarded. With `no`, a late packet re-creates
  the SRTP session (only for a device known to reset its sequence numbers mid-call).
  `res_srtp.so` and `res_rtp_gabpbx.so` must always be upgraded together.

## Identity Headers

Supported identity behavior includes:

```ini
callingpres=allowed_not_screened
sendrpid=no
trustrpid=no
fromuser=
fromdomain=
usereqphone=no
```

Concepts:

- `sendrpid=pai` emits P-Asserted-Identity.
- `sendrpid=rpid` emits Remote-Party-ID.
- Where the identity goes, as in `chan_sip`: the INVITE (the caller), a `180`/`183` after the
  connected party changed, the `200 OK` that answers a call (the party it is connected to;
  after a call pickup, the caller's number, also as the name since 1.9.36; since 1.9.35), and
  a re-INVITE when that party changes
  mid-call. Only when the channel has a connected number. Remote-Party-ID carries
  `party=calling` on a call GABPBX placed and `party=called` on a call it answered (a
  re-INVITE included); a prohibited presentation goes
  as `privacy=full` (Remote-Party-ID) or anonymous (P-Asserted-Identity), with `Privacy: id`.
- `trustrpid=yes` trusts inbound PAI/RPID from trusted peers.
- `usereqphone=yes` can append `;user=phone` for numeric SIP users.
- The `From` of an outgoing INVITE is `sip:<user>@<host>[:<port>]`, as in `chan_sip`:
  - The host is `fromdomain`, or else our address.
  - The port is the one of `fromdomain=host:port`, or else ours. It is written only when it
    is not the standard port of the transport (5061 for TLS, 5060 otherwise). This also
    applies after `anonymous.invalid`.
  - PAI/RPID never carry the port.
  - A 3CX trunk registered to a non-default port answered `403` with "Caller is not
    identified" until the INVITE carried both this port and the parameters of its
    registered Contact (see *Per-Contact registration*).
- `callingpres` sets the presentation of calls coming **from** the peer when no trusted
  PAI/RPID set one, as in `chan_sip`. On a call **to** a peer, the `From`, PAI/RPID and push
  follow the caller's own presentation (the connected line): a hidden caller goes out as
  `anonymous` in the `From`, PAI and `Contact` alike, and the called peer's `callingpres`
  never hides a visible caller.

Use `trustrpid=yes` only for trusted upstream systems or SBCs.

### Call forwarding set on the phone (300/301/302, 1.9.28)

A phone with call forwarding answers the INVITE with a redirection, usually `302 Moved Temporarily`, whose `Contact`
is the new destination (RFC 3261 sections 8.1.3.4 and 21.3.1 to 21.3.3). The call is forwarded there, as with
`chan_sip`. There is nothing to configure.

- **The destination is the user part of the `Contact`,** called through the dialplan as
  `Local/<user part>@<context>`, where `<context>` is the `context=` of the account that answered the redirection
  (or `FORWARD_CONTEXT` when the dialplan sets it). The host of the `Contact` is never called: a call only goes to a
  declared peer. What a phone may reach is what its context allows. `promiscredir` is read and unused.
- **Which `Contact`:** only a `sip:` or `sips:` URI with a user part; with several, the highest `q`, the first among
  equals. Parameters of the user part (`;phone-context=...`) are dropped and `%`-escapes decoded.
- **Not followed** (the call ends as busy, as before): `305 Use Proxy` (its `Contact` is a proxy for the same call,
  section 21.3.4); a `tel:` URI; a redirection without `Contact`; a user part that is empty, longer than an
  extension, or that holds `/`, `@` or a character that is not printable ASCII (the dialing application would read
  `technology/resource` or `extension@context`); a redirection of a re-INVITE; `Dial()` with option `i`.
- **What the caller and the next leg see:** the caller gets `181 Call is being forwarded`; the forwarded call
  carries a `Diversion`: the one of the redirection when the phone sent it (number, name and reason), else the
  account that redirected, reason `unconditional`.
- **Loops:** an extension already dialed in the call is not dialed again (`Skipping dialing interface ... already
  been dialed`), so two phones forwarding to each other do not loop.
- **Several phones on one account:** a redirection from one phone does not stop the others (only an answer or a
  `6xx` acts at once, RFC 3261 section 16.7 step 5). The call is forwarded when no phone answered, none rejected
  with a `6xx`, and the call ends with a `3xx` as its best response; while another phone is still ringing nothing
  is forwarded.
- **Log:** `Sofia: '<account>' answered 302: the call is forwarded to '<number>' (Contact host <host>)`, then the
  dialing application's `Now forwarding ...`.

The `Diversion` header of a request or a redirection is read with its display name and its `reason=` (RFC 5806
section 4: the parameters follow the name-addr); only its first value, the latest diversion, is used.

### Forced Diversion on Forwarded Calls (`forceddiversion`)

When a call is forwarded out a trunk, some carriers validate the forwarded leg against
the **diverting** party — a number they provision for that trunk — rather than the
original caller. `forceddiversion` (per-peer) forces a trunk-owned DID as the diverting
party in the outbound `Diversion` header (RFC 5806):

```ini
forceddiversion=<trunk-DID>   ; e.g. a DID the carrier provisions for this trunk
```

- The `Diversion` is emitted **only when the call carries a redirect indication** — set
  `REDIRECTING(from-num)` or `REDIRECTING(reason)` in the dialplan before `Dial()`. A
  plain, non-forwarded call never gets a `Diversion`.
- It overrides only the **diverting** number, with privacy off. It does **not** touch the
  caller identity: keep `CALLERID(num)` as the original caller and do not point
  `fromuser=` at the DID, so the `From` still carries the real calling party.
- Empty (default) keeps the legacy data-driven `Diversion` behavior.
- Readable from the dialplan with `SIPPEER(<peer>,forceddiversion)`.

## Transfers

REFER transfer support is controlled by:

```ini
allowtransfer=yes
```

Behavior:

- Inbound SIP REFER can trigger transfer handling.
- `allowtransfer=no` rejects REFER with policy response.
- AMI `TransferRejected` can report rejected transfer attempts.
- AMI `ReferProgress` reports transfer progress notifications.

Blind-transfer dialog teardown (chan_sip parity):

- After the terminal `NOTIFY 200 OK` is delivered to the transferer, RFC 5589
  §6.1 expects the transferer's UA to send `BYE` to release its own dialog.
  `chan_sofia` does not race the UA with its own `nua_bye`; doing so would
  cause sofia-sip to drop the pending terminal NOTIFY and leave the UA stuck
  with a connected-but-silent dialog. The transferer-side pvt is marked
  `defer_bye`, the channel is detached, and the SIP dialog stays alive
  waiting for the UA-initiated BYE.
- A safety-net timer (32 s, mirroring chan_sip `DEFAULT_TRANS_TIMEOUT`)
  fires `nua_bye` itself if the transferer's UA never BYEs. This bounds the
  leak window for misbehaving UAs without disturbing well-behaved ones.
- The failure path (no bridged channel found at REFER time) still queues an
  immediate hangup; only the success path defers.

Attended transfer to a call that is still ringing (semi-attended, chan_sip parity):

- When the transferer completes an attended transfer (REFER with `Replaces`) before the
  target answers, the transferee is joined to the ringing consult call and hears the ring
  tone of its tone zone in-band until the target answers or the consult gives up, as
  with `chan_sip`. A fully attended transfer (target already answered) plays no tone.

### Originating transfers (outbound REFER)

`chan_sofia` can also **originate** a SIP `REFER` to push a connected call away —
the outbound half of transfer, used when the PBX (not the remote UA) decides to
transfer. Two entry points, both routed through the same REFER engine:

- **`SofiaTransfer(<refer-to>[,<replaces>])`** — a dialplan application. `<refer-to>`
  is a configured peer name (routed to its registered contact), a `sip:`/`sips:`
  URI, or a bare extension (resolved against the local domain). With no `<replaces>`
  it is a **blind** transfer; with `<replaces>` (`"callid;to-tag=X;from-tag=Y"`) it is
  an **attended** transfer — the Replaces is percent-encoded into the Refer-To so the
  referee replaces an existing dialog.
- **`Transfer(<dest>)`** — the standard blind-transfer app (requires `app_transfer`
  loaded). chan_sofia now implements the channel `transfer` callback, so `ast_transfer`
  / `Transfer()` / AMI blind transfer emit a SIP `REFER` on the call's dialog.

```ini
; blind: refer the caller to extension 200
exten = _X.,1,SofiaTransfer(200)
; blind to an explicit URI
exten = _X.,1,SofiaTransfer(sip:agent@example.com)
; attended: connect the caller to an existing dialog via Replaces
exten = _X.,1,SofiaTransfer(sip:agent@example.com,abc123@host;to-tag=t1;from-tag=f1)
```

The REFER is sent on the Sofia event thread; the transfer result is fed back to the
dialplan as the standard transfer outcome — the implicit refer subscription's final
`NOTIFY` (`message/sipfrag`) maps a `2xx` to success and anything else (or a 30 s
timeout, or a hangup) to failure, so `Transfer()` never blocks indefinitely. Only one
outbound REFER is allowed in flight per dialog at a time. Outbound REFER is initiated
by your own dialplan, so it is not gated by `allowtransfer` (that governs *inbound*
REFER only).

Early-media on outbound legs (chan_sip parity):

- When the dialplan signals `AST_CONTROL_PROGRESS` (carrier sends 183 with
  SDP) and `prematuremedia=no`, `chan_sofia` forwards `183 Session Progress`
  with an SDP body that answers the inbound INVITE offer. This is the
  chan_sip behaviour. The body lets RFC 3262 100rel-capable UAs (which
  trigger reliable provisional responses on the outbound leg) settle
  offer/answer at the early-media stage; without SDP the offer would stay
  pending and a spurious empty `200 OK` to the INVITE would fire after the
  UA's PRACK.

Recommendation:

- Keep transfers open for trusted internal phones.
- Disable REFER on untrusted external trunks unless required.

## Orphan 2xx After Non-2xx Final (RFC 3261 §13.2.2.4 / RFC 6026)

Some forking proxies in the field violate RFC 3261 §16.7 by relaying a
non-2xx final response (typically `486 Busy Here`) and *then* a `200 OK`
on the same INVITE transaction. The UAC has already torn the call down
when it sees the `486`; the late `200 OK` would otherwise be silently
dropped, leaving the answering UA retransmitting its `200 OK` for `64*T1`
(~32 s) with a stuck media leg and a later `BYE` answered `481 Call/
Transaction Does Not Exist`.

`chan_sofia` recognises this case and emits `ACK` followed by `BYE` per
RFC 3261 §13.2.2.4 (a UAC MUST ACK every 2xx and, if it no longer wants
the dialog, MUST send a BYE). The flag that drives the recognition is set
in the non-2xx final paths of the outbound INVITE response handler so the
late 2xx is correctly classified when it arrives.

What you will see when the case fires:

```text
NOTICE  Sofia: orphan 200 OK on terminated INVITE <call-id>: ACK + BYE per RFC 3261 13.2.2.4
```

The `LOG_NOTICE` is visible at default log level so the path is auditable
without enabling debug. The same fix is applied to `chan_sip` for parity,
where the equivalent log line is:

```text
NOTICE  Got 2xx (200) on already-terminated INVITE <call-id>: ACK + BYE per RFC 3261 13.2.2.4
```

The fix addresses the UAC-side hygiene gap only. The root cause of a
lost call in this scenario — the proxy emitting two final responses on
one transaction — must be fixed at the proxy. This handler stops the
~32 s retransmit storm, clears the ghost media leg on the answering UA,
and prevents the trailing `481` from the orphan `BYE`.

## The extension of an incoming call

The dialplan extension of an incoming INVITE is the user part of its **Request-URI**, `s` when it
has none — as in `chan_sip`. The Request-URI names what the request is for; the `To` names the
original recipient, which is somebody else on a forwarded call (RFC 3261 §8.2.2.1): a forward from
another PBX arrives with the new target in the Request-URI and the number first called in the `To`,
and goes to the target. A %-escaped user that does not match as sent is tried decoded. `${EXTEN}`,
the `404 Not Found` for an unknown extension and the `484 Address Incomplete` (`allowoverlap=yes`)
all follow it. On a `register =>` trunk the provider calls the Contact we registered, so the
extension is the line's `/extension`, else `s`.

The host of the Request-URI, without its port, is set on the channel as `${SIPDOMAIN}`, as in
`chan_sip` (outbound calls leave it unset). A dialplan can use it to tell calls addressed to a
private address, `${REGEX("^10\." ${SIPDOMAIN})}`, or to check it against the configured domains,
`${CHECKSIPDOMAIN(${SIPDOMAIN})}`.

## Call Limits

Options:

```ini
callcounter=no
call-limit=0
busylevel=0
busy_on_busy=no
```

Behavior:

- Active, ringing and on-hold counters are tracked.
- `call-limit` enforces a hard cap.
- `busylevel` can create a softer busy threshold.
- `busy_on_busy` returns BUSY (the caller gets `486 Busy Here`) to a new call when **any
  device** registered to the account is already on a call, instead of ringing the other
  devices (or presenting the call as call-waiting). It counts every registered contact's
  active calls, so it works across all of an account's devices. In `[general]` or per peer;
  as a realtime column it is read as `1`/`0` or `yes`/`no`. It was named `busy_on_active`
  before 1.9.41, and that name is still read the same. **Self-call exception (1.8.0):** a
  device dialing its own extension does not trip `busy_on_busy` on account of its own
  in-progress leg — the caller's own binding is excluded from the check — while a
  *different* device already in a call still returns BUSY. Up to 1.9.40 the option refused
  the first call to an account with one registered device and its busy reached the caller
  as 603; both fixed in 1.9.41.

CLI:

```text
*CLI> sip show inuse
*CLI> sip show inuse all
```

AMI:

- `SIPshowpeer` reports call usage fields.
- `PeerStatus` reports call-limit and counter transitions.

## Subscribe And MWI

Options:

```ini
allowsubscribe=yes
subscribecontext=presence
subscribemwi=no
mwiexpiry=3600
mailbox=100@default
```

Current behavior:

- `message-summary` (MWI) SUBSCRIBE is handled. The subscriber is the account in
  the `From` user part, as in `chan_sip`. The request is authenticated with that
  account's credentials, and the subscription reports that account's mailbox.
  The Request-URI may be an alias such as the voicemail access number
  (`sip:*97@pbx.example.com`, what phones set to "subscribe MWI to voice mail"
  send) or have no user part (RFC 3842 section 3.12). The NOTIFY body names the
  account in `Message-Account`. A `From` that is not an account is answered as a
  wrong password, and counts toward the blacklist.
- `presence` / `dialog` / `dialog-info` (BLF) SUBSCRIBE is handled — see
  *Presence and BLF* below.
- `allowsubscribe=no` rejects SUBSCRIBE by policy (global if no peer allows it,
  or per-peer).
- `subscribecontext` selects which dialplan-hint context a watcher may subscribe
  to (presence/BLF).
- Any other event package is answered `489 Bad Event` with `Allow-Events` (RFC 6665 section 4.2.1.1).

### MWI delivery mode (`subscribemwi`)

A peer with a `mailbox=` reflects that voicemail box's state. `subscribemwi`
(`chan_sip` parity, default **no**) chooses how:

- **`subscribemwi=no` (default) — unsolicited.** The phone does *not* need to
  SUBSCRIBE: a `message-summary` NOTIFY is pushed to its registered contact on each
  successful REGISTER and whenever the mailbox count changes (RFC 3842,
  `Subscription-State: active`).
- **`subscribemwi=yes` — SUBSCRIBE-only.** MWI is delivered only on an active inbound
  MWI subscription dialog; nothing is pushed unsolicited. Use this for phones that
  subscribe for MWI themselves.

A subscribing phone keeps receiving solicited NOTIFYs on its dialog and is *not* also
pushed unsolicited (no double notification). The unsolicited NOTIFY is sent with
`nua_method` rather than `nua_notify`, because this Sofia-SIP build rejects an
out-of-dialog `nua_notify` locally; the same mechanism backs `sip notify`.

### What every MWI NOTIFY carries

Each `message-summary` NOTIFY, unsolicited or inside a subscription, is built the way
`chan_sip` builds it, for the device it goes to:

- **Contact.** Our address and port as that device sees them, with `;transport=`
  when the transport is not udp: `<sip:*@203.0.113.10:5060>` over udp,
  `<sip:*@203.0.113.10:5061;transport=tls>` over tls. RFC 3265 section 7.1 makes the
  Contact mandatory in a NOTIFY, and some devices reject one without it with
  `400 Missing Contact header`.
- **Message-Account.** `sip:<vmexten>@<host>`, where the host is the peer's
  `fromdomain` or else our address. The port follows when it is not the standard one
  of the transport (5061 for tls, 5060 for the rest), and `;transport=` when the
  transport is not udp. A port in `fromdomain=host:port` replaces ours. `vmexten`
  defaults to `gabpbx`, as in `chan_sip`. RFC 3842 section 5.2 requires a SIP URI here.
- **Our address** is the route towards the device, `externaddr` when the device is
  outside `localnet`, and the listener port of the transport it registered or
  subscribed on (`bindport`, `tlsbindport`, `wsbindport`, `wssbindport`). Each device
  of a multi-device account gets its own.

Example, a device registered over tls on port 5061 of 203.0.113.10:

```
Contact: <sip:*@203.0.113.10:5061;transport=tls>

Messages-Waiting: yes
Message-Account: sip:gabpbx@203.0.113.10;transport=tls
Voice-Message: 1/0 (0/0)
```

### Outbound MWI watcher (`mwi_subscribe`)

The options above are the *server* side — phones subscribe to this PBX. chan_sofia
can also be the **watcher**: a per-peer

```ini
mwi_subscribe = 1234@default     ; <local-mailbox>[@context]
```

makes chan_sofia send a `SUBSCRIBE` for `Event: message-summary` to that trunk and
inject the upstream's `Voice-Message: N/M` (RFC 3842 / RFC 6665) into the **local**
MWI cache as `1234@default` — so local phones watching that mailbox light up from
an **upstream** voicemail server. `chan_sip` had no equivalent.

It starts after the trunk's REGISTER `200` (for `register=>` trunks) or at load
(static-host peers), is refreshed by the stack on the `mwiexpiry` interval, honours
`outboundproxy` (initial `Route`), and clears the lamp when the upstream terminates
the subscription. A failed initial SUBSCRIBE (server momentarily unreachable) is
retried with backoff; a terminal authentication failure is not retried — fix the
secret and `sip reload`. This is distinct from the inbound `subscribemwi` setting.

AMI:

- `SubscribeRejected`
- `SofiaPresenceState`

## Presence and BLF

chan_sofia serves inbound presence/BLF subscriptions so busy-lamp-field keys and
presence indicators track an extension's state — a `chan_sip` drop-in.

A watcher sends a `SUBSCRIBE` with `Event: dialog` (BLF) or `Event: presence` for
a watched extension. chan_sofia registers a dialplan **hint watcher** for that
extension (so `core show hints` counts the watcher), accepts the subscription
with `200 OK` (as `chan_sip`; RFC 6665 section 8.3.1 forbids `202` to a
`SUBSCRIBE`), and pushes a `NOTIFY` whenever the watched extension's state
changes:

- `Event: dialog` → `application/dialog-info+xml` (`<state>` =
  `terminated`/`early`/`confirmed` for idle/ringing/in-use).
- `Event: presence` → chosen from the whole `Accept` list in `chan_sip`'s order:
  `application/pidf+xml` whenever it is listed, else `application/dialog-info+xml`,
  else `application/cpim-pidf+xml`, else `application/xpidf+xml`; with no `Accept`,
  `application/pidf+xml` (RFC 3856 section 6.5: the format every presence watcher
  supports). A watcher listing pidf+xml and xpidf+xml gets PIDF: an extension in a
  call is `<basic>open</basic>` with the activity `busy`.

Requirements and behavior:

- The watched extension must have a dialplan **hint**, e.g.
  `exten => 211,hint,SIP/211`. With no hint the SUBSCRIBE is answered `404`.
- A realtime account with `regexten` and `subscribecontext` gets its hint
  (`<regexten>@<subscribecontext>` → `SIP/<name>`) when it is loaded: a registration, a call, or a
  `SUBSCRIBE` to it. With no hint yet, as after a restart, the `SUBSCRIBE` loads the account named as the
  extension, else the realtime account whose `regexten` is the extension in the watcher's
  `subscribecontext` (since 1.9.34), and is answered `200` with a `NOTIFY` of its state, such as not
  registered. An extension of another `subscribecontext`, or of no account, is answered `404` (RFC 3261
  §21.4.5); a `regexten` of several extensions (`ext1&ext2`) or with an `@context` is not matched.
- The hint is looked up in `subscribecontext` (else the peer's context, else
  `default`).
- The watched extension is the user part of the `SUBSCRIBE`'s Request-URI (`s` when it has none),
  as in `chan_sip`; a %-escaped user with no hint as sent is tried decoded. The `To` names the
  `entity` of the NOTIFY body.
- `allowsubscribe` gates whether subscriptions are accepted (global + per-peer).
- For a watcher with `nat=` or on a WebSocket, every NOTIFY (the final one of an
  unsubscribe too) goes to the address and transport the `SUBSCRIBE` came from, so
  two devices of one account each get their own; any other watcher is reached at
  its `Contact`.
- A `SUBSCRIBE` inside a call's dialog (dialog reuse, deprecated by RFC 6665
  section 4.5) is answered `403 Dialog sharing not supported` (section 4.5.2); the
  subscriber subscribes on a dialog of its own and the call is not affected.
- The driver provides a device-state callback for `SIP/<peer>`, so a hint over
  `SIP/<peer>` reflects offline (unregistered / unreachable), call-limit busy,
  and on-hold; in-call (in-use/ringing) is derived from the active channel.
  Registration and qualify transitions trigger a hint re-evaluation so watchers
  are notified when an endpoint comes online or goes offline.
- `Subscription-State` is sent on every NOTIFY (`active;expires=N`, and
  `terminated;reason=timeout` on teardown), per RFC 6665.
- Several devices of one account can watch the same extension. A subscription is
  kept per account, extension, event package and **device**:
  - a device is its `+sip.instance` when the Contact has one, else its transport,
    source address and Contact;
  - a refresh is matched by its dialog first, so a NAT port move keeps it;
  - the same device subscribing again in a new dialog (a phone that restarted)
    replaces its own subscription;
  - at most 32 subscriptions per account, extension and event (the oldest is
    ended with a terminated NOTIFY).
- Subscriptions are torn down on an explicit unsubscribe (`Expires: 0`, that
  device's only), on a re-SUBSCRIBE that replaces a prior one of the same device,
  on a NOTIFY answered with a code RFC 6665 §4.2.2 says MUST remove it (404, 405,
  410, 416, 480-485, 489, 501, 604) or whose WebSocket connection is gone, and —
  for endpoints that simply vanish — by a periodic expiry sweep that removes
  subscriptions past their granted `Expires`. A NOTIFY with no answer keeps the
  subscription, as with `chan_sip`.
- The `dialog-info` `version` keeps increasing across a refresh that replaces a
  subscription of the same dialog (RFC 4235).

Each pushed NOTIFY also emits an AMI `SofiaPresenceState` event (watcher, watched
extension, previous→new state, dialog state, body format, version) for
monitoring — useful for diagnosing BLF/presence in the field.

### Outbound PUBLISH (publish state to a central server)

The watcher side above lets phones subscribe to *this* server. The **publish**
side is the mirror image: chan_sofia can act as an Event Publication Agent (EPA)
and **PUBLISH** an extension's dialog state *out* to a central presence server
(an Event State Compositor, e.g. Kamailio's presence module). The central server
then distributes state to watchers across a cluster or federation — so BLF works
beyond a single PBX. `chan_sip` had no equivalent.

For each peer with `publish=yes`, chan_sofia publishes the peer's hint state
(`application/dialog-info+xml`, RFC 3903) to the configured server:

```ini
[general]
publish_server  = sip:presence.example.com:60000   ; the central ESC (host:port)
publish_domain  = example.com                       ; presentity domain (default: the server host)
publish_expires = 3600                              ; refresh interval, seconds (min 30)
publish_format  = dialog-info                       ; dialog-info (RFC 4235, default) or pidf (RFC 3863 presence)
;publish_username = pbxpublisher                    ; only if the ESC challenges the PUBLISH
;publish_password = s3cr3t

[1001]
type=peer
host=dynamic
regexten=1001
subscribecontext=blf
publish=yes                                         ; publish this peer's hint state
;publish_exten=1001                                 ; override which exten(s) to publish (default: regexten/name)
```

The published presentity is `sip:<regexten>@<publish_domain>` and the state comes
from the peer's `subscribecontext` dialplan hint, so a published peer needs a
`regexten`, a `subscribecontext`, and a real hint. The full RFC 3903 lifecycle is
handled: the initial PUBLISH stores the server's `SIP-ETag`, refreshes and
state-changes carry `SIP-If-Match` with an incrementing version, `423 Interval
Too Brief` is honoured, and the publication is removed at shutdown.

The body format is selectable with `publish_format`: `dialog-info` (call state,
`Event: dialog`, the default) or `pidf` (RFC 3863 presence — open/closed/busy,
`Event: presence`, `application/pidf+xml`) for servers that key on a presence
package. Changing it rebuilds the publications on reload. `publish_exten` overrides
*which* extension(s) a peer publishes (same `ext1&ext2@ctx` grammar as `regexten`)
when the published presentity should differ from the dialplan `regexten`.

The feature is **off** until `publish_server` is set. Initial sends are jittered
and per-presentity sends are serialized, so a large fleet (thousands of peers)
does not overwhelm the central server at startup. A `sip reload` reconciles
publications live — it adds peers that gained `publish=yes`, removes (with an
Expires:0 unpublish) peers that dropped it, and rebuilds when the server/domain/
expires settings change — so no restart is needed for PUBLISH config changes.

The published state is taken straight from gabpbx's native dialplan hints: each
publication registers as an extension-state watcher (it appears as a watcher in
`core show hints`), so the state it publishes always matches the hint — there is
no parallel state system. Any hint works (`SIP/<peer>`, `Custom:`, mixed); when
the hint changes, the publication re-publishes.

`sip show publications` lists the live publications, showing the last published
state vs the current hint state, whether an ETag is held, the refresh interval,
the time to the next send, and the last result code:

```text
Peer        Presentity              LastState  Current  ETag  Expires  NextSend  Last  Target
1001        sip:1001@example.com    Idle       InUse    yes   3600     3210s     200   sip:1001@example.com:60000
```

The PUBLISH configuration also appears in `sip show settings` (the auth password
is shown as `<set>`, never printed).

## Mobile Push Wake-up

A mobile softphone cannot keep its SIP socket alive in the background: the OS kills the
app (the binding disappears) or freezes it with the socket open but dead. With push
wake-up enabled, `chan_sofia` wakes the phone instead of failing the call.

**Token capture.** The app adds four headers to its REGISTER — `X-Device-ID` (stable per
installation), `X-Push-Token`, `X-Push-Platform` (`ios`/`android`), `X-Push-Type`
(`voip`/`fcm`; a 64-hex token classifies as APNs VoIP when the header is absent). The
registrar stores one row per device in a local SQLite realtime store (families
`pushtokens`/`pushlog` via `res_config_sqlite3`) and in a global in-memory cache
preloaded at module load, so the dial path never reads a database. Retention rules:

- Unregister (`Expires: 0`) **with** `X-Device-ID` deletes that device's token only.
- Unregister **without** it keeps the token — a logged-out phone must stay wakeable.
- A token purges automatically on APNs `BadDeviceToken` (both environments) or `410`,
  FCM `404`/`400`, after 5 pushes with no wake REGISTER, or past `push_token_ttl` days.

**Park and push.** A call to a dynamic peer with usable tokens and no live binding is
parked (bounded registry: 4 calls per peer, 64 global) and one push per device is sent
through the companion sender scripts (APNs VoIP over HTTP/2 with production→sandbox
fallback; FCM v1 data message). The sender runs on a dedicated taskprocessor with an
argv-only fork/exec — never a shell — a captured one-line result, an 8-second deadline
and SIGKILL; tokens are always redacted in logs. The push payload's `uuid` is a
pre-generated Call-ID. Its `caller` and `callerName` both carry the calling party's number,
the same user the INVITE's `From` carries (the connected line of the outbound leg, not the
dialled extension), and `anonymous` / `Anonymous` when the caller's presentation is
restricted, so the incoming-call screen built from the push matches the one built from the
INVITE.

**Resume.** Any successful REGISTER of the account delivers its parked calls: the INVITE
goes out through the same builder normal calls use, carrying the announced Call-ID, so
the phone can match the push to the incoming call and reuse its CallKit entry. The
resumed INVITE offers our address toward the woken device, resolved for that device's own
contact (before 1.9.12 a call to an extension whose devices were all asleep offered `0.0.0.0`
and had no audio). If no
device registers within `push_wait`, the caller gets `NOANSWER` — no-answer forwards and
voicemail behave exactly as for an unanswered desk phone, and trunk failover logic does
not misfire.

**The no-answer guard (1.7.0).** The park path covers a phone whose binding is already
gone. An app *suspended* by the OS is nastier: its connection-oriented binding
(tcp/tls/ws/wss) still looks alive, the INVITE is sent into a dead socket, and nothing
comes back until the 32-second Timer B failure. To catch that, every non-forked outbound
INVITE to a peer with cached tokens carries a **driver-generated Call-ID** (the suspended
app emits nothing to react to, so the call's uuid must exist up front), and after posting
on a connection-oriented single live contact a `push_noresponse` timer (default 4 s)
arms. Any provisional disarms it. If it fires, the call parks **in flight** and the push
goes out announcing the Call-ID already on the wire — the phone dedupes by uuid, so the
user sees one incoming call whichever path delivers it. The wake REGISTER then swaps the
leg: the old one is detached first (a late `408`/`487` from it can no longer touch the
live call) and a fresh INVITE with the **same Call-ID** goes to the new binding; no
CANCEL hits the wire (with no provisional received, RFC 3261 §9.1 defers it anyway). A
provisional that arrives *after* the fire — a slow phone rather than a dead one —
quietly unparks the entry and the original leg wins. A caller who hangs up releases the
in-flight entry at once (before 1.9.13 it stayed until `push_wait`, counting a failed wake
against the device and logging a no-answer timeout for a call that had already ended).

**Multi-ring resume (1.7.0).** With several devices on one account, first-registrant-wins
delivered the call to whichever device re-registered fastest — rarely the one the user
picks up. Now the first wake REGISTER opens a **collect window** (`push_resume_window`,
default 2 s; 0 restores the legacy behavior) and the resume then sends **one fork INVITE
per live binding**, every branch carrying the announced Call-ID, so each phone matches
the INVITE to the push card it is already showing: all devices ring, the first `200`
wins, the losers get a real CANCEL from the forking engine. And since a phone may send
its wake REGISTER only after the user accepts the card — easily 10-30 s after the push —
the entry stays open while the call rings: a **late** wake REGISTER gets its own branch
appended (same Call-ID) and can still win the call.

**Ringing the live devices and waking the others.** When an account has some devices
registered and others reachable only through push, the call forks to the live bindings at
once and wakes the others announcing the same Call-ID; a woken device's REGISTER appends its
own branch to the ringing call. The fork is held open while a woken device may still join:
if the live branches fail first — a dead connection that fails at once, or a `4xx`/`5xx` from
the live device — the caller keeps hearing ringback until every pushed device has joined or
`push_wait` runs out, and only then gets the best final response of the branches (RFC 3261
§16.7 step 6). A `6xx` overrides the wait and cancels the other branches (see *When an outbound
call fails*). No branch is appended once a device has answered, the end of the call has been
decided, or a `6xx` has been received (RFC 3261 §16.7 step 5).

**Pushing a device whose connection is up (`push_voip_live`, `push_fcm_live`; `hold` since
1.9.25).** A live binding is no proof that the app reads its socket.
- An iOS app may be frozen on a socket the NAT dropped long ago.
- An Android app with the screen off may not be allowed to show the call.

Both options take `no`, `yes` or `hold`. `push_voip_live` applies to APNs VoIP devices and
`push_fcm_live` to FCM devices. Both default to `no`.
- `no`: the device gets only the INVITE on its live binding.
- `yes` (`push_voip_live` since 1.9.23): the device also gets a push with the INVITE's Call-ID.
- `hold` follows RFC 8599 §5.6.2, the push bucket. The device is treated as an asleep one:
  - Its live binding is left out of the first fork; when every live binding is held, the call
    is parked.
  - The device is pushed, and the INVITE goes to the binding of the REGISTER that follows,
    with the push's Call-ID.
  - `push_wait` bounds the wait. An Android device that never registers gets the
    `call_cancel` push.

A held device never ends up without the call. It gets the INVITE on its binding when:
- it has no usable token;
- it was pushed less than `push_min_interval` ago, unless a `call_cancel` went out since;
- no push can go out.

A device asks for push only while its REGISTERs carry a token (RFC 8599 §5.6.1: a REGISTER
without push parameters gets the normal SIP procedures).
- A REGISTER with `X-Device-ID` and no `X-Push-Token` forgets the token stored for that
  device, in the cache and in the database (`push_log` event `no_push`).
- The device is then neither pushed nor held: its INVITE goes at once on its live binding,
  as RFC 8599 §5.6.2 lets the proxy do for a UA that does not use push.
- A later REGISTER with a token stores it again. A REGISTER without `X-Device-ID` (a desk
  phone, a trunk) changes nothing.

This covers an app that cannot be woken by push, such as an iOS app running on a Mac,
whose VoIP pushes macOS drops, as long as it registers without a token.

`sip push purge <peer> <device-id>` forgets one stored token, in the cache and in the
database, when an operator knows it is useless.

**Answered elsewhere, told by SIP to a device that wakes late (1.9.41).** A push that must
show a call (an iPhone's VoIP push) cannot be taken back by another push. A pushed device
that no `call_cancel` can tell, and whose wake REGISTER comes after another device or
destination answered, gets once, within `push_wait` of the push, an INVITE with the Call-ID
its push announced (the `uuid`), without SDP, and at once the CANCEL of that INVITE with
`Reason: SIP;cause=200;text="Call completed elsewhere"` (RFC 3261 §9.1, RFC 3326 §3.1), so
its card ends as answered elsewhere and not as a missed call. If the device answers 200
before the CANCEL reaches it, it gets the ACK and a BYE with the same Reason. The app must
accept an INVITE without a body (RFC 3261 §13.2.1) for this to clear its card.

**Stopping an Android card the call never reaches (1.9.13).** On Android the call push puts the
incoming-call card on screen by itself. If the app never manages to send its wake REGISTER
(some vendors stop the background work that would send it), the phone never gets the INVITE,
so it cannot get the CANCEL either, and its card keeps ringing after the call is over.
`chan_sofia` therefore sends a second FCM data message, `type=call_cancel`, with the same
`uuid`, to every pushed Android device (`X-Push-Platform: android`, FCM token) that did not
receive an INVITE for that call:

- `reason=cancelled`: the caller gave up, or Dial's timeout ended the attempt (the callee leg
  cannot tell them apart), while the call waited for the device; also when a call delivered to
  other devices of the account ends unanswered.
- `reason=answered_elsewhere`: another destination of the same Dial answered (the case in
  which the SIP CANCEL carries `Reason: SIP;cause=200`), another device of the account
  answered. When a waiting call is delivered to the one device that registered, the others
  are told at the outcome of that call (since 1.9.41): `answered_elsewhere` when it is
  answered, `cancelled` when the caller hangs up.
- `reason=timeout`: no device registered within `push_wait`.

Devices that got the INVITE are recognised by their `+sip.instance` and receive the normal SIP
CANCEL instead; a device registered without an instance is left out whenever some device of
the account got the INVITE, since it may be that one. iOS devices never get one: a VoIP push
must report a call, and a woken iPhone gets the INVITE and the CANCEL. One cancel per device
per call. A device whose card was just cancelled is pushed again by a redial even inside
`push_min_interval`, and a second call to the account that arrived inside that interval, and so
was waiting on the cancelled card, is pushed to the device at that moment.

```json
{"message": {"token": "<FCM token>", "data": {"type": "call_cancel", "uuid": "<uuid of the call push>", "reason": "cancelled", "caller": "<as in the call push>", "callerName": "<as in the call push>"}, "android": {"priority": "HIGH", "ttl": "30s"}}}
```

The `ttl` is 30 s, not the call push's 0 s, so a phone that drops off the network for a moment
after showing the card still gets it. FCM does not guarantee the order of delivery, so the app
should remember cancelled uuids for a while and drop a call push that arrives after its
cancel; and FCM expects a high-priority message to end in something the user sees, which a
missed-call notification for `cancelled` and `timeout` provides. The native sender sends it;
the script sender runs `send_push_cancel.py <token> <caller> <callerName> <uuid> <reason>`
from `push_scripts` and, if that script is missing, sends no cancel and says so in the log
once a minute. The result goes to `push_log` as `cancel` (reason and result); a cancel never
changes the device's last result and never purges its token. Cancels use at most half of
either sender's queue, so call pushes always find room.

**Setup.**

```ini
; modules.conf                  ; the realtime engine must load before chan_sofia
preload => res_config_sqlite3.so

; res_config_sqlite3.conf
[general]
dbfile = /var/lib/gabpbx/push_tokens.sqlite3

; extconfig.conf
pushtokens => sqlite3,push,push_tokens
pushlog    => sqlite3,push,push_log

; sofia.conf [general]
push=yes
push_scripts=/etc/gabpbx/push
push_wait=24
push_token_ttl=30
push_max_devices=10
push_min_interval=5
push_noresponse=4        ; 1.7.0: seconds without any 1xx before the in-flight guard
                         ; fires (0 disables; clamped 2..10, always < push_wait)
push_resume_window=2     ; 1.7.0: seconds the resume collects wake REGISTERs before
                         ; forking to every binding (0 = first-registrant-wins; 0..5)
push_sender=native       ; 1.8.1: native | script — which transport sends the
                         ; notifications (reload-safe, so switching is a live A/B)
push_reregister=yes      ; 1.9.16: silent re-register push before a registration ends
push_reregister_lead=120 ; 1.9.16: seconds before the end (30..600), plus 0-59 s per device
push_log_retention=7     ; 1.9.18: days push_log keeps its rows (0 = keep them all; 0..3650)
push_log_purge_time=04:00 ; 1.9.18: local time of the nightly push_log purge (HH:MM)
push_voip_live=no        ; 1.9.23 (hold: 1.9.25): no | yes | hold for an APNs VoIP device with a live binding
push_fcm_live=no         ; 1.9.25: no | yes | hold for an FCM device with a live binding
```

Create the two tables once at deploy (`push_tokens` keyed on `(peer, device_id)` with
token/platform/type/instance/timestamps/fail_count columns; `push_log` as an event
journal) and enable SQLite WAL on the file so operator reads never block the driver.
From 1.9.16 the driver reads `push_log` by time once per start: an index keeps that cheap
on a busy box (`CREATE INDEX IF NOT EXISTS push_log_ts ON push_log(ts);`, run as the user
gabpbx runs as, so the WAL files keep their owner).
From 1.9.18 the driver also keeps `push_log` bounded, whatever `push_sender` says: every night
at `push_log_purge_time` (local time) it removes the rows older than `push_log_retention` days,
on its own database lane. One step removes at most one day of rows, counted from the oldest
one left, and the next step follows 5 s later, so a long backlog (the first night, a lowered
retention) never holds the database for long; one line at verbose 3 sums up the night. The
engine's delete must take an operator in the field name (`ts <`), as `res_config_sqlite3`
does from 1.9.18; with an engine that refuses it the purge logs once and stays off. The token
table is not touched by it (a token goes when the push service rejects it, or after
`push_token_ttl_days` without a REGISTER). `sip show push` shows the retention and the next run.
The sender scripts live in `push_scripts` with their APNs `.p8` auth key and FCM
service-account JSON beside them (mode 0600); from 1.9.13 the script sender also uses
`send_push_cancel.py` (see the `call_cancel` paragraph above). `push=no` on a peer opts it out.

**Observability.** `sip show push [peer]` lists cached tokens (redacted to
`first6…last4/length`) and parked calls; every transition is journaled in `push_log`
(`parked`, `sent`, `registered`, `resumed`, `timeout`, `caller_hangup`, `dead_token`,
`orphaned`; 1.7.0 adds `sent`/`noresponse` for a guard fire, `unparked` when the old leg
wins and `swap_fail` for an immediate post-swap failure; 1.9.13 adds `cancel` for each
`call_cancel` sent, and `sent`/`renotify` when a waiting call is pushed to a cancelled device; 1.9.16 adds `sent` with
Call-ID `reregister` for a re-register push, `orphaned`/`restart` for a parked call a restart cut, and `unparked`/`ended`
when an assisted call ends; `purged` marks a token removed with `sip push purge`, `no_push` one forgotten because the
device registered without one) and logged as `Sofia PUSH:`
driver lines; `sip show push` also reports the guard window (`noresponse=4s`).

**The re-register push, scheduled from the stored tokens (1.9.16).** A phone app that the
system stopped keeps no connection, so its registration lapses unless something wakes it.
With `push_reregister=yes` (the default) every device whose stored token is an FCM one gets
one silent `type=reregister` data push `push_reregister_lead` seconds (120 by default, plus
a fixed 0-59 s per device so phones that registered together are not due together) before
its registration ends. The schedule is the token rows themselves: `reg_expires` is stored on
every REGISTER and `last_push_at` after every push, and the table is read back at load, so a
restart loses no scheduled push. Those that fell due while gabpbx was down go out within two
minutes of the start, spread per device, and a REGISTER that comes earlier (a live app
refreshing on its own) moves the next one. A registration shorter than
`2 × (push_reregister_lead + 60)` seconds gets none (the live app refreshes it itself), and
neither does one that ended more than 30 minutes ago (the call push still wakes that phone).
These pushes always go through the native sender, whatever `push_sender` says, take at most
a quarter of its queue so a call push always finds room, and never go to an APNs VoIP
token: a VoIP push must report a call to CallKit or iOS terminates the app. Their result
only stores `last_push_at`; the token is dropped only when FCM says it no longer exists
(`404`). `sip show push` shows the state on its second line and the seconds left per device
in the `ReReg` column; the start logs `re-register schedule rebuilt from the database: N
push(es) due now, M planned`.

**A parked call cut by a restart (1.9.16).** A parked push call lives in memory. A clean
stop hangs it up and sends its `call_cancel` itself; a gabpbx that dies without its shutdown
(killed after a stop that hung, or crashed) cannot. At load the driver reads, on its database
lane, the `push_log` rows the previous run wrote shortly before it stopped: a call that was
parked or pushed and never ended gets the `call_cancel` it would have sent to each Android
device still showing its card, and is closed (`orphaned`/`restart`) so a second restart does
not repeat it.

**The sender (1.8.1).** By default the notifications are sent **natively, from inside the
module**: one bounded queue and one event-driven thread multiplexing several requests at a
time over **persistent HTTP/2 connections** to APNs (production and sandbox) and FCM, with
the APNs ES256 JWT and the Google OAuth access token signed by OpenSSL and cached in-thread
(≈50 and ≈55 minutes; never re-signed inside Apple's 20-minute floor). Compared with forking
a script per device — a fresh TLS handshake each time, and sends serialised one child at a
time — a production box went from **1341 ms** per notification to **228–332 ms cold and
~120 ms on a warm connection**, waking several devices concurrently.

`push_sender=script` restores the previous behaviour and is re-read on `sip reload`, so the
two transports can be compared live. The driver also falls back to the script sender **per
job** whenever a notification could not otherwise go out — libcurl absent or built without
HTTP/2, `res_curl` unavailable, an unreadable credential — logging it once a minute instead
of dropping the push; `sip show push` reports the active transport and the native queue
depth (`sender=`, `natq=`). The native lane needs libcurl with HTTP/2 and OpenSSL; built
without them the module compiles and uses the script sender exactly as before, and
`curl_global_init` remains owned by `res_curl`.

**One token, one installation (1.8.1).** A device row whose push token matches another row
of the same account is treated as the same app installation re-keyed: the stale row is
removed from the cache, the store and the log (`collapsed`). Apple and Google both define a
push token as identifying one app installation, so two rows holding the same live token
cannot be two handsets. This closes a leak nothing else could clean — a client that stops
sending its device identifier mid-session re-keys itself under a fallback name, and the
account then receives **two notifications per call**, which neither the logout delete (one
named row) nor the dead-token purge (both rows carry the same *valid* token) can resolve.
The boot-time preload runs the same path, so an existing store cleans itself on restart.

## Self-call ringing (1.8.0)

When several devices register to one account and that account dials **its own extension**,
`chan_sofia` rings every *other* registered binding and never the device that placed the
call — any transport (desk phone, softphone, WebRTC).

The calling device is identified by its INVITE transport source **or** its `+sip.instance`;
the instance match still recognises it after a mid-call NAT rebinding from a new source
port. That binding is excluded from the single-live contact selector, the multi-contact
fork, and — when the other devices are reachable only through push — from the wake push
and the parked-call resume (so the caller's own re-REGISTER never resumes the call it just
placed). `busy_on_active` also ignores the caller's own binding, so an autocall is not
answered `486 Busy` on account of itself; a *different* device already in a call still
trips it.

A bridge that results from a self-call between two SRTP/WebRTC devices of the same account
is carried through the **generic bridge**, not the P2P relay — see *RTP timeouts and media
bridging* below for why (`sofia_get_rtp_peer` returns `FORBID` for an SRTP leg).

## RTP timeouts and media bridging (1.8.0)

`rtptimeout`, `rtpholdtimeout` and `rtpkeepalive` (per-peer or `[general]`, in seconds; `0`
disables) are enforced by a 2-second sweep over the active dialogs:

```ini
; sofia.conf [general] — chan_sip semantics
rtptimeout=30            ; drop an answered call after N s with no inbound RTP
rtpholdtimeout=300       ; the same, while the call is on hold
rtpkeepalive=0           ; send a keepalive comfort-noise packet every N s of TX idle
```

A peer that disappears mid-call without sending a `BYE` (crash, reinstall, dead battery)
is torn down with a `NOTICE` after `rtptimeout` seconds instead of leaving the channel up
forever. A call whose media never started is left alone, and a T.38 session is skipped.

**SRTP bridges use the generic bridge.** For an SRTP/DTLS/WebRTC leg, `sofia_get_rtp_peer`
returns `AST_RTP_GLUE_RESULT_FORBID` (matching `chan_sip`). This forbids both direct media
and the P2P local RTP bridge: the P2P relay would forward each packet carrying the *source*
leg's SSRC/sequence re-encrypted under the *destination* leg's SRTP context, which the
receiver rejects on SRTP auth/replay (a bridge between two SRTP legs would be deaf both
ways). The generic bridge instead reads a decrypted frame and regenerates a fresh RTP
packet under the far leg's own SSRC/sequence.

**A WebRTC leg keeps its SSRC when the bridged source changes.** When the RTP arriving on
the other leg switches SSRC mid-call (a far end that answers, plays an announcement and then
bridges an agent without any SIP), the core signals a source change. A plain SIP leg gets a
new SSRC, as in `chan_sip`. A WebRTC leg keeps its SSRC and only marks the first packet of the
new audio: its SDP announces that SSRC (`a=ssrc`/`a=msid`) and no new SDP is sent, so a
browser keeps playing the announced stream and would play silence for a new one (Asterisk's
`chan_pjsip` keeps it on bundle legs too).

## SIP Instant Messaging (SIMPLE)

`chan_sofia` carries SIP `MESSAGE` (RFC 3428, SIP SIMPLE) both in and out of a call.

**In-call messages** always work: a `MESSAGE` received on an established call is queued
to the channel as a text frame (so `SendText()` / `ReceiveText`-style flows behave as on
`chan_sip`), and `SofiaSendMessage` on a live channel sends one in dialog.

**Out-of-dialog messages** (standalone instant messages, not tied to a call) are
**relayed natively between registered users by default** (1.4.1,
`message_autorelay=yes`): the sender is authenticated by digest, the target
extension is resolved through the auto-created hint namespace (the same one BLF
uses), and the message is fanned out to **every** registered contact of the
target peer — request-URI built per contact, Path and learned NAT source
honored. The sender gets `202 Accepted` when at least one contact was reached,
`480 Temporarily Unavailable` when none. If the target does not resolve to a
local peer, the message falls back to `message_context` dialplan routing; with
`message_autorelay=no`, everything routes through `message_context` as before.
Without either, an out-of-dialog `MESSAGE` is answered `405 Method Not Allowed`.

```ini
[general]
message_autorelay = yes         ; native user-to-user MESSAGE relay (default yes)
message_context = sipmessages   ; fallback context for inbound out-of-dialog MESSAGE

[1001]
type = friend
; message_context = sipmessages ; optional per-peer override
```

The launched dialplan extension can read these channel variables:

```text
SIPMESSAGE_FROM           From URI (sip:user@host)
SIPMESSAGE_FROM_DISPLAY   From display-name
SIPMESSAGE_TO             To URI
SIPMESSAGE_RURI           Request-URI
SIPMESSAGE_PEER           matched local peer name (empty for a guest sender)
SIPMESSAGE_CONTENT_TYPE   message Content-Type
SIPMESSAGE_BODY           message text
```

A sender that is not an account gets the answers of a wrong password (`401`, then `403`):
`allowguest` admits no unknown sender. A sender is matched to a peer by the From user-part. The accepted response is `202`, `404`
if the extension does not exist, `405` if messaging is off.

Example dialplan that logs and auto-replies:

```ini
[sipmessages]
exten = _X.,1,NoOp(SIP message from ${SIPMESSAGE_FROM}: ${SIPMESSAGE_BODY})
 same = n,SofiaSendMessage(${SIPMESSAGE_PEER},Got your message)
 same = n,Hangup()
```

**Sending out of dialog** — from the dialplan or AMI:

```ini
; dialplan
exten = _X.,1,SofiaSendMessage(1001,Hello from the PBX)
exten = _X.,1,SofiaSendMessage(sip:1001@example.com,Hello,sip:pbx@example.com)
```

```text
; AMI
Action: SofiaMessageSend
To: 1001
From: sip:pbx@example.com
Body: Hello from the PBX
```

`SofiaSendMessage(<peer-or-uri>,<body>[,<from>])` and the `SofiaMessageSend` AMI action
take either a configured peer name (routed to its registered contact) or a `sip:`/`sips:`
URI. The send is best-effort: the request is dispatched and the final response is logged.

## Fax And T.38

The driver has fax and T.38 configuration/display support for migration from
`chan_sip`.

Options include:

```ini
faxdetect=no
t38pt_udptl=no
t38pt_usertpsource=no
t38_maxdatagram=-1
```

`t38pt_udptl` and `t38pt_usertpsource` set in `[general]` are the default of every
peer, from the file or realtime, as in `chan_sip`. A peer's own key overrides them,
and an empty realtime column keeps the default. To accept T.38 from every peer:

```ini
[general]
t38pt_udptl = yes,redundancy
```

Realtime peers already loaded keep their values until they are loaded again or GABPBX
restarts (`sip reload` skips them).

T.38 is negotiated as with `chan_sip`:

- **A peer's T.38 offer** (a re-INVITE with a live `m=image`):
  - from a peer without `t38pt_udptl=yes`, it is answered `488` at once;
  - otherwise it is held (only the stack's `100`) until the fax application or the
    bridged leg answers. Then it gets `200` with the image answer, or `488` on a
    refusal or after 5 s;
  - a CANCEL of the held re-INVITE gets `487` and the call goes on;
  - an UPDATE with an offer meanwhile gets `500` with `Retry-After`.
- **Our T.38 offer** (the fax application asks for T.38): the re-INVITE offers audio
  and image; a refusal gives the application `AST_T38_REFUSED`.
  - If another re-INVITE is in flight, the offer goes as soon as that one completes.
  - If the peer offers T.38 at the same time, its offer is answered by the
    application.
- **The end of a fax**: the PBX offers the audio back (RFC 3264):
  - the image stream stays in the offer at port 0, or in an image-only session the
    audio takes its place;
  - later offers keep that line at port 0;
  - its answer moves T.38 to disabled (`AST_T38_TERMINATED`);
  - a `415`/`488`/`606` hangs the call up, as with `chan_sip`, since it cannot
    leave T.38.
- **A `491` to a T.38 or directmedia re-INVITE** (glare) is retried after the
  RFC 3261 §14.1 delay: 2.1-4 s when the PBX placed the call, else 0-2 s, at most
  three times in a row.
- **Answers decline what they do not take at port 0** (RFC 3264 §6, §8.2): an offered
  image stream without live T.38, or an audio stream offered at port 0.

Check `configs/sofia.conf.sample` and the current source before a production fax
deployment.

## CLI Reference

Peer and channel inspection:

```text
sip show peers
sip show peer <name>
sip show channels
sip show channel <call-id-prefix>
sip show channelstats
sip show inuse [all]
sip show settings
sip show users [like <regex>]
sip show user <name>
sip show domains
sip show subscriptions
sip show mwi
sip show tcp
sip show objects
sip show sched
```

`sip show users` lists the accounts that may place calls (`type=user` or `type=friend`) with their context, account
code and whether an ACL limits them; `sip show user <name>` shows what such an account brings to its calls. Neither
prints a secret, only whether one is set. `sip show domains` lists the local domains (`[Configured]` from `domain=`,
`[Automatic]` from `autodomain`). `sip show subscriptions` lists the BLF/presence watchers (account, address, Call-ID,
extension, last state, event/body, seconds left) and the MWI subscribers; `sip show mwi` the outbound MWI
subscriptions (`mwi_subscribe=`). `sip show tcp` lists the registrations held over TCP, TLS, WS or WSS, with the
address each device connects from. `sip show objects` counts what `chan_sofia` holds and lists each dialog with its
references and channel (a debugging aid); `sip show sched` what waits in its scheduler, by callback.

`sip show channel <call-id-prefix>` prints one channel in detail (peer, username,
From, Request-URI, state, direction, audio/video RTP, SRTP, hold, T.38 and
session-timer), matched by a Call-ID prefix. `sip show channelstats` prints a
per-channel audio RTP table (tx/rx packets, tx/rx loss, jitter).

### `sip show peer <name>`: concise summary and `detail`

`sip show peer <name>` prints a concise, friendly summary of the peer followed by
its registered contacts:

- **Summary** — SIP peer name, Registration state, Endpoint (`user@host:port` via
  transport), Context / source, Accountcode, Contact slots (used / allowed), Media
  (codecs, DTMF mode, NAT, directmedia), Calls (active / limit, ringing, on-hold),
  and Qualify status.
- **Contacts** — the full list of contacts under the peer, each with its State, TTL,
  Source and User-Agent.

`sip show peer <name> detail` adds the complete per-field dump — session timers,
identity headers, network & media, limits & features, fax / T.38, timers & RTP,
routing & dialplan, security & ACL, registration, and contacts — for when every
configured field needs to be inspected. The `detail` keyword tab-completes.

On-demand qualify and NOTIFY (`chan_sip` parity):

```text
sip qualify peer <name> [load]
sip notify <type> <peer> [<peer>...]
```

`sip qualify peer` sends an OPTIONS keep-alive to a peer immediately; the result is
asynchronous (watch `sip show peers` or the `PeerStatus` AMI event). `load` is
accepted for `chan_sip` compatibility (realtime peers load automatically).
Any final answer to the OPTIONS means the device is there (a `405`, `401` or `501` too);
only no answer, or the `408`/`503` the SIP stack reports for a timeout or a transport error,
makes the peer `UNREACHABLE`. A slower answer than `qualifytimeout` makes it `LAGGED`. A call
to an `UNREACHABLE` peer is refused at once with cause 20 (`CHANUNAVAIL`), as `chan_sip` does,
when the unanswered probe went to the peer's single live registration, after it last
registered, and the INVITE would go to that same address; a peer with push tokens, a fork to
several registrations and a `LAGGED` peer are never refused. A new `REGISTER` from an
unreachable peer, or from a new address, triggers an immediate qualify.
`sip notify` sends a named NOTIFY built from a `sip_notify.conf` section to one or
more peers — for example `sip notify check-sync 100` to reboot a phone. The section's
lines become SIP headers (`Event` and `Content` are special; a
`Subscription-State: terminated` is added when the type omits one); the file is
parsed exactly like `chan_sip` (`Content=>` lines join with CRLF, values are
semicolon-unescaped). Both reuse the AMI `SIPqualifypeer` / `SIPnotify` cores.

### SIP history (per-call diagnostic trace + analysis)

A compact, chronological per-call trace of SIP signalling (Tx/Rx of requests and
responses, dialog state, hangup) for after-the-fact debugging — `chan_sip` parity with
practical additions. Off by default (zero overhead); enable with `recordhistory=yes`
in `[general]` or at runtime:

```text
sip set history on                  ; record every call
sip set history on <match>          ; record only calls whose source or destination
                                    ;   contains the substring <match> (busy systems)
sip set history off
sip show history                    ; list the calls that have history (live + retained)
sip show history <call-id>          ; dump one call's history (Call-ID prefix)
sip show history <call-id> verbose  ; dump + an analysis block
sip history clear                   ; discard the retained completed-call histories
```

Each call keeps a bounded ring of events (sequence, a millisecond delta from call
start, and a first-line summary — never message bodies or `Authorization` headers).
When a call ends its history is snapshotted into a small global ring so it stays
inspectable **after hangup** (the main thing plain `chan_sip` history can't do).

The `verbose` form adds a deterministic analysis: **Outcome** (answered / failed /
not answered), **Reason** (the SIP reason phrase of the final pre-answer failure, or
the real hangup cause for an answered call), a **Timeline** (post-dial delay, ring,
talk time), the **negotiated codecs**, and **Warnings** — so a failed call reports,
for example, `488 not acceptable here — no common codec offered`. It reasons only over
recorded facts (no packet captures, no heuristics).

The **capture filter** (`sip set history on <match>`) matches a case-insensitive
substring against the call source (the `From` user / caller-id) and destination (the
`To` user and the Request-URI user), so on a high-traffic system you can record just
the calls for one number or account — e.g. `sip set history on 960800120`.

**Tab completion of peer names.** `sip show peer <TAB><TAB>` lists the
peers currently held in RAM; typing a prefix first narrows the list by
approximation (`sip show peer 2<TAB>` offers only the peers whose name
starts with `2`). This is `chan_sip` parity. Completion iterates the
peers container and matches the typed word case-insensitively by prefix,
snapshotting each `peer->name` under `peer->lock` so it is safe against a
concurrent `sip reload`. The same per-peer completion also drives
`sip set debug peer <name>` and `sip prune realtime peer <name>`.

Debug:

```text
sip set debug
sip set debug on
sip set debug off
sip set debug peer <name>
sip set debug ip <addr>
sip set debug sdp on
sip set debug sdp off
sip set debug fork on
sip set debug fork off
sip set debug capture <host:port>
sip set debug file <path>
```

`sip set debug sdp {on|off}` is a focused SDP/ICE negotiation tracer, off by
default and independent of the general debug. It dumps the generated offer SDP,
the WebRTC offer-gate decision, the incoming answer SDP, and the offerer
answer-apply path — showing the signalling of a WSS/TLS session **already
decrypted**, which a packet capture on the wire cannot. It is the primary tool
for diagnosing an inbound WebRTC call where GABPBX is the SDP offerer.

Every `Sofia: …` debug line carries a `[from-user|to-user|callid]` transaction
tag, so each log line is attributable to a specific SIP transaction when several
calls are in flight.

### Live SIP capture and low-level tracers

Beyond `sip set debug sdp`, `chan_sofia` can stream a **decrypted** copy of
every SIP message it sends or receives — over any transport (`udp`/`tcp`/`tls`/
`ws`/`wss`), SDP included — to an external capture server, and adds two focused
low-level tracers. All are off by default.

**Decrypted SIP capture (HEP / file).** Point `chan_sofia` at a Homer /
sipcapture (HEP) collector, or at a plain file, in `[general]`:

```ini
[general]
sip_capture_address = 127.0.0.1:9060                 ; stream every SIP message as HEP
sip_capture_file    = /var/log/gabpbx/sip-trace.txt  ; or write the same to a file
```

The stream carries the messages already decrypted, so a TLS/WSS session that a
wire capture cannot read is visible in full; read the HEP stream with a
HEP-capable viewer, e.g. `sngrep -H udp:127.0.0.1:9060`. Both can also be set
at runtime:

```text
sip set debug capture <host:port>   ; start / redirect the HEP stream
sip set debug file <path>           ; write decrypted SIP to a file
```

**Low-level tracers** (default off):

```text
rtp set debug ice        ; ICE connectivity-check / candidate / DTLS trace (WebRTC media)
sip set debug fork on     ; parallel-fork per-leg lifecycle trace
sip set debug fork off
sip set debug dtmf on     ; log each received DTMF digit
sip set debug dtmf off
```

`rtp set debug ice` traces ICE connectivity checks and DTLS setup, and
`sip set debug fork` traces the per-leg lifecycle when an outbound INVITE is
forked to several contacts.

`sip set debug dtmf on` logs a `NOTICE` line for every DTMF digit `chan_sofia`
receives on a call — whether it arrives as RFC 2833 / `telephone-event`, in a SIP
`INFO`, or inband — to the CLI and the messages log, the way `chan_sip` did. It is
off by default and is a handy way to confirm IVR keypresses and feature-code entry
without a packet capture:

```text
NOTICE ... sofia_read: Sofia: DTMF '5' received via RFC2833 on SIP/phone100-00000012
```

Reload:

```text
sip reload
```

`sip reload` is a `chan_sip`-parity alias that re-reads
`/etc/gabpbx/sofia.conf` and applies changes to peers, trunks and
`[general]` settings without restarting GABPBX. It is equivalent to
`module reload chan_sofia.so` and to the `reload` hook in the module
registry. Active SIP dialogs and RTP streams are not paused.

The reload is **executed on the Sofia-SIP NUA event thread itself**
(`sofia_thread`) via the same `sofia_dispatch_to_root_thread` IPC that
`SIPqualifypeer` and `SIPnotify` use. Because the single consumer of
`sofia_cfg`, the peers container and per-peer state is now blocked
inside the reload worker for the duration of the critical section,
there is no concurrent reader and no need for a global config lock.
The previous "run on the caller's thread" model carried real
use-after-free races on `sofia_cfg.localha` / `sofia_cfg.contact_ha`
and `peer->chanvars` under concurrent SIP traffic; those races are
eliminated by the dispatch model.

Reload behaviour:

- **Serialised against itself**: a module-level mutex
  (`sofia_reload_lock`) makes a second concurrent reload return
  `another reload is in progress` instead of racing with the first.
- **Bounded by a 30-second timeout**: if `sofia_thread` is busy with a
  long-running handler the reload waits up to 30 seconds and then
  returns `reload timed out after 30000 ms (sofia_thread busy)`. The
  worker still completes its work safely on the next idle window
  (refcounted request struct, no use-after-free on the timed-out
  caller).
- **Listener-config changes are refused**, not silently accepted. The
  following fields are baked into the SIP listener at module load and
  cannot be changed by a reload:

  ```text
  bindaddr, bindport, tlsbindaddr, tlsbindport, tlscertfile,
  wsbindaddr, wsbindport, wssbindaddr, wssbindport, timert1, timerb
  ```

  Editing any of these and running `sip reload` returns
  `listener config changed (<key1>,<key2>,...) — `systemctl restart
  gabpbx` required` and leaves the live `sofia_cfg` and the running
  NUA listener untouched. Apply listener changes by editing the file
  and running `systemctl restart gabpbx`.
- **Mark-and-sweep removes peers no longer in `sofia.conf`**. Every
  peer is marked at reload start; surviving peers are unmarked as
  they are re-parsed; remaining marked (non-realtime) peers are
  unlinked from the directory and their dialplan hint extension is
  removed. Realtime peers are exempt because their lifecycle is
  per-lookup, driven by `sofia_find_peer_realtime`, independent of
  `sofia.conf`. A removed peer produces `Sofia: peer '<name>' removed
  by reload sweep (no longer present in sofia.conf)` at `LOG_NOTICE`
  level so the operator sees what was dropped.

`module reload chan_sofia.so` routes through the same code path and
surfaces the same errors to `LOG_WARNING` (so they are visible in
`/var/log/gabpbx/messages`) and to the module manager's return code
(non-zero on failure, which AMI `ModuleLoad` propagates back to the
caller).

Memory hygiene on reload:

- **Swept peer with `host=hostname.dom`**: the sweep callback calls
  `ast_dnsmgr_release` and drops the peer ao2 ref that
  `sofia_dnsmgr_setup_peer` bumped for callback safety, so the
  destructor can actually run when `ao2_unlink` drops the container's
  ref. Without that handshake the peer + its `ast_dnsmgr_entry` would
  leak permanently on every swept dynamic-DNS peer.
- **Existing peer with `permit=` / `deny=` / `contactpermit` /
  `contactdeny` / `directmediapermit` / `directmediadeny`**: the
  reset-and-repopulate window frees `peer->ha`, `peer->contactha` and
  `peer->directmediaha` before the parser re-appends rules. Without
  the reset, the ACL chains grew linearly with the reload count and
  `ast_apply_ha` slowed accordingly.
- **Existing peer with `subscribecontext` + `regexten`**: the reset
  window removes the old dialplan hint extension via
  `ast_context_remove_extension` before the new values are written,
  so `sofia_create_peer_hint` writes a fresh entry without risking
  duplicates. `core show hints` shows exactly one hint per
  reload-stable peer regardless of reload count.
- **Global `domain_list`**: the worker drains it at the top of
  `sofia_apply_config` so removing a `domain=` line from `sofia.conf`
  and reloading actually removes the entry — a stale entry would
  otherwise be a security regression (deleted domain still accepted
  as local for inbound INVITE / SUBSCRIBE).
- **`register =>` lines in `[general]`**: parsed via find-or-alloc so
  re-parsing the same `register =>` user on every reload reuses the
  existing peer struct instead of stacking duplicate structs under
  the same name in the peers container (which has `hash_fn=NULL` and
  does not natively refuse duplicates by name).
- **Existing peer with `mailbox=`**: the reset-and-repopulate window
  drains `peer->mailboxes` (synchronous unsubscribe of each
  `ast_event_subscribe` handle, then free the struct) before the
  parser re-populates it. Without this drain, `sofia_peer_parse_
  mailboxes` would AST_LIST_INSERT_TAIL fresh mailbox structs on top
  of the existing ones every reload, leaking memory and event
  subscriptions per cycle.
- **Swept peer with active outbound REGISTER (`peer->nh`) or pending
  qualify OPTIONS (`peer->qualify_nh`)**: the sweep callback destroys
  both nua_handles synchronously before `ao2_unlink`. The sweep
  callback runs on `sofia_thread` (invoked by the reload worker which
  is itself dispatched there), so `nua_handle_destroy`'s same-thread-
  as-create constraint is satisfied without a dispatch. The peer
  destructor carries defensive dispatch branches for both handles to
  catch orphan paths (e.g. realtime cache rebuild via `sip prune
  realtime peer <name>` while a register/qualify is in flight).
- **`nh->hmagic` use-after-free protection**: every peer-bound
  `nua_handle_destroy` is preceded by `nua_handle_bind(nh, NULL)`.
  Sofia-sip's `nua_handle_bind` is synchronous and thread-safe (it
  just updates a field in the handle struct), and detaches the
  backpointer from the peer immediately. Without this, the destructor
  path — which dispatches the destroy into `sofia_thread`
  asynchronously — would leave a real UAF window: the destructor
  finishes, the peer struct is freed, and only THEN does the
  dispatched destroy execute. Between those two moments sofia-sip
  could deliver an inbound event (REGISTER response, OPTIONS qualify
  response, MWI NOTIFY ack, ...) into `sofia_event_callback` for the
  still-alive handle, and the callback would dereference
  `nh->hmagic`, which still points at the now-freed peer. By
  clearing `hmagic` before the dispatch, any event arriving in the
  window reads `NULL` and is handled by the existing `if (hmagic)`
  gates in `sofia_event_callback`. The sweep path is already race-
  free (synchronous destroy on `sofia_thread`), but the bind-NULL
  idiom is applied there too as belt-and-braces.
- **Realtime peer cache (`sippeers` family)**: `sofia_find_peer` now
  holds `ao2_lock(peers)` across the cache iteration AND the realtime
  fallback (`sofia_find_peer_realtime`), so two concurrent cache-miss
  lookups for the same name cannot both build and link duplicate
  peers. The lock is held through the realtime DB query (which is
  brief for the typical sippeers schema); cache hits do not invoke
  the realtime path so concurrency on hot peers is unaffected. The
  alternative (optimistic build outside the lock + post-lock
  duplicate check) was rejected: by the time the duplicate check
  runs, the loser thread has already registered a dialplan hint, an
  `ast_dnsmgr_entry` with a peer ao2 ref-bump, and possibly appended
  a `dynamic_exclude_static` entry to `sofia_cfg.contact_ha` — none
  of which can be cleanly unwound.

The `sipregs` overlay (when `extconfig.conf` wires a separate
`sipregs` family) must carry ONLY registration-state columns
(`ipaddr`, `port`, `regseconds`, `fullcontact`, ...). Never
`permit/deny`, never `contactpermit/contactdeny`, never `directmedia-
permit/directmediadeny`, never `setvar=`, never `header=`. Those
columns belong in `sippeers` exclusively. The second
`sofia_apply_peer_variables` call (sipregs overlay) APPENDS those
particular fields onto chains already populated by the sippeers
parse, so putting them in sipregs leaks across cache rebuilds.
Schema-design responsibility; not enforced in code.

A `host=dynamic` realtime peer built from a row that stores a registration
(`ipaddr`, `port`, `regseconds` = the registration instant) is called at that
address only while the registration can still be current (`regseconds` +
`maxexpiry` + 10 s). When that window passes without a new REGISTER, the
expiry sweep unregisters it (`PeerStatus: Unregistered`, cause `Expired`), and
a call to it is refused with cause 20 if its `qualify` went unanswered at that
address.

On a 1000-reload stress test on an idle PBX the resident set size
grows by ~312 bytes per reload, a constant attributable to gabpbx-core
`ast_config_load` metadata churn and not to the chan_sofia per-reload
paths. A 200-reload stress test exercising `register =>` + a peer
with `regexten` + `subscribecontext` + `permit/deny` ends with
exactly one hint entry, exactly one register-line peer struct, and
exactly two ACL rules on the test peer.

Realtime cache:

```text
sip prune realtime peer <name>
sip prune realtime peer all
sip prune realtime peer like <pattern>
sip prune realtime all
```

Blacklist:

```text
sip show blacklist
sip blacklist search <IP>
sip blacklist delete <IP>
sip blacklist clear
```

## AMI Actions

`chan_sofia` registers these `chan_sip` compatible AMI actions:

```text
SIPpeers
SIPshowpeer
SIPqualifypeer
SIPshowregistry
SIPnotify
```

Action summary:

- `SIPpeers` lists configured peers and reports `PeerEntry` events.
- `SIPshowpeer` reports detailed peer state.
- `SIPqualifypeer` triggers an immediate qualify probe.
- `SIPshowregistry` lists outbound registration peers.
- `SIPnotify` sends NOTIFY to a peer/contact.

## AMI Events

Events emitted by current `chan_sofia` paths include:

```text
PeerStatus
Registry
Hold
Transfer
ReferProgress
TransferRejected
AuthFailure
SubscribeRejected
LockUserAgentReject
RegisterIntervalRejected
RegextenOnQualifyTransition
DnsManagerUpdate
HintCreated
SourceCheck
RegisterNoSecret
RegisterNewAddress
SessionTimerRefresh
T38FaxNegotiation
```

`LockUserAgentReject` carries `Peer`, `MatchPolicy` (`strict-anchor` or
`prefix-list`), `LockedUserAgent`, `Prefixes`, `AttemptedUserAgent`,
`RemoteAddr`, and `ChannelType`. The empty `Prefixes` field signals
strict-anchor mode; a non-empty value reproduces the configured allowlist.

`SourceCheck` carries `Peer`, `Method`, `Address`, `Transport`, `Verdict`
(`other account`, `foreign` or `unknown`), `Owner`, `Action` and `UserAgent`: a
request that was refused, answered `503`, or given to the account whose
address it comes from (see "Who enters without a password"). `RegisterNoSecret`
(`Peer`, `Address`, `Action`) is the REGISTER of a `host=dynamic` account that
has no secret, refused; once an hour per account. `RegisterNewAddress` (`Peer`,
`Address`, `KnownAddress`, `LiveBindings`, `UserAgent`) is a REGISTER that
passed its authentication from an address none of the account's live
registrations has. Each kind is limited to a burst of 30 and then one a second.
The `InsecureInviteBypass` event no longer exists: `insecure=invite` decides
nothing.

Use AMI events for monitoring registration, transfer behavior, authentication
failures, call limits, DNS changes and session timer refreshes.

### Registration events, per device

Every state-change `PeerStatus` names the device it is about: `RegContact` (the
full Contact URI) and `InstanceId` (the phone's RFC 5626 `+sip.instance`, empty
when the phone sends none). A call ringing on several devices of one account is
still one event, with no device.

- `PeerStatus: Registered` is emitted on every 200 OK to a REGISTER, refreshes
  included. Its `Expire` is the **granted** TTL, the same value as the 200 OK
  `Expires` (the primary Contact's `;expires=` parameter, else the `Expires`
  header, capped at `maxexpiry`; 0 only when every Contact de-registers). A
  consumer that expires an account `Expire` + a grace after its last `Registered`
  can rely on it: a SIP.js phone that sends `Expires: 360` with `;expires=3600`
  is granted 3600 and the event now says 3600.
- `PeerStatus: RegisterExpired` says one binding is gone while the account keeps
  others (`Cause: Expired`, from the active expiry sweep, `ContactsRemaining` ≥ 1),
  or that a binding's ws/wss/tcp/tls socket closed (`Cause: Flow closed`, where
  `ContactsRemaining` may be 0). The binding is removed the instant its flow
  closes; the account-level `Unregistered` on a flow close stays gated by
  `flowclose_emit_unregister` (default `no`), so a browser reload does not flap
  the BLF or the regexten, while a consumer keeping one entry per device can
  drop the device at once.
- `PeerStatus: Unregistered` means no binding is left. `Cause` is `Unregister`
  (explicit), `Expired` (the last binding lapsed), `Wildcard`, `CLI`, or
  `Flow closed` (only with `flowclose_emit_unregister=yes`).

## Dialplan Applications

`chan_sofia` registers SIP-compatible applications:

```text
SIPDtmfMode
SIPAddHeader
SIPRemoveHeader
```

These preserve the common dialplan integration points used by existing SIP
deployments.

## Dialplan Functions

Registered SIP-compatible functions:

```text
SIP_HEADER()
CHECKSIPDOMAIN()
SIPPEER()
SIPCHANINFO()
CHANNEL()      (the SIP items)
```

These functions keep existing SIP dialplans compatible with `chan_sofia`. As every function here, their arguments
are separated with `|`.

- `SIP_HEADER(<name>[|<n>])`: any header of the INVITE that started an inbound call (up to 64, as `chan_sip`), by its
  full name; the n-th occurrence of a repeated one.
- `CHANNEL(<item>)` on a SIP channel: `peerip`, `recvip` (on an inbound call the address its INVITE came from; on an
  outbound one the address the call was sent to), `from` (the From URI of an inbound call), `uri` (the far end's
  Contact without parameters), `useragent`, `peername`, `t38passthrough`, `rtpdest[|audio|video|text]`,
  `rtpsource[|...]`, `rtpqos[|<stream>[|<field>]]` (one RTCP statistic such as `rxjitter`, `rtt`, `local_ssrc`, or
  all of them in one line), `secure_signaling` (`1` over TLS or WSS) and `secure_media` (`1` with SRTP).
  `SIPCHANINFO()` answers the first seven the same way.
- `SIPPEER(<peer>[,<item>])`: `ip` (default), `port`, `status`, `useragent`, `fullcontact`, `expire`, `context`,
  `callerid_name`, `callerid_num`, `callgroup`, `pickupgroup`, `codecs`, `codec[n]`, `encryption`, `srtpcipher`,
  `dynamic`, `curcalls`, `limit`, `busylevel`, `busy_on_active`, `maxforwards`, `language`, `mailbox`,
  `regexten`, `accountcode`, `chanvar[name]`, `max_contacts`, `qualifyfreq`, `qualifytimeout`, `lastms`,
  `fromuser`, `fromdomain`, `forceddiversion`, `message_context`.
- `CHECKSIPDOMAIN(<domain>)`: the domain if it is local (`domain=`, `autodomain`), else empty.

## Operational Recipes

Switch from `chan_sip` to `chan_sofia`:

```text
1. Disable chan_sip.so in modules.conf.
2. Enable chan_sofia.so in modules.conf.
3. Move or create peer configuration in sofia.conf or realtime sippeers.
4. Restart GABPBX.
5. Verify with sip show settings and sip show peers.
6. Place test calls and verify RTP in both directions.
```

Debug a peer:

```text
*CLI> sip set debug peer phone100
*CLI> sip show peer phone100
*CLI> sip show channels
```

Debug an IP:

```text
*CLI> sip set debug ip 203.0.113.20
```

Clear a stale realtime peer:

```text
*CLI> sip prune realtime peer phone100
```

Remove a test IP from blacklist:

```text
*CLI> sip blacklist delete 127.0.0.1
```

### Reading the log: the `[caller|called]` prefix

The main GABPBX log (`/var/log/gabpbx/messages` and the CLI console) prefixes
each line with **`[caller|called]`** — the CDR caller-source and dialed
destination — so you can follow who is calling whom without correlating channel
names by hand. With `core set verbose 5` a call reads cleanly top to bottom:

```text
NOTICE  chan_sofia.c: Sofia REGISTER OK: user='alice' ip=203.0.113.10:5060 useragent='Example SIP Phone'
VERBOSE [alice|1000] Executing [1000@internal:1] Dial("SIP/alice-00000003", "SIP/1000") in new stack
VERBOSE [alice|1000] Called SIP/1000
VERBOSE [alice|1000] SIP/1000-00000004 answered SIP/alice-00000003
VERBOSE [alice|1000] Spawn extension (internal, 1000, 1) exited non-zero on 'SIP/alice-00000003'
```

The same `[caller|called]` prefix appears on Goto/Spawn/DTMF and application log
lines, which makes grepping a busy log for one caller or one destination trivial.

## Troubleshooting

Module does not load:

- Check that `chan_sip.so` is not loaded.
- Check Sofia-SIP library paths.
- Run `ldconfig`.
- Check `module show like sofia`.

Peer cannot register:

- Check `realm`, `secret`, `defaultuser` and username.
- Check digest algorithm support.
- Check blacklist state.
- Check source IP ACLs.
- Check Contact ACLs.
- Check User-Agent lock state.

No audio:

- Check `nat=force_rport,comedia`.
- Check `externaddr` and `localnet`.
- Check codec negotiation with `sip set debug`.
- Check RTP firewall/NAT.
- Disable direct media while troubleshooting.
- Verify both legs negotiated compatible codecs or that transcoding is
  available.

Transfers fail:

- Check `allowtransfer`.
- Check REFER signaling.
- Check bridge state.
- Check AMI `TransferRejected` and `ReferProgress`.

SRTP fails:

- Check `res_srtp.so`.
- Check `encryption`.
- Check crypto suite/cipher.
- Verify endpoint supports the offered crypto attributes.

## Known Staged Areas And Roadmap

The current driver is already broad, but the project keeps a clear distinction
between completed runtime behavior and compatibility fields that are parsed,
stored or displayed for migration.

Areas to continue:

- Presence and dialog event packages.
- Runtime `subscribecontext` dispatch for general SUBSCRIBE routing.
- Unsolicited MWI NOTIFY if required by deployments.
- Full outbound hold re-INVITE generation.
- Dynamic outbound Allow header from `disallowed_methods`.
- Compact SIP header emission if Sofia-SIP exposes a safe native control.
- `autoframing` ptime/framesize behavior.
- Exact `progressinband=no` state-machine parity.
- Peer cache eviction behavior for `rtcachefriends=no` and `rtautoclear`.
- Per-peer dynamic T1 from qualify RTT.
- Text RTP QoS behavior.
- Video direct-media after audio paths remain stable.
- Fax/T.38 completion where staged behavior remains.

## Quick Peer Template

```ini
[phone100]
type=peer
host=dynamic
defaultuser=phone100
secret=change-this-secret
context=internal
transport=udp
disallow=all
allow=opus
allow=alaw
allow=ulaw
dtmfmode=auto
nat=force_rport,comedia
directmedia=no
qualify=yes
qualifyfreq=60
qualifytimeout=3
maxcontacts=3
call-limit=3
allowtransfer=yes
allowsubscribe=yes
encryption=no
```

## Production Checklist

- Use strong secrets.
- Disable guest calls unless required.
- Set correct `externaddr` and `localnet`.
- Use `nat=force_rport,comedia` for NATed phones.
- Keep `directmedia=no` until RTP paths are proven.
- Configure call limits for trunks and shared accounts.
- Disable transfers on untrusted trunks.
- Enable TLS/SRTP only after certificates and endpoint support are verified.
- Monitor AMI security and registration events.
- Use `sip show peer` to confirm registrations, contacts, codecs, NAT and call
  counters.
- Restart GABPBX after changing active SIP channel driver.
