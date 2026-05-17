# chan_sofia

`chan_sofia` is the Sofia-SIP based SIP channel driver for GABPBX. It is the
modern SIP implementation in the project and is designed to replace `chan_sip`
while preserving the public compatibility surface that existing systems depend
on.

The driver uses the Sofia-SIP NUA API for SIP stack handling and integrates
that stack with the GABPBX channel, RTP, realtime, AMI, CLI, dialplan function,
SRTP and bridging layers.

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

## Source Map

Important files:

```text
channels/chan_sofia.c
channels/sofia/sdp_crypto.c
channels/sofia/srtp.c
channels/sofia/include/sdp_crypto.h
channels/sofia/include/srtp.h
configs/sofia.conf.sample
doc/realtime_sippeers.txt
doc/realtime_sipregs.txt
configs/res_pgsql.conf.sample
```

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

In the internal source layout, Sofia-SIP is kept beside GABPBX:

```text
/home/sources/voip/futurepbx/sofia-sip
```

From the GABPBX tree, that is normally:

```text
../sofia-sip
```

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
srvlookup=yes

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

Some older comments or examples may refer to `SOFIA/...`; for the drop-in
driver interface, prefer the public `SIP/...` technology.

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
Dialplan funcs:    SIPPEER, SIPCHANINFO, SIP_HEADER, CHECKSIPDOMAIN
```

Migration rule:

```text
Existing dialplan and monitoring should keep working when it depends on the
public SIP names, but behavior should be verified in staging before production.
```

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

Primary implemented call flows:

- Dynamic endpoint registration.
- Inbound calls from peers.
- Outbound calls to peers and trunks.
- Direct media decisions.
- RTP setup and codec negotiation.
- SIP REFER based transfers.
- Qualify probes.
- MWI SUBSCRIBE handling.
- Outbound registration to upstream registrars.

## Transport Support

Supported transports on the listener side:

```text
udp
tcp
tls
ws
wss
```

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

### TCP And TLS Listener Configuration

`chan_sofia` uses Sofia-SIP transport binding directly:

- `bindaddr` and `bindport` build the primary `sip:` listener.
- Sofia-SIP opens SIP UDP and SIP TCP on that `sip:` listener.
- `tlsbindaddr` and `tlsbindport` build the separate `sips:` TLS listener.
- `tlscertfile` points to a directory, not a single certificate file.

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

The current WS/WSS implementation is SIP signaling oriented. Full WebRTC media
with DTLS-SRTP, ICE and BUNDLE is roadmap work.

For browser-facing deployments, put `chan_sofia` behind a reverse proxy that
enforces:

- TLS policy
- Origin allowlist
- WebSocket subprotocol policy
- Public HTTPS/WSS entrypoint

## Registration

`chan_sofia` supports dynamic peer registration with multi-contact storage.

Core options:

```ini
host=dynamic
max_contacts=6
minexpiry=60
maxexpiry=3600
defaultexpiry=120
```

Behavior:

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

Outbound registration is also supported through register-style peers. Related
retry controls:

```ini
registertimeout=20
registerattempts=0
```

`registertimeout` is the application-level retry interval for outbound
registration. It is not the same as a SIP transaction timeout.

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
- nonce-count replay protection
- `alwaysauthreject` to avoid username enumeration
- AMI `AuthFailure` event on authentication failure paths

Relevant options:

```ini
realm=gabpbx
alwaysauthreject=yes
nonce_ttl_seconds=3600
force_invite_auth=no
```

Security defaults should favor not revealing whether an account exists.

### Lock User-Agent (Per-Peer Hardening)

`chan_sofia` carries `chan_sip`'s `lockuseragent` flag and adds an optional
prefix-list mode that addresses the cases the strict anchor cannot serve.

Two operating modes, selected by whether `lockuseragent_prefixes` is empty:

| `lockuseragent` | `lockuseragent_prefixes` | Behaviour                                                                                                                                                          |
| :-------------- | :----------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `no` (default)  | any value                | No gate. Default.                                                                                                                                                  |
| `yes`           | empty                    | Strict-anchor mode (`chan_sip` parity). First successful REGISTER captures the `User-Agent:` header; subsequent REGISTERs with a different UA are silently rejected. |
| `yes`           | non-empty                | Prefix-list mode. Capture is bypassed. A REGISTER passes when its `User-Agent:` header starts (case-insensitive) with ANY listed prefix.                            |

Configuration:

```ini
[peer-with-two-devices]
type=peer
host=dynamic
secret=...
lockuseragent=yes
lockuseragent_prefixes=Yealink SIP-T,Grandstream GRP,MicroSIP/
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

- Default table size: 1024 entries.
- Default lock threshold: 5 failures.
- Data structure: `ao2_container`.
- Locked IPs are silently dropped.
- No SIP error response is sent to locked IPs.

CLI:

```text
*CLI> sip show blacklist
*CLI> sip blacklist search <IP>
*CLI> sip blacklist delete <IP>
*CLI> sip blacklist clear
```

The silent-drop behavior is intentional and matches the desired security
posture: once an address is locked, the PBX should look dead to that source.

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
  uses the dialled number as the From-user. Without this fallback the
  default-deny `alwaysauthreject` path emits a 401 the trunk cannot answer.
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
- `trustrpid=yes` trusts inbound PAI/RPID from trusted peers.
- `usereqphone=yes` can append `;user=phone` for numeric SIP users.

Use `trustrpid=yes` only for trusted upstream systems or SBCs.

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

## Call Limits

Options:

```ini
callcounter=no
call-limit=0
busylevel=0
busy_on_active=no
```

Behavior:

- Active, ringing and on-hold counters are tracked.
- `call-limit` enforces a hard cap.
- `busylevel` can create a softer busy threshold.
- `busy_on_active` rejects new calls when the account is already active.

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

- Message-summary MWI SUBSCRIBE is handled.
- `allowsubscribe=no` rejects SUBSCRIBE by policy.
- `subscribecontext` is parsed, stored and displayed for compatibility.
- Full general SUBSCRIBE-to-dialplan dispatch is roadmap work.

AMI:

- `SubscribeRejected`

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

Operational status should be checked against `configs/sofia.conf.sample` and
current source before a production fax deployment. T.38/Fax support is an area
with staged behavior and continuing work.

## CLI Reference

Peer and channel inspection:

```text
sip show peers
sip show peer <name>
sip show channels
sip show inuse [all]
sip show settings
```

Debug:

```text
sip set debug
sip set debug on
sip set debug off
sip set debug peer <name>
sip set debug ip <addr>
```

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
InsecureInviteBypass
SessionTimerRefresh
T38FaxNegotiation
```

`LockUserAgentReject` carries `Peer`, `MatchPolicy` (`strict-anchor` or
`prefix-list`), `LockedUserAgent`, `Prefixes`, `AttemptedUserAgent`,
`RemoteAddr`, and `ChannelType`. The empty `Prefixes` field signals
strict-anchor mode; a non-empty value reproduces the configured allowlist.

`InsecureInviteBypass` carries `Peer`, `RemoteAddr`, and `ChannelType` and is
the auditable surface for the `insecure=invite` auth-bypass path used by
IP-validated SBC trunks and PSTN-DDI peers. The companion per-call verbose
trace (`Sofia: INVITE auth bypassed per insecure=invite for peer '<name>'
from <addr>`) is gated behind `sip set debug` so production runs silent;
surface it on demand with `sip set debug on`, scope to a peer with `sip set
debug peer <name>`, or to a source IP with `sip set debug ip <addr>`. The
companion `LOG_NOTICE` for the rare `force_invite_auth=yes` override case
(where global auth policy overrules a per-peer `insecure=invite`) is left at
default log level — that's a security-relevant configuration transition that
operators should see without enabling debug.

Use AMI events for monitoring registration, transfer behavior, authentication
failures, call limits, DNS changes and session timer refreshes.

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
```

These functions keep existing SIP dialplans compatible with `chan_sofia`.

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

- Full WebRTC media: DTLS-SRTP, ICE, BUNDLE and RTCP-MUX.
- Presence and dialog event packages.
- Runtime `subscribecontext` dispatch for general SUBSCRIBE routing.
- Unsolicited MWI NOTIFY if required by deployments.
- Full outbound hold re-INVITE generation.
- Dynamic outbound Allow header from `disallowed_methods`.
- Compact SIP header emission if Sofia-SIP exposes a safe native control.
- 3xx redirect behavior for `promiscredir`.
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
