# chan_sofia Feature Catalogue

This page lists every `chan_sofia` capability one by one. Each entry names what
it does and where it lives in the tree, so the source stays authoritative. The
companion deep dive is **[[Chan-Sofia]]**; WebRTC has its own page
(**[[WebRTC]]**); the security posture is **[[Security]]**.

`chan_sofia` registers the `SIP` channel type and the `sippeers` realtime
family, so it is mutually exclusive with `chan_sip` — load one or the other.

## SIP signaling

### Inbound REGISTER / SIP registrar
Phones and softphones register their location so the PBX knows where to send
their calls, with credential checks, per-peer source ACLs, and unknown-peer
rejection. `sofia_process_register()` in `channels/chan_sofia.c`; per-peer
ACL and unknown-peer challenge in the same path.

### REGISTER expiry bounds (423 / Min-Expires)
Minimum and maximum registration lifetimes are enforced; a too-short refresh
gets a `423 Interval Too Brief` with `Min-Expires`, which blunts
registration-flood abuse. `sofia_check_register_expiry()` in
`channels/chan_sofia.c`.

### Contact binding registry + binding query
Each phone's reachable Contact is stored under `peer->lock`, and a Contact-less
REGISTER is answered as a pure "where am I registered?" query without changing
state. `sofia_update_peer_contacts()` and `sofia_respond_register_query()` in
`channels/chan_sofia.c`.

### Per-Contact binding lifecycle (RFC 3261 §10.3)
Each `Contact` in a REGISTER binds, refreshes and de-registers independently: a
binding honors its own `;expires` parameter, a per-Contact `;expires=0` removes
just that one binding (while a full `Expires: 0` de-register clears them all), and
the `200 OK` enumerates each surviving binding with its own granted expiry rather
than one peer-wide value. `sip show peer <name> detail` reflects each binding's
live state (AVAILABLE / EXPIRED / IN-CALL). Per-Contact `;expires=0` handling at
`sofia_update_peer_contacts()` in `channels/chan_sofia.c`; per-binding granted expires in the `200 OK` in
`sofia_process_register()`.

### Expired-binding no-route guard
A call to a dynamic peer whose bindings have **all** expired — no re-REGISTER
before the granted Contact expiry — returns `CHANUNAVAIL` instead of routing to a
stale binding or the peer aggregate address, so it never half-connects to a
device that is no longer reachable (RFC 3261 §10.3). The tri-state contact
selector distinguishes "no contacts" from "all expired". Guard at
`sofia_request_call()` in `channels/chan_sofia.c`.

### Connection-oriented binding flow-close (RFC 5626)
A connection-oriented binding (WSS / WS / TLS / TCP) is dropped promptly when its
underlying connection closes, instead of lingering until the SIP registration
expires — so a WebSocket browser client that reconnects often (e.g. a page
refresh) never leaves stale bindings behind. The registrar's connection watch
detects the close and removes the binding, always correcting internal routing
state. The per-peer / `[general]` option `flowclose_emit_unregister` (default
`no`) controls whether the *external* unregister side-effects — AMI `PeerStatus`,
BLF / hint device-state, and `regexten` cleanup — fire on a flow close; the
default keeps it silent so a browser refresh does not flap the BLF lamp, while
`yes` emits an explicit unregister event/state update on each flow close. The
binding is removed (and routing corrected) regardless of the option.
`nua_i_media_error` flow-close handler at `sofia_event_callback()` in `channels/chan_sofia.c`; option
parsed in `sofia_config_peer` / `[general]`.

### Outbound REGISTER (trunk registration)
`register =>` lines register the PBX to upstream providers so inbound carrier
calls reach you, with scheduled re-registration. `sofia_do_register()` issuing
`nua_register` at `sofia_do_register()` in `channels/chan_sofia.c`.

### Outbound-REGISTER response handling
A provider's answer (success, expiry, learned GRUU / Service-Route / Path /
outbound state) is consumed and surfaced as an AMI `Registry` event.
`nua_r_register` case at `sofia_event_callback()` in `channels/chan_sofia.c`.

### Qualify / OPTIONS keepalive
The PBX periodically pings registered phones with SIP OPTIONS to confirm
reachability and measure round-trip time, marking dead peers unreachable.
`sofia_qualify_peer()` in `channels/chan_sofia.c`; periodic driver and
on-demand async probe in the same area.

### RTP keepalive
Optional tiny periodic media packets keep NAT/firewall pinholes open during a
call or on hold. `ast_rtp_instance_set_keepalive()` driven by
`peer->rtpkeepalive` at `sofia_rtp_init()` in `channels/chan_sofia.c`.

### INVITE handling (inbound + outbound)
The call-setup engine: incoming calls into the dialplan, outgoing calls to
peers and trunks. `sofia_process_invite()` and `sofia_process_reinvite()`,
dispatched from `nua_i_invite` at `sofia_event_callback()` in `channels/chan_sofia.c`.

### INVITE digest authentication
Incoming calls can be challenged for a password so only authenticated users
place calls, with toll-fraud guards for unknown and guest callers.
`sofia_verify_digest_auth()`; a caller that is not an account (or whose address the account's ACL
refuses) gets the same `401`/`403` as a wrong password (`sofia_reject_as_unknown`), always: no guest
call is admitted.

### Digest algorithms — MD5 + SHA-256 (RFC 7616)
Passwords are verified with classic MD5 or the stronger SHA-256, selectable per
deployment, with anti-downgrade so the server accepts only an algorithm it
offered. `SOFIA_DIGEST_MD5/SHA256` and `sofia_auth_offered()` in `channels/chan_sofia.c`;
the `auth_algorithms` values (`SOFIA_AUTH_ALG_*`) in
`channels/sofia/include/chan_sofia_internal.h`.

### Cryptographic nonce + TTL/stale handling
Each challenge carries a fresh nonce the PBX verifies without keeping state: a
timestamp and 128 random bits from `/dev/urandom`, sealed with an HMAC-SHA256
under a secret drawn at every load, and bound to the realm, the method and the
address it was given to (never to the account name, so a replayed nonce does
not tell which accounts exist). An expired nonce, or one brought from another
address, is re-challenged with `stale=true` rather than rejected (RFC 7616
§3.3), and a nonce is good once: with `qop` its count must grow, without `qop`
the next request that brings it is challenged again. Lifetime
`nonce_ttl_seconds`. `sofia_make_auth_nonce()` and `sofia_validate_auth_nonce()`
in `channels/chan_sofia.c`.

### WWW-Authenticate challenge per policy
The PBX advertises exactly the algorithms the operator enabled (MD5 first for
legacy phones, SHA-256, or both). `sofia_emit_auth_challenge()` in
`channels/chan_sofia.c`.

### 100rel / PRACK (RFC 3262)
Reliable provisional responses, so "ringing" and other early call-progress
messages are acknowledged and never lost on a lossy link. Outbound gating in
`sofia_process_invite()` and inbound `sofia_process_prack()`, both in `channels/chan_sofia.c`;
per-peer `rel100`.

### UPDATE (RFC 3311)
In-dialog media renegotiation — hold, codec swap, session-timer refresh —
without disrupting the dialog. `sofia_process_update()` at
`sofia_event_callback()` in `channels/chan_sofia.c`.

### Session timers (RFC 4028)
Long calls are periodically refreshed so a crashed phone or dropped network
cannot leave a zombie call billing forever; per-trunk
originate/accept/refuse. `sofia_session_timer_values()` in
`channels/chan_sofia.c`.

### Q.850 cause / Reason header (RFC 3326)
Internal hangup reasons map to standardized telephony cause codes on outbound
BYE/CANCEL and parse back inbound. `sofia_reason_build()` /
`sofia_reason_parse_cause()` in `channels/sofia/sofia_reason.c`; gated by
`use_q850_reason`.

### REFER transfer — outbound (blind + attended)
The PBX transfers a connected call to a third party, blind or attended (with
`Replaces`), via the `.transfer` tech callback and a `SofiaTransfer()`
application. `channels/sofia/sofia_transfer.c`.

### REFER transfer — inbound
When a phone asks the PBX to transfer (REFER), the PBX honors it, including
attended transfers via `Replaces` and the RFC 5589 transferer-leg BYE deferral.
`sofia_process_refer()` in `channels/chan_sofia.c`.

### Out-of-dialog MESSAGE / SIP SIMPLE
Sends and receives SIP instant messages independent of a call; inbound routes
to a `message_context`, outbound from the dialplan or AMI.
`channels/sofia/sofia_message.c`.

### Peer-to-peer text messaging relay (1.4.1)
An out-of-dialog `MESSAGE` from one registered user to another is delivered
natively (RFC 3428): the sender is authenticated by digest, the target
extension is resolved through the same auto-created hint namespace as BLF, and
the message is fanned out to **every** registered contact of the target peer
(request-URI per contact, Path and NAT source honored), returning `202
Accepted` on relay or `480` when no binding is reachable. Enabled by default
with `message_autorelay=yes`; set `no` to route through `message_context`
dialplan handling only. `channels/sofia/sofia_message.c`.

### Inbound SUBSCRIBE/NOTIFY routing
Accepts event-package subscriptions and routes each to the right handler —
message-summary to MWI, dialog/dialog-info/presence to presence — rejecting
unsupported packages with `489 Bad Event`. `sofia_process_subscribe()` in
`channels/chan_sofia.c`.

### Presence + BLF / dialog-info
Drives speed-dial lamps showing whether a monitored colleague is idle, ringing
or on a call, in `dialog-info+xml`, `pidf+xml` or `xpidf+xml`. The format is
chosen over the watcher's whole `Accept` list in `chan_sip`'s order (PIDF first),
and the `SUBSCRIBE` is answered `200` (1.9.33, RFC 6665 §8.3.1). A key watching an
extension that has not registered since a restart gets its state too: the
realtime account whose `regexten` is the extension in the watcher's
`subscribecontext` is loaded (1.9.34).
`channels/sofia/sofia_presence.c`.

### MWI — inbound subscription + NOTIFY (RFC 3842)
Lights the message-waiting indicator, delivering the voicemail count solicited
or unsolicited. Body builder and `transmit_mwi_notify_for_peer()` around
`sofia_mwi_body()` in `channels/chan_sofia.c`.

### MWI — outbound SUBSCRIBE watcher
The PBX subscribes to a provider's voicemail-status notifications and re-lights
local phones, with retry/backoff on a failed initial subscribe.
`channels/sofia/sofia_subscribe.c`; per-peer `mwi_subscribe=`.

### Generic outbound SUBSCRIBE watcher (RFC 6665)
Subscribes a trunk to any event package and surfaces each notification as a
`SofiaEventNotify` AMI event, without interpreting the body.
`channels/sofia/sofia_eventsub.c`; per-peer `subscribe_event=`.

### Outbound PUBLISH / EPA (RFC 3903)
Publishes a local extension's presence/state to an upstream server, refreshing
with `SIP-If-Match`/ETag. `channels/sofia/sofia_publish.c`.

### INFO — DTMF relay (application/dtmf-relay)
Carries key-press digits inside SIP signaling both ways, separate from inband
or RFC 2833. `sofia_process_info()` in `channels/chan_sofia.c`.

### OPTIONS — capability responder
Answers SIP OPTIONS pings with a 200 OK advertising every supported method plus
`Accept: application/sdp`. `sofia_process_options()` in
`channels/chan_sofia.c`.

### GRUU (RFC 5627/5626)
Advertises a stable per-device instance ID on registration and learns the
routable address the registrar mints. `channels/sofia/sofia_gruu.c`; per-peer
`gruu=`.

### Path (RFC 3327)
As a registrar, records and honors the route a phone registered through (edge
proxy), rejecting forged Path with `420 Bad Extension`.
`channels/sofia/sofia_route.c`; per-peer `path=`.

### Service-Route (RFC 3608)
On outbound registration, remembers the route the provider mandates and
pre-loads it on outgoing calls. `sofia_service_route_store()` in
`channels/sofia/sofia_route.c`; per-peer `service_route=`.

### SIP Outbound / reg-id + Flow-Timer (RFC 5626)
Advertises outbound support and a registration ID and honors the provider's
flow-keepalive timer, for reliable connectivity behind firewalls. `Require:
outbound` / `Flow-Timer` learned from the 2xx at `sofia_event_callback()` in `channels/chan_sofia.c`;
per-peer `sip_outbound=`.

### Diversion (RFC 5806)
Carries forwarding/redirection history outbound and parses it inbound into the
channel's redirecting info (number, display name and reason), with a per-trunk
forced-Diversion override. `sofia_add_diversion()` in `channels/chan_sofia.c`,
`sofia_change_redirecting_info()` / `sofia_diversion_apply()` at
`sofia_change_redirecting_info()` in `channels/chan_sofia.c`.

### Call forwarding set on the phone (300/301/302)
A phone that answers an INVITE with a redirection has the call forwarded, as with
`chan_sip` (RFC 3261 sections 8.1.3.4 and 21.3.1 to 21.3.3): the user part of the
chosen `Contact` is dialed through the dialplan of the account that redirected,
never at the host it names. `sofia_redirect_parse()` / `sofia_redirect_apply()` at
`sofia_redirect_parse()` in `channels/chan_sofia.c`; see [[Chan-Sofia]], "Call forwarding set on the phone".

### SIP history / call-event recording
A per-call timeline of every SIP request and response for diagnostics, viewable
while a call is being traced. Central hook around `sofia_event_callback()` in `channels/chan_sofia.c`;
implementation `channels/sofia/sofia_history.c`.

### SDP / ICE tracer (`sip set debug sdp`)
A focused SDP and ICE negotiation tracer, off by default and independent of the
general `sip set debug`. It dumps the generated offer SDP, the WebRTC offer-gate
decision, the incoming answer SDP and the offerer answer-apply path — showing the
signalling of a WSS/TLS session **already decrypted**, which a wire capture
cannot. Every `Sofia: …` debug line also carries a `[from-user|to-user|callid]`
transaction tag so each line is attributable to one SIP transaction. Detail in
**[[Operations]]**.

### Live decrypted SIP capture (HEP + file)
Every SIP message on any transport (udp / tcp / tls / ws / wss), SDP included, can
be exported **already decrypted** for diagnostics. `sip_capture_address` streams
each message as HEP (UDP) to a Homer/sipcapture server — read it with
`sngrep -H udp:HOST:PORT` — with the HEP version taken from `sip_capture_hep`
(default 3); `sip_capture_file` appends the same plain-text stream to a file.
Both have runtime equivalents, `sip set debug capture <host:port>` and
`sip set debug file <path>` (each with an `off` form). Applied through the
transport layer's `TPTAG_CAPT` / `TPTAG_DUMP`. `sofia_parse_general_config()` in `channels/chan_sofia.c`
and `sofia_apply_capture()`. Detail in **[[Operations]]**.

### ICE and fork tracers (`rtp set debug ice`, `sip set debug fork`)
Two further focused, default-off tracers for WebRTC diagnostics. `rtp set debug
ice on` logs each ICE latch and nomination, DTLS records dropped because their
source is not the latched peer, and receive errors — pure logging, no datapath
change (`res/res_rtp_gabpbx.c`). `sip set debug fork on` logs the mixed
UDP+WebSocket fork / binding lifecycle and correlates to the ICE log by the
`rtp=%p` pointer (`sofia_forkdebug` in `channels/chan_sofia.c`). Detail in **[[Operations]]**.

### Local anti-abuse SIP blacklist
Counts and bans abusive source IPs (failed-auth probes, malformed requests,
unknown-peer REGISTERs) to blunt brute-force and scanning. A registration that
binds clears its address, as in `chan_sip`, so one misconfigured device behind a
shared address does not lock out the good accounts that register from it
(1.9.32).
`channels/sofia/sofia_blacklist.c`; checked on every inbound request at
`sofia_event_callback()` in `channels/chan_sofia.c`.

## Media (RTP / SRTP / DTLS-SRTP / codecs / T.38 / DTMF)

### RTP/RTCP media stack (forked engine)
RFC 3550 RTP/RTCP with symmetric-RTP NAT traversal, jitter handling, RED and
sender/receiver reports. One forked engine — `gabpbx_rtp_engine`,
`.name="gabpbx"` (`gabpbx_rtp_engine` in `res/res_rtp_gabpbx.c`) — handles plain calls and
WebRTC alike, so non-WebRTC RTP is unchanged. There is no separate
`res_rtp_asterisk` in the tree.

### SRTP with SDES (RFC 4568)
Encrypted media via SDP `a=crypto` — AES-CM 128/192/256 with HMAC-SHA1 80/32
and two GCM suites. Offers/answers are validated in full and staged, then
committed only past every reject gate, so a bad `a=crypto` never silently
downgrades a live call to plaintext. `channels/sofia/sdp_crypto.c`;
process/stage/commit in `channels/sofia/sofia_sdp.c`.

### DTLS-SRTP keying (RFC 5763/5764)
WebRTC-grade keying: keys derive from a DTLS handshake over the media path (not
the SDP), with SHA-256 fingerprints, ephemeral self-signed certs and `a=setup`
role negotiation so the two sides never both try to be the DTLS client. A
dedicated scheduler honors DTLS backoff; a fingerprint mismatch fails the call
closed. When GABPBX is the offerer, inbound DTLS records that arrive before the
answer's `a=fingerprint` is installed are **deferred** (non-fatally) rather than
failing closed; DTLS retransmits and the handshake completes once the fingerprint
is in place (RFC 5763/8842). `gabpbx_dtls` engine in `res/res_rtp_gabpbx.c`.
Detail in **[[WebRTC]]**.

### WebRTC ICE-lite STUN responder (RFC 8445)
A dependency-free ICE-lite agent — no `pjproject`, no `libnice`. GABPBX is
permanently the controlled lite agent: it answers STUN binding checks, learns the peer from each integrity-authenticated
connectivity check, and **latches the active media tuple on every such check** —
not only on the nominated (USE-CANDIDATE) pair. Latching on each authenticated
check keeps the single live tuple pinned to the source the browser is actually
sending from, which eliminates the intermittent one-way / multi-second-gap audio
(and offerer-inbound deaf calls) a nominated-pair-only latch caused; USE-CANDIDATE
additionally marks the pair complete and arms the active DTLS handshake (RFC 8445
§7.3.1 / RFC 7675). `ice_handle_stun()` in `res/res_rtp_gabpbx.c`. The responder is armed before the offer leaves the wire so a
browser's first checks are never dropped. When GABPBX is the offerer and the
answering full agent also picks the controlled role (so neither end would
nominate), GABPBX returns **`487 Role Conflict`** to an authenticated
`ICE-CONTROLLED` check (RFC 8445 §6.1.1/§7.3.1.1/§7.2.5.1) so the browser flips
to controlling and nominates. ICE-lite block in `res/res_rtp_gabpbx.c` (`ice_handle_stun()`).
Detail in **[[WebRTC]]**.

### RTCP multiplexing (RFC 5761)
`rtcp-mux`: RTP and RTCP share one socket on WebRTC legs (browsers require it),
with exactly one DTLS association per media stream. Emit at
`sofia_generate_sdp()` in `channels/sofia/sofia_sdp.c` (audio and video).

### BUNDLE negotiation (RFC 8843)
Session-level `a=group:BUNDLE` and per-m-line `a=mid` are emitted so browsers
accept the SDP; audio is the tagged transport. Unsupported offered m-lines are
reflected back as port-0 rejections in order, rather than refusing the whole
session with a 488. `sofia_generate_sdp()` in `channels/sofia/sofia_sdp.c`.

### WebRTC DataChannel relay (RFC 8831/8832/8841)
GABPBX bridges WebRTC DataChannels back-to-back between two WebRTC legs: an
`m=application UDP/DTLS/SCTP webrtc-datachannel` is negotiated on the audio
BUNDLE's DTLS, the SCTP association is carried by an optional `usrsctp` build,
and the DCEP `OPEN`/`ACK` plus every message (PPID-preserving) are proxied to
the far leg. GABPBX both accepts an offered DataChannel and offers one to the
bridged leg, so a `createDataChannel` between two browsers crosses end to end.
Opt-in per peer with `datachannel=yes` (needs `webrtc=yes` and a usrsctp build).
`channels/sofia/sofia_datachannel.c`. Detail in **[[WebRTC]]**.

### SIP over secure WebSocket (WSS / RFC 7118)
Browsers register and call over SIP-over-WSS (and plain WS). GABPBX listens on
dedicated WS/WSS URLs, auto-aliases the WSS certificate with its full chain, and routes
in-dialog ACK/BYE back over the exact accepted WebSocket connection (a browser's
Contact host is a placeholder), so calls set up, tear down and survive NAT.
`sofia_thread_func()` in `channels/chan_sofia.c`; transport append and placeholder-Contact
routing in `sofia_uri_append_transport()`.

### WebRTC audio (browser-to-browser and inbound)
A real two-way audio call between two WSS browsers, with DTLS-SRTP + ICE-lite +
rtcp-mux + BUNDLE wired into the SDP. Calls **placed to** a wss-registered
browser (GABPBX as the SDP offerer) connect with two-way audio too, not only
browser-originated calls. Opt-in per peer with `webrtc=yes`
(inherited from `[general]`); a `webrtc=yes` peer fails the call rather than
ever falling back to insecure media. Direct media is force-disabled on any
DTLS/SRTP leg. Peer flag at `sofia_apply_peer_variables()` in `channels/chan_sofia.c`/`sofia_parse_peer_config()`; outbound
offer `sofia_webrtc_provision_offer()` in `channels/sofia/sofia_sdp.c`.

### Two-way WebRTC video (VP8/H.264)
Real two-way browser-to-browser video on top of audio: GABPBX both accepts a
browser's offered video and offers video itself, negotiating VP8 or H.264 with
its own DTLS/ICE/fingerprint. Video runs on its own separate transport
(non-BUNDLE) — a distinct mid, port and DTLS association from the audio.
Non-BUNDLE `m=video` block at `sofia_generate_sdp()` in `channels/sofia/sofia_sdp.c`; offerer
provision and answerer accept in the same file.

### WebRTC video over a bundled transport (RFC 8843 max-bundle)
The per-peer / `[general]` option `webrtc_video_bundle` (default `no`, requires
`webrtc=yes`) carries video on the **same** ICE/DTLS transport as audio instead of
a separate one, matching browsers that offer max-bundle: a single `a=mid`-tagged
transport, one DTLS association, payload-type demux, and an RTP MID header
extension (RFC 8285) to attribute each packet to the audio or video m-line. With
the option off, video keeps its own separate transport (above) and the offer is
byte-identical. `peer->webrtc_video_bundle` at `sofia_apply_peer_variables()` in `channels/chan_sofia.c`; SDP
emission and demux in `channels/sofia/sofia_sdp.c`. Detail in **[[WebRTC]]**.

### Opus with passthrough-correctness fixes
Opus (RFC 7587, 48 kHz, stereo, `useinbandfec`) is offered and answered, and a
both-Opus call relays with no transcoding. Three core gaps that garbled
browser-to-browser Opus were fixed: codec selection now knows Opus, the format
rate returns 48 kHz so the RTP TX timestamp clocks +960 per 20 ms (not +160),
and the RTP smoother no longer re-chunks Opus's variable-size frames. Opus
rtpmap/fmtp at `sofia_generate_sdp()` in `channels/sofia/sofia_sdp.c`; smoother exemption at
`ast_rtp_write()` in `res/res_rtp_gabpbx.c`.

### T.38 fax (UDPTL) with state machine
Real-time T.38 over UDPTL with a 4-state negotiation machine, re-INVITE
handling, `far-max-IFP` signaling and a 5-second abort timeout. A peer's T.38
offer is held until the fax application answers it (`488` at once when the peer
has no `t38pt_udptl=yes`). The audio comes back when the fax ends, and a `491` is
retried after the RFC 3261 §14.1 delay, as with `chan_sip`. T.38 is correctly
suppressed inside WebRTC SDP (a plain `m=image` there would 488 the session). `sofia_change_t38_state()` in `channels/sofia/sofia_t38.c`.

### Direct media (re-INVITE bridging) with safety gates
`directmedia` (alias `canreinvite`) lets two endpoints exchange RTP directly
when safe; it is gated conservatively — any SRTP/DTLS leg, any NAT'd peer, or a
cross-leg ACL mismatch forces local relay, so encryption is never bridged to a
non-secure peer. A move the bridge asks for while a re-INVITE is in flight is
offered as soon as that re-INVITE completes, and a `491` is retried after the
RFC 3261 §14.1 delay, as with `chan_sip`. `get_rtp_peer` glue at `sofia_get_rtp_peer()` in `channels/chan_sofia.c`.

### Codec negotiation (offer/answer, preference, narrowing)
On an inbound leg that is not WebRTC the codec is the first one of the caller's
offer that the account allows (RFC 3264 §6.1), and every SDP of that leg names only
that codec, so no prompt ever goes out in a codec the caller did not choose
(1.9.26). When the called leg answers on another codec the caller also offered,
the caller is moved to it (before its answer, or with one re-INVITE after it), so
the call is not transcoded. An account's `allow=` limits the calls it places too,
as in `chan_sip`. Outbound, codecs are emitted in configured preference order, the
answer is intersected with local capability, and a no-common-audio offer is
cleanly rejected with `488` (logged to SIP history). See [[Chan-Sofia]], "Which
audio codec a call uses". `preferred_codec_only` narrows the answer to the
single best codec; per-codec fmtp for G.729 (`annexb=no`), Opus and iLBC
(`mode=20`). `sofia_generate_sdp()` in `channels/sofia/sofia_sdp.c` and `sofia_parse_sdp()`.

### DTMF: RFC 2833, SIP INFO, inband, auto
All standard modes per peer: `rfc2833` (default, telephone-event), `info`,
`inband` (DSP), `auto`. The telephone-event payload type avoids colliding with a
negotiated codec's PT, `relaxdtmf` loosens detection on poor lines, and
`SIPDtmfMode` switches mode mid-call. `dtmfmode` config at
`sofia_apply_peer_variables()` in `channels/chan_sofia.c`.

### DTMF negotiated-mode parity (chan_sip)
The RTP engine's DTMF property tracks the **negotiated** mode, not only the
configured one: a separate runtime mode (`dtmf_effective`) is derived from the
offer/answer and applied as `AST_RTP_PROPERTY_DTMF`, so `telephone-event` is
advertised in SDP only for RFC 2833-capable modes, and `dtmfmode=auto` resolves
to RFC 2833 or inband at SDP-commit. The auto re-resolve reconfigures the DSP
fax-safely — it never frees a DSP under a live owner, preserving fax/CNG
detection. Inbound SIP INFO carrying a numeric `Signal=` is parsed to the
correct digit, `SIPDtmfMode()` re-syncs the mode mid-call, and
`AST_OPTION_DIGIT_DETECT` set/queryoption is honored. `pvt->dtmf_effective` and
`sofia_dtmf_reconfigure()` in `channels/chan_sofia.c`.

### Hold / resume with strict SDP offer-answer (1.4.2)
Call hold works from any endpoint, WebRTC included. The SDP answer mirrors the
offered per-media direction (RFC 3264 §6.1: `sendonly`→`recvonly`,
`inactive`→`inactive`) and reproduces **every** offered m-line in offer order
(RFC 3264 §6, declined streams at port 0) using the *current* offer/answer
transaction role — so strict JSEP endpoints accept the answer instead of
dropping the call with 488. Direction is staged at parse and committed only
past the reject gates; negotiated video payload types and the SDP stream
identity (`cname`/`msid`) persist across renegotiation and fork-winner
handover. `sofia_generate_sdp(..., is_answer)` / `sofia_parse_sdp(...,
current_offer)` in `channels/sofia/sofia_sdp.c`.

### RTCP keyframe feedback — PSFB PLI/FIR (RFC 4585 / RFC 5104) (1.4.2)
WebRTC video sections advertise `a=rtcp-fb: nack pli` and `ccm fir`; inbound
PSFB PLI (FMT 1) and FIR (FMT 4) — and the legacy PT 192 FUR — become a
video-update indication that is relayed across the bridge, and the far leg
transmits an SRTCP-protected PLI over the ICE-selected RTP tuple to its
browser, targeting the learned remote video SSRC and throttled against
keyframe storms. This is what makes video recover instantly after unhold and
after receiver restarts. Only implemented feedback is advertised; both
directions fail closed without an SRTP context. `ast_rtp_video_update()` in
`res/res_rtp_gabpbx.c`, `AST_CONTROL_VIDUPDATE` in `channels/chan_sofia.c`.

### RFC 7983 packet demux
On a WebRTC leg the one muxed socket carries STUN, DTLS and (S)RTP/RTCP
interleaved. GABPBX demuxes by first byte per RFC 7983 — STUN to the ICE
responder, DTLS records to the handshake, RTP to SRTP-unprotect — with muxed
SRTCP unprotected and interpreted (reports feed statistics; PSFB keyframe
requests surface as video-update indications) and a flood guard. The whole demux is dormant unless DTLS is
active, so plain calls are untouched. `__rtp_recvfrom()` in
`res/res_rtp_gabpbx.c`.

## Mobile push (APNs VoIP / FCM, RFC 8599)

A mobile softphone cannot keep its SIP socket alive in the background. `chan_sofia`
wakes it with a push instead of failing the call, with no proxy and no push gateway
in front of the PBX. The whole story, with every option, is in [[Chan-Sofia]],
"Mobile Push Wake-up".

### Token capture at REGISTER
The app sends `X-Device-ID`, `X-Push-Token`, `X-Push-Platform` and `X-Push-Type`
with its REGISTER. One row per device is kept in a local SQLite realtime store and
in an in-memory cache, so the dial path never reads a database. An unregister with
the device ID drops that device's token; a dead token (APNs `BadDeviceToken`/`410`,
FCM `404`/`400`) is purged by itself; one token is one installation, so a re-keyed
app never gets two notifications per call. `channels/sofia/sofia_push.c`.

### Park, push and resume with the same Call-ID
A call to an account whose devices are asleep is parked and each device is pushed;
the push carries the Call-ID of the INVITE that follows and the caller as the
INVITE will show it, so the incoming-call screen (CallKit on iOS) matches the call.
The first wake REGISTER delivers it, to every device that wakes within
`push_resume_window`. If none wakes within `push_wait`, the caller gets `NOANSWER`,
and no-answer forwards and voicemail work as for a desk phone.

### Live devices ring while asleep ones wake
With some devices registered and others reachable only by push, the call forks to
the live ones at once and wakes the others under the same Call-ID; a woken device
joins the ringing call. The caller keeps hearing ringback while a pushed device may
still join (RFC 3261 §16.7).

### A device whose connection is up, but whose app cannot ring
`push_voip_live` / `push_fcm_live`: `no`, `yes` (push it too) or `hold` (RFC 8599
§5.6.2: push it and send the INVITE on the binding of the REGISTER the push
triggers). Covers an iOS app frozen on a socket the NAT dropped, or an Android app
with the screen off. A device that registers without a token asks for no push
(RFC 8599 §5.6.1) and gets its INVITE at once.

### The ringing card stops when the call ends (Android)
A device pushed for a call that never reached it gets an FCM `call_cancel` with the
same `uuid` and the reason (`cancelled`, `answered_elsewhere`, `timeout`), so its
incoming-call card does not ring on after the call. A call parked when the PBX
stopped is cancelled at the next start. A device that no such push can tell (an iPhone)
and that wakes after another device answered gets an INVITE and its CANCEL with
`Reason: SIP;cause=200` (1.9.41), so it shows no missed call.

### Registrations that never lapse
`push_reregister=yes`: an FCM device gets a silent `reregister` push shortly before
its registration ends, scheduled from the stored tokens, so a restart loses none.

### A native, fast sender
Notifications go out from inside the module over persistent HTTP/2 connections to
APNs (production and sandbox) and FCM, with the APNs ES256 JWT and the Google OAuth
token signed by OpenSSL and cached: about 120 ms per notification on a warm
connection, several devices at once. `push_sender=script` keeps the external
script sender, and the driver falls back to it by itself when a notification could
not otherwise go out. `channels/sofia/sofia_push_sender.c`.

### Observability
`sip show push [peer]` lists the cached tokens (redacted) and the parked calls;
every step is written to `push_log` (bounded by `push_log_retention`), and tokens
never reach the log in clear.

## Transport, operations and chan_sip parity

### Multi-transport listener (UDP/TCP/TLS/WS/WSS)
One `nua_create()` spins up every SIP transport from `[general]` bind ports,
each enabled only when its bind port is non-zero, passed as separate
`NUTAG_URL`/`SIPS_URL`/`WS_URL`/`WSS_URL` tags.
`sofia_thread_func()` in `channels/chan_sofia.c`.

### Listening on every address as the network changes (1.9.25)
With `bindaddr=0.0.0.0` (or `::`) there is one socket per transport bound to the
wildcard address, so an interface created later, a second address, an address
that changes or tunnels that share a local address are served at once, with no
restart. A response leaves from the address its request was sent to (RFC 3581
§4); a request to a registered device leaves from the address the device
registered to, and its `Via` names it. `bindinterface=eth0[,tun0]` takes only what
arrives on the named interfaces. Needs Sofia-SIP 2.1.x. See [[Chan-Sofia]],
"Listening addresses, interfaces and IPv6".

### IPv6 (1.9.25)
`bindaddr=::` serves IPv4 and IPv6 together over UDP, TCP, TLS, WS and WSS, with
media relayed between an IPv4 leg and an IPv6 leg. IPv4 access rules never apply
to IPv6 sources (add `deny=::/0` where a list must stay closed).

### Per-transport bind addresses/ports
`[general]` exposes `bindaddr`/`bindport`, `tlsbindaddr`/`tlsbindport`,
`wsbindaddr`/`wsbindport`, `wssbindaddr`/`wssbindport`, plus the `udpbindaddr`
`host:port` alias. Each listener URL is IPv6-aware (bracket-wrapped per RFC
3261 §19.1.2). These are baked in at module load; `sip reload` aborts if a
listener-level value changed.

### TLS hardening (mTLS, min-version, ciphers, verify-depth/date)
Opt-in TLS security on the TLS listener: `tlsverify`, `tlsverifyclient` (mutual
TLS), `tls_min_version`, `tls_ciphers`, `tls_verify_depth`, and TLS verify-date.
Closes the accept-any-cert MITM hole sofia-sip leaves open by default.
`sofia_thread_func()` in `channels/chan_sofia.c`.

### CLI parity — `sip show …`
`sip show peers`, `sip show peer <name>` (concise summary, or full detail with
the tab-completed `detail` keyword), `sip show settings`, `sip show registry`,
`sip show channels` / `show channel` / `show channelstats`, `sip show inuse`,
all in chan_sip's column layout, snapshotting under `peer->lock` before the
blocking write. `channels/sofia/sofia_cli.c`.

### `sip show peer <name>` — concise summary + `detail`
`sip show peer <name>` prints a short, friendly summary: SIP peer name,
registration state, endpoint (`user@host:port` via transport), context / source,
accountcode, contact slots used/allowed, media (codecs / dtmf / nat /
directmedia), calls (active/limit, ringing, on-hold) and qualify status —
followed by the full list of contacts, each with its state, TTL, source and
User-Agent. Add the (tab-completed) `detail` keyword — `sip show peer <name>
detail` — for the complete per-field dump: session timers, identity headers,
network & media, limits & features, fax / T.38, timers & RTP, routing & dialplan,
security & ACL, registration, and contacts. `sofia_cli_show_peer()` in
`channels/sofia/sofia_cli.c`.

### CLI operations
`sip reload` (alias for `module reload chan_sofia.so`, aborts on a listener-only
change), `sip set debug [on|off|peer|ip]`, `sip qualify peer`, `sip unregister`,
`sip prune realtime`, `sip notify`, plus `sip show/set/clear history` and the
blacklist family. `channels/sofia/sofia_cli.c`.

### AMI parity
`SIPpeers`/`SIPshowpeer`, `SIPqualifypeer`, `SIPshowregistry`, `SIPnotify`, and
`SofiaMessageSend`, each mirroring chan_sip's field set (Transport extended to
`ws`/`wss`). `channels/sofia/sofia_ami.c`; registered in `channels/chan_sofia.c`.

### Realtime `sippeers` family
On a cache miss a peer is loaded from the `sippeers` realtime table, with
optional dual-load of registration state from `sipregs` auto-detected via
`ast_check_realtime('sipregs')`; cache lookup is atomic to avoid duplicate
links on concurrent miss. `sofia_find_peer_impl()` and
`sofia_find_peer_realtime_build()` in `channels/chan_sofia.c`. See **[[PostgreSQL-Realtime-Cache]]**.

### Realtime registration write-back
For realtime peers with `rtupdate=yes`, the binding is written back via
`ast_update_realtime` on REGISTER and cleared on unregister, optionally stamping
`rtsave_sysname`. A bounded background pool can offload the blocking DB write
off `sofia_thread`. `sofia_rtupdate_emit()` in `channels/chan_sofia.c`.

### Dialplan functions
`${SIPPEER()}`, `${SIP_HEADER()}`, `${SIPCHANINFO()}`, `${CHECKSIPDOMAIN()}` —
chan_sip-parity verbatim. The channel registers tech type `SIP`, so
`${CHANNEL(...)}`, AMI and CDR all see `SIP/<peer>-<8 hex>`, named as `chan_sip` names its
channels (since 1.9.10).
`func_sofia_sip_header_read()` in `channels/chan_sofia.c`.

### Per-peer option parity
The peer parser accepts the full chan_sip per-peer vocabulary —
`host`/`context`/`secret`/`transport`/`allow`/`disallow`/`nat`/`directmedia`
(=`canreinvite`)/`qualify`/`callgroup`/`mohinterpret`/`mohsuggest`/session
timers/`insecure`/`permit`/`deny` and more — so existing `sip.conf`-style peer
blocks load unchanged. `sofia_config_peer` at
`sofia_apply_peer_variables()` in `channels/chan_sofia.c`.

### NAT, ACL, MOH, qualify
`nat=force_rport,comedia`; three independent ACL chains (source `permit`/`deny`,
`contactpermit`/`contactdeny`, `directmediapermit`/`directmediadeny`) plus a
global `localha`; per-peer `mohinterpret`/`mohsuggest`; qualify with RTT and
`PeerStatus` AMI transitions. See **[[Chan-Sofia]]** for the per-knob detail.
