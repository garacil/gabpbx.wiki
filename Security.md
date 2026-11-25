# Security and Robustness

`chan_sofia` was hardened deliberately, not incidentally. This page summarizes
the security model and the robustness posture, each grounded in the source. The
feature list is **[[Features]]**; the WebRTC trust model is detailed in
**[[WebRTC]]**.

## Authentication

- **Digest auth, MD5 + SHA-256 (RFC 7616).** Selectable per deployment via
  `auth_algorithms`, with anti-downgrade so the server accepts only an
  algorithm it actually offered
  (`sofia_auth_offered()` in `channels/chan_sofia.c`,
  `SOFIA_AUTH_ALG_*` in `channels/sofia/include/chan_sofia_internal.h`).
- **Fresh, crypto-secure nonces, each good once.** Each challenge carries a
  stateless nonce: a timestamp and 128 random bits from `/dev/urandom`, sealed
  with an HMAC-SHA256 under a secret drawn at every load and bound to the
  realm, the method and the address it was given to — never to the account
  name, so a replayed nonce is no oracle of which accounts exist. An expired
  nonce, or one brought from another address, is re-challenged (`stale`)
  rather than rejected, with a configurable lifetime (`nonce_ttl_seconds`);
  a nonce is accepted once (`sofia_make_auth_nonce()`,
  `sofia_validate_auth_nonce()` in `channels/chan_sofia.c`).
- **Constant-time digest compare.** The response is compared with a
  constant-time `memcmp` (volatile accumulator + memory barrier) to deny a
  timing oracle (`sofia_ct_memcmp`, `channels/chan_sofia.c`).
- **Fail-closed challenges.** Under `alwaysauthreject`, an unknown peer gets a
  fresh-nonce, timing-equalized 401 indistinguishable from a known-peer bad
  password; `allowguest=no` returns 403 to an unknown caller rather than routing
  it (toll-fraud) (`sofia_process_invite()` in `channels/chan_sofia.c`).
- **A name is believed only with its password, or from its address.** A request
  enters without a digest only from a valid address of its account (its static
  host and port, or a registration that has not lapsed, or such an address of an
  account of its `accountcode`); from any other address
  a `host=dynamic` account answers its digest or is refused if it has no
  secret, and an account with a static host is refused: its `secret` is never
  used for a request that reaches the PBX.
  `insecure=invite` decides nothing, a `host=dynamic` account registers only
  with its secret, and a nonce is good once. See [[Chan-Sofia]], "Who enters
  without a password".
- **A call goes only to a declared peer.** A dial target that names no peer of
  `sofia.conf` or of the realtime table (a host name, an address,
  `user:secret@host`) is refused and no INVITE leaves (`CHANUNAVAIL`), so a
  dialplan or a transfer cannot be turned into an open relay to any host on the
  Internet. `chan_sip` calls such a target as a host.

## Access control

- **Three independent ACL chains per peer** plus a global `localha`:
  source `permit`/`deny` (applied to the inbound INVITE before auth, with a
  timing-equalized 403 so it is not a peer-existence oracle),
  `contactpermit`/`contactdeny` (REGISTER Contact gate), and
  `directmediapermit`/`directmediadeny` (applied cross-leg before a direct-media
  re-INVITE). `sofia_apply_peer_variables()` in `channels/chan_sofia.c`, `sofia_process_invite()`, `sofia_get_rtp_peer()`.
  A list may mix IPv4 and IPv6 rules and every rule applies; an IPv4 rule never
  matches an IPv6 source, so a list that must stay closed adds `deny=::/0`. The
  rules of a realtime row apply from the widest network to the most specific
  one, whatever the order of its columns.
- **Multi-Contact REGISTER preflight.** A REGISTER carrying several Contacts is
  validated in full before any binding is applied, so a later fail-closed
  Contact cannot leave earlier ones partially bound
  (`sofia_update_peer_contacts()` in `channels/chan_sofia.c`).
- **Local anti-abuse SIP blacklist.** Abusive source IPs (failed-auth probes,
  malformed requests, unknown-peer REGISTERs) are counted and banned to blunt
  brute-force and scanning (`channels/sofia/sofia_blacklist.c`, checked in
  `sofia_event_callback()` in `channels/chan_sofia.c`). A registration that
  binds clears its address, as in `chan_sip`, so the failures of one device
  behind a shared address do not lock out the good accounts that register from
  it; an address already banned stays banned until its ban expires.
- **REGISTER expiry bounds.** Minimum/maximum lifetimes are enforced
  (`423 Interval Too Brief` + `Min-Expires`), which blunts registration-flood
  abuse (`sofia_check_register_expiry()` in `channels/chan_sofia.c`).

## Transport security (TLS / WSS)

- **TLS hardening knobs** on the TLS listener: `tlsverify` (verify server cert),
  `tlsverifyclient` (mutual TLS / client cert), `tls_min_version` (1.0–1.3
  floor), `tls_ciphers`, `tls_verify_depth`, and a verify-date check. This
  closes the accept-any-cert MITM hole sofia-sip leaves open by default
  (`sofia_thread_func()` in `channels/chan_sofia.c`).
- **Modern TLS floor by default.** `tls_min_version` defaults to **1.2**, so
  the TLS/WSS listener negotiates TLS 1.2 or 1.3 out of the box. The former
  1.3-only default rejected otherwise-valid endpoints that cap at TLS 1.2; the
  1.2 floor restores that interoperability without admitting the deprecated
  TLS 1.0/1.1, and a deployment that requires 1.3-only can still raise the floor
  explicitly (`sofia_thread_func()` in `channels/chan_sofia.c`).
- **WSS** builds its own SSL context and auto-aliases the WSS certificate (with
  its full chain) from the standard TLS material (`sofia_thread_func()` in `channels/chan_sofia.c`).

## Media security

- **SRTP/SDES, validated and staged.** `a=crypto` is validated in full (no
  truncation) and staged, then committed only past every reject gate, so a bad
  `a=crypto` never silently downgrades a live encrypted call to plaintext
  (`channels/sofia/sdp_crypto.c`, commit point in `channels/sofia/sofia_sdp.c`).
- **Deferred SRTP keying.** Crypto is validated/staged with `defer=1` but the
  live `add_srtp_policy` is withheld until the single commit block runs after
  the gates — so a re-INVITE that would be rejected can never have touched the
  live keys (`sofia_process_crypto()` in `channels/sofia/sofia_sdp.c`, `sofia_parse_sdp()`).
- **DTLS-SRTP trust anchored on the fingerprint, fail-closed (RFC 8827/5763).**
  The self-signed WebRTC cert cannot chain-verify, so the SDP `a=fingerprint` is
  the sole trust anchor: on handshake completion the engine demands a peer cert,
  requires a stored remote fingerprint, and does a hash-matched `X509_digest` +
  `memcmp`; any absence or mismatch tears the call down as a possible MITM
  (`dtls_srtp_finish_negotiation()` in `res/res_rtp_gabpbx.c`). When GABPBX is the offerer, a DTLS record
  arriving before the answer's `a=fingerprint` is installed is **deferred** (DTLS
  retransmits) rather than completing against no anchor — the verification still
  happens, never bypassed, once the fingerprint is in place (RFC 5763/8842).
- **Anti-downgrade SDP gating (RFC 5763/8842).** A SAVPF/DTLS offer to a
  non-WebRTC peer is rejected rather than answered as plain RTP/AVP, a DTLS video
  offer in a non-WebRTC-audio session is rejected, and on the offerer leg a plain
  RTP/AVP answer to a DTLS-SRTP offer is rejected — so media never connects
  silently insecure (`sofia_parse_sdp()` in `channels/sofia/sofia_sdp.c`).
- **Encryption never bridged.** Direct media is force-disabled on any SRTP/DTLS
  leg, so keys are never relayed to a non-secure peer
  (`sofia_get_rtp_peer()` in `channels/chan_sofia.c`).
- **RFC 7983 demux with a flood guard** on the muxed WebRTC socket, dormant
  unless DTLS is active (`__rtp_recvfrom()` in `res/res_rtp_gabpbx.c`).
- **RED (RFC 2198) redundant-text sender, memory-safety hardened.** The T.140
  redundant-text generator bounds-checks its per-generation block arrays, clamps
  or rejects any block larger than the RFC 2198 1023-byte length limit, and caps
  the redundancy buffer, so a malformed or oversized redundant payload can never
  overrun the send buffer (`res/res_rtp_gabpbx.c`).

## Concurrency and robustness

The driver does not leave its concurrency model implicit.

- **One canonical lock order**, documented as an authoritative invariant block
  at the top of the file: `channel-lock -> pvt->lock -> peer-family`, never
  inverted; every inline lock site cites that one block
  (the locking invariant at the top of `channels/chan_sofia.c`).
- **Single-owner thread model.** One `sofia_thread` (the su_root event loop)
  owns all mutable peer/dialog signaling state, runs every `nua_*` callback and
  `sofia_process_*` handler, and runs config reload (dispatched onto it).
  Everyone else (PBX/bridge callbacks, dialplan, CLI/AMI, sched, qualify) only
  reads, under lock. A race exists only if a party runs **off**
  `sofia_thread` — which makes every concurrency question a per-party thread
  check (its "THREAD MODEL" paragraph).
- **Snapshot-under-lock off the Sofia thread.** Any off-thread access to
  freeable peer/owner data must snapshot under lock first, because
  `ast_string_field_set` frees the old pool on growth — a lock-free off-thread
  read is a use-after-free. The codified idiom (copy into a local under
  `peer->lock`, release, then use) is its "SNAPSHOT IDIOM" paragraph.
- **Reload use-after-free fixes.** A `sip reload` frees and rebuilds peer
  stringfields/ACLs while readers touch them; the reload writer holds `peer->lock`
  across the whole reset+repopulate span so readers never see a torn peer, and
  off-thread readers were converted to snapshot-under-lock. The reload posts
  work onto `sofia_thread` and blocks on a condvar with a 30 s deadline, so
  there is exactly one consumer of config state during a reload
  (`sofia_reload_request_sync()` in `channels/chan_sofia.c`).
- **Dialog teardown-race mitigation.** An in-dialog event carries the dialog as
  the handle magic, but a concurrent hangup can free it; the dispatcher
  re-validates the hmagic and pins a +1 ref for the whole event, and the
  destructor unbinds the handle (`nua_handle_bind(nh, NULL)`) before the async
  destroy, so a late event reads `hmagic == NULL` and short-circuits instead of
  dereferencing freed memory (the "DIALOG TEARDOWN RACE" paragraph of the invariant,
  `sofia_pvt_destructor()`).
- **Foreign-thread `nua_*` marshalling.** Because Sofia-SIP's `nua_*`/`su_*` APIs
  are not safe from arbitrary threads, every off-thread operation that must touch
  the stack is marshalled onto `sofia_thread` via
  `sofia_dispatch_to_root_thread` (`channels/chan_sofia.c`).
- **Validate-then-commit SDP.** A re-INVITE that fails any gate leaves the
  established call fully unchanged per RFC 3261 §14: all mutations are staged
  into locals or snapshotted and committed only past the last reject gate; the
  reject label restores snapshots and destroys any was-new instances
  (`channels/sofia/sofia_sdp.c`).
- **Bounded SDP build buffers.** The generator uses a checked appender with a
  sticky overflow flag, so a generated offer/answer is never silently truncated
  into an invalid SDP; on overflow it returns NULL and callers handle it
  (`sofia_sdp_cat()` in `channels/sofia/sofia_sdp.c`).

## How the posture was reached

The hardening is the product of a structured, repeated adversarial review —
multiple robustness rounds plus a leak audit and a reload-UAF worklist, each run
as independent read-only passes (a reject-path lens and a memory-safety/RFC
lens) cross-reviewed to consensus, with every candidate bug grounded at
file:line and RFC section. The review repeatedly caught defects in the
first-draft fixes themselves.

A repeatable concurrency stress harness is the standing regression net: it
floods the listener with INVITE + re-INVITE(hold) + BYE while hammering
`sip reload` in a loop under `DEBUG_THREADS`, then asserts PASS/FAIL by PID
stability, absence of deadlock/assert/segv in the log, and a clean
`core show locks`. It is run after any change touching locks, reload,
dialog/peer lifetime, or event dispatch.

## The standard behind each check

Every check below is anchored to the governing standard; the quoted clauses are the load-bearing normative text, verbatim. (This list was on the project README until 1.9.29.)

### SIP authentication
- **Digest replay defense** — `qop=auth` nonce-count accounting is validated so a captured Authorization header cannot be replayed. RFC 2617 §3.2.2 (lines 657-659): *"if the same nc-value is seen twice, then the request is a replay."* RFC 7616 §3.4 (lines 536-539): *"to allow the server to detect request replays … if the same nc value is seen twice, then the request is a replay."*
- **`uri=` bound to the Request-URI** — RFC 2617 §3.2.2.5 (lines 806-808): *"The authenticating server must assure that the resource designated by the 'uri' directive is the same as the resource specified in the Request-Line; if they are not, the server SHOULD return a 400 Bad Request error."* RFC 7616 §3.4 (lines 711-713).
- **Out-of-dialog MESSAGE authenticated** — RFC 3428 §11 (lines 717-719): *"UAs that support the MESSAGE request MUST implement end-to-end authentication, body integrity, and body confidentiality mechanisms."*

### WebRTC media security
- **No cleartext media before DTLS** — RFC 8827 §6.5 (lines 832-834): *"Media traffic MUST NOT be sent over plain (unencrypted) RTP or RTCP."*
- **Fingerprint is the trust anchor (fail-closed)** — RFC 5763 §5 (lines 436-437): *"The integrity of the certificate is ensured through the fingerprint attribute in the SDP."*
- **Reject `a=setup:actpass` in an answer** — RFC 5763 §5 (lines 514-517): *"The answerer MUST use either a setup attribute value of setup:active or setup:passive."*

### WebRTC DataChannel (SCTP-over-DTLS)
- **DTLS-role stream parity** — RFC 8832 §6 (lines 322-324): *"If the side is acting as the DTLS client, it MUST choose an even stream identifier; if the side is acting as the DTLS server, it MUST choose an odd one."*
- **Ordered until acknowledged** — RFC 8832 §6 (lines 354-360): *"before the DATA_CHANNEL_ACK message … all other messages containing user data … MUST be sent ordered."*
- **SCTP restart handled distinctly** — RFC 6458 §6.1.1 (lines 2426-2437) / RFC 4960 §5.2.4 (lines 3818-3819).

### ICE (connectivity and mobility)
- **`ice-lite` is session-level only** — RFC 8839 §5.3: *"'ice-lite' is a session-level attribute only, and it MUST NOT be used as a media-level attribute."*
- **`ice2` is required of an RFC 8445 agent** — RFC 8839 §4.2.1.5 / RFC 8445 §10: an agent that omits it invites the peer to assume RFC 5245 behaviour.
- **Send only on the selected pair, once one exists** — RFC 8445 §12.1: *"Once selected pairs have been produced for a data stream, an agent MUST send data on those pairs only."* Before that, any valid pair is permitted.
- **A lite agent's pair carries an arbitrary priority** — RFC 8445 §7.3.2: *"This candidate pair is assigned an arbitrary priority."* §8.2 concludes with no tie-break, so the §8.1.1 "highest priority" rule (under §8.1, *Procedures for Full Implementations*) does not apply.
- **Accepting or rejecting a nomination is binary** — RFC 8445 §7.3.1.5: a controlled agent that does not accept *"MUST reject the nomination request with an appropriate error code response (e.g., 400)."*
- **An ICE restart keeps sending on the previous pair** — RFC 8839 §4.4.3.2.

### SDP offer/answer
- **Answer m-lines match the offer by order; reject with port 0** — RFC 3264 §6 (lines 468-472, 479-481): *"there MUST be a corresponding 'm=' line in the answer … matched up based on their order"*; *"To reject an offered stream, the port number … MUST be set to zero."* RFC 8829 §5.3.1 (lines 2402-2406).

### SIP signaling robustness
- **SUBSCRIBE expiry floor (423)** — RFC 6665 §4.2.1.1 (lines 959-964): the notifier *"MAY return a 423 (Interval Too Brief) error that contains a 'Min-Expires' header field."*
- **rtcp-mux demux by payload type** — RFC 5761 §4 (lines 217-222).
- **PUBLISH soft state; SIPS over TLS** — RFC 3903 §3 (lines 214-216); RFC 3261 §26.2.2 (lines 13366-13370) + §19.1.1 (lines 8485-8486): *"For sips:, it is TCP."*
- **`;lr` loose-route detection** — RFC 3261 §19.1.1 (lines 8407-8411).
