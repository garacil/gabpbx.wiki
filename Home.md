# GABPBX Wiki

GABPBX is a GPLv2 open source PBX based on the Asterisk architecture and
maintained as the Germán Aracil Boned PBX project.

Project website: <https://gabpbx.org/> · en español: <https://gabpbx.org/es/>

This wiki documents GABPBX as a system: architecture, modules, configuration,
operation and implementation notes taken from the source tree.

The current release is **GABPBX 1.9.41**; see *What is new* below for each release. Every
release ships binary packages for Debian 12 and 13, Ubuntu 22.04 and 24.04 and RHEL 9 on the
[GitHub releases](https://github.com/garacil/gabpbx/releases) page; see **[[Build-and-Installation]]**.

## The headline: `chan_sofia`

`chan_sofia` is a modern SIP channel driver built on the Sofia-SIP NUA stack — our own
[garacil/sofia-sip](https://github.com/garacil/sofia-sip) fork, release `v2.1.1`, with binary
packages of its own. It is a **drop-in replacement for `chan_sip`**: the same `SIP` channel, the
same option vocabulary, the same `sip show …` CLI, `SIPpeers` AMI and `sippeers` realtime, so the
dialplan and the database do not change (see **[[Migrating-from-chan_sip]]**). On top of that it
does what `chan_sip` never could.

### Mobile push, built into the PBX

Softphone apps on iOS and Android ring even when the system has put them to sleep. The PBX
itself wakes the phone — APNs VoIP and FCM, RFC 8599 — with no push proxy and no gateway in
front of it:

- the call is parked, every device is pushed, and the call goes to the device that wakes, under
  the Call-ID the push announced, so CallKit and the incoming-call screen match the call;
- the devices that are online ring at once while the sleeping ones wake and join the same call;
- an app frozen on a dead socket is pushed too (`push_voip_live` / `push_fcm_live = hold`);
- an Android incoming-call card stops ringing when the call ends elsewhere;
- silent pushes keep registrations alive, scheduled from the stored tokens across restarts;
- notifications go out natively over persistent HTTP/2, about 120 ms each on a warm connection.

See **[[Features]] → Mobile push** and **[[Chan-Sofia]] → Mobile Push Wake-up**.

### WebRTC, native

A browser running SIP.js or JsSIP registers over secure WebSocket and calls, and is called, like
any phone: DTLS-SRTP, an ICE-lite STUN responder, rtcp-mux, BUNDLE, Opus passthrough, two-way
VP8/H.264 video, relayed DataChannels, hold and resume with keyframe recovery, video across to a
legacy SIP video phone, and a call that survives a Wi-Fi ↔ cellular handover (the media follows
the new path in about 18 ms). No `pjproject` and no `libnice` in the tree. See **[[WebRTC]]**.

### Security by design

- **A name is believed only with its password, or from its address.** A request enters without a
  digest only from a valid address of its account; the secret of an account with a static host is
  never used for what reaches the PBX; a `host=dynamic` account registers only with its secret.
- **A digest is good once.** Stateless HMAC nonces bound to the realm, the method and the address
  they were given to; MD5 and SHA-256 (RFC 7616); constant-time comparison.
- **A call goes only to a declared peer**, so the dialplan is never an open relay to any host.
- A local anti-abuse blacklist, three ACL chains per peer (IPv4 and IPv6), mutual TLS with a
  TLS 1.2 floor, and DTLS-SRTP keyed to the SDP fingerprint.

See **[[Security]]**.

### Networks that change

The listeners follow the network: one socket per transport on the wildcard address serves
interfaces and addresses created later, tunnels and several addresses per interface, with no
restart; a response leaves from the address it was sent to and a request from the address its
peer talks to. `bindinterface=` restricts by interface name, and `bindaddr=::` serves IPv4 and
IPv6 together.

### And the rest of SIP

- **Registration:** SIP Outbound (RFC 5626), Path (RFC 3327), Service-Route (RFC 3608), GRUU.
- **Presence/voicemail:** BLF dialog-info and PIDF chosen as `chan_sip` does, outbound PUBLISH
  (RFC 3903), generic outbound SUBSCRIBE, solicited **and unsolicited** MWI.
- **Signaling:** PRACK/100rel (RFC 3262), UPDATE (RFC 3311), session timers (RFC 4028), Q.850
  Reason (RFC 3326), REFER transfer (blind and attended), call forwarding set on the phone
  (300/301/302) with Diversion, out-of-dialog MESSAGE.
- **Media:** SRTP/SDES (RFC 4568), DTLS-SRTP (RFC 5763/5764), one audio codec per inbound leg with
  less transcoding, T.38 fax with a state machine.
- **Diagnostics:** per-call SIP history, live decrypted SIP capture (HEP or file), a richer
  `sip …` CLI.

Start at **[[Chan-Sofia]]**, then **[[Features]]** for the full catalogue,
**[[WebRTC]]** for the browser story, **[[Migrating-from-chan_sip]]** for the
swap, and **[[Security]]** for the hardening posture.

## What is new in 1.9.41

`chan_sofia.so`, `res_config_pgsql.so`, `cdr_manager.so` and `gabpbx` change; Sofia-SIP goes to `v2.1.2`. See `CHANGES`.

**`busy_on_busy` works, and a phone woken by push after the answer is told «answered elsewhere».**
- `busy_on_active` is now `busy_on_busy` (the old name is still read; as a realtime column `1`/`0` or `yes`/`no`).
  With it on, a second call to an account that is talking gets `486 Busy Here`. It used to refuse the first call to
  an account with one device, and its busy reached the caller as 603. The AMI `SIPshowpeer` header is `BusyOnBusy:`.
- A pushed device that no `call_cancel` push can tell (an iPhone) and that registers after another device answered
  gets an INVITE with the pushed Call-ID and its CANCEL with `Reason: SIP;cause=200`, so it shows no missed call.
- Pushed Android devices are told `answered_elsewhere` when the call is answered, no longer when it starts to ring
  on another device.
- With `sendrpid=rpid`, each INVITE of a call to several devices says `;party=calling`.
- Realtime SQL longer than 1024 bytes is no longer cut; `ast_samp2tv()` is exact at 48 kHz; `cdr_manager` releases
  its lock when it cannot allocate its channel.
- Sofia-SIP 2.1.2: the close of one WebSocket client no longer makes the server drop another client's connection.

## What is new in 1.9.40

`codec_opus.so` and `res_config_pgsql.so` change. The Opus that gabpbx encodes keeps its RTP timing (no marker bit
on every packet, timestamps advancing 960 per 20 ms); realtime tables named `schema.table` can be updated; a
realtime update of two or more columns works. See `CHANGES`.

## What is new in 1.9.39

`res_config_pgsql.so` changes. A realtime value that holds a `;` stays whole when it comes from the query cache.
This release carries 1.9.38: `senduniqueid` (`[general]`, default `no`) puts the call's uniqueid in a header of
every INVITE that starts an outgoing call. See `CHANGES`.

## What is new in 1.9.37

`gabpbx`, `chan_sofia.so` and `func_strings.so` change; nothing to configure. See `CHANGES`.

**chan_sofia answers every SIP dialplan function of chan_sip, and the caller is told who answered.**
- `CHANNEL()` on a SIP channel answers `peerip`, `recvip`, `from`, `uri`, `useragent`, `peername`,
  `t38passthrough`, `rtpdest`, `rtpsource`, `rtpqos`, `secure_signaling` and `secure_media`, as `chan_sip` did.
- `SIPPEER()` gains `language`, `mailbox`, `regexten`, `limit`, `busylevel`, `maxforwards`, `chanvar[name]` and
  `codec[n]`.
- `SIP_HEADER()` reads any header of the INVITE.
- The identity of who answered (a trusted `Remote-Party-ID`/`P-Asserted-Identity`, else the called account's
  `callerid=`) reaches the caller in its own `200 OK`.
- `storesipcause` keeps every response in `HASH(SIP_CAUSE|<channel>)` on the calling channel.
- New CLI: `sip show users`, `user`, `domains`, `mwi`, `subscriptions`, `objects`, `sched` and `tcp`.
- `domain=<host>[,<context>]` is read as in `chan_sip`, and a REGISTER to another domain is refused.
- `HASH()` with two arguments stored nothing; fixed.
- The user part written into From/Contact/RPID/PAI/Diversion is escaped to RFC 3261's characters, so a malformed
  identity received from the network cannot make those headers unparseable.

## What is new in 1.9.36

Only the core (`gabpbx`) changes; `chan_sofia.so` is the one of 1.9.35. Nothing to configure. See `CHANGES`.

**A call pickup shows the caller, also when the call carries the name of a company or line.**
- On an inbound call the dialplan often names the call after the company or line it came in on, a label for the
  phones that ring. The pickup copied that identity, and the phone that picked the call up showed the label.
- `ast_do_pickup` now gives the picking phone the caller's number as the name too: every channel driver shows the
  caller. A caller without a number keeps what the ringing channel had; a hidden caller stays hidden.

## What is new in 1.9.35

Only `chan_sofia.so` changes (the core gets the new version string), and there is nothing to configure. See
`CHANGES`.

**A phone that picks up a call is told who the caller is.**
- A call pickup gives the picking phone's channel the caller's identity before answering it, with no `180` or `183`
  in between. The `200 OK` carried no identity header, the `To` of a response cannot change (RFC 3261 §8.2.6.2), and
  the phone kept showing the pickup code it dialled.
- As in `chan_sip`, the `200 OK` that answers a call now carries the connected party for an account with `sendrpid`:
  `Remote-Party-ID` with `party=called`, or `P-Asserted-Identity`; a prohibited presentation goes as `privacy=full`
  or anonymous, with `Privacy: id`. Nothing is added without a connected number (draft-ietf-sip-privacy-04 §7.4,
  RFC 3325 §9.1, RFC 3323).

## What is new in 1.9.34

Only `chan_sofia.so` changes (the core gets the new version string), and there is nothing to configure. See
`CHANGES`.

**A BLF or presence key watching an extension that has not registered since a restart gets its state.**
- The hint of a realtime account exists only once the account has been loaded (a registration, a call), and a
  restart empties the hints. Until the watched extension registered again, a `SUBSCRIBE` to it was answered `404`;
  some phones never subscribe again after it and their key stayed dark. The account was looked up by the extension
  as a name; now the realtime account whose `regexten` is the extension in the watcher's `subscribecontext` is
  loaded too, and the `SUBSCRIBE` is answered `200` with a `NOTIFY` of its state (RFC 6665 §4.2.1.1, §4.2.1.2).

## What is new in 1.9.33

Only `chan_sofia.so` changes (the core gets the new version string), and there is nothing to configure. See
`CHANGES`.

**Presence as in `chan_sip`.**
- A presence watcher that lists `application/pidf+xml` in its `Accept` gets PIDF. Softphones subscribe with
  `Accept: application/pidf+xml, application/xpidf+xml` and got XPIDF, where an extension in a call is
  `<status status="inuse"/>`: those that read only `open` there showed it as disconnected while it was in a call. The
  format is now chosen over the whole `Accept` list in `chan_sip`'s order (`pidf+xml`, `dialog-info+xml`,
  `cpim-pidf+xml`, `xpidf+xml`; no `Accept`: `pidf+xml`, RFC 3856 §6.5). In PIDF an extension in a call is
  `<basic>open</basic>` with the activity `busy`.
- A presence or dialog (BLF) `SUBSCRIBE` and its refresh are answered `200 OK`, not `202 Accepted` (RFC 6665 §8.3.1
  deprecates 202 for `SUBSCRIBE`). `REFER` and `MESSAGE` keep their `202`.

## What is new in 1.9.32

Only `chan_sofia.so` changes (the core gets the new version string), and there is nothing to configure. See
`CHANGES`.

**A PBX at a static address presents its extensions' calls under their own names.**
- A PBX validated by its static address may send the calls of its extensions with each extension's account in
  `From`, when the extensions are accounts of the same `accountcode` whose host is where the calls to them are sent
  (for example a registrar they register with). Only a `host=dynamic` account named in `From` was taken from such an
  address; an account with a static host was taken as the PBX's own account, so every call came out with the PBX's
  extension, name and caller ID.
- Now a valid address of another account with the same, non-empty `accountcode` (its static host and port, any port
  with `insecure=port`, or a registration that has not lapsed) makes the request the named account's, whatever its
  host. The `secret` of a static account is still never used for what reaches the PBX, an address of nobody is still
  refused, the exact address of an account of another `accountcode` still makes the call that account's, and a
  `type=peer` account is still not identified by its name in `From`. See [[Chan-Sofia]], "Who enters without a
  password".

**An account whose name is `%`-escaped in its URIs is found.** `sip:a%C3%B1o200@…` is the account `año200`: the user
part is decoded before the lookup in `REGISTER`, `INVITE` (the caller ID number too), `MESSAGE` and `SUBSCRIBE`, as
`chan_sip` does with `pedantic=yes` (RFC 3261 §19.1.4, §10.3 step 5). Such an account got `403` and its address was
banned after the fifth failure.

**A registration that binds clears its address from the blacklist, as in `chan_sip`.** The failures of one device
behind a shared address (an account that does not exist, a line with a wrong password) no longer lock out the good
accounts that register from it. An address already banned stays banned until its ban expires. See [[Chan-Sofia]],
"Blacklist".

## What is new in 1.9.30

Only the core (`gabpbx`) changes; the modules do not, and there is nothing to configure. See `CHANGES`.

**One recording per call: the one-touch record code only stops what it started (core).**
- The one-touch record code (`automon`, `*1` in `features.conf`) records the leg of the other party, while a
  recording the dialplan starts with `Monitor()` lives on the leg that runs the dialplan. So the called party pressing
  it stopped the dialplan's recording, and the calling party pressing it started a second recording of the same call.
- Now, when the call is already being recorded on either leg by anything other than the code, pressing it does nothing
  (`User hit '<code>' but the call is already being recorded on <channel>: nothing to do.`, verbose 4). A recording
  the code starts is marked with `TOUCH_MONITOR_ACTIVE` and is stopped when the same party presses it again.
  `automixmon` is not affected. A recording the dialplan starts can no longer be stopped with the code.

**`BRIDGE_START_APP`: an application run when the call is answered (core).** Set on the calling leg before `Dial()`
or `Queue()` (`Set(BRIDGE_START_APP=Application|arguments)`), it runs once on that leg when somebody has answered and
the legs are about to be joined, with `BRIDGEPEER` set and before `AUTO_MONITOR` is read. See [[PBX-and-Bridges]],
"Running an application when the call is answered".

## What is new in 1.9.29

Only the core (`gabpbx`) changes; the modules do not, and there is nothing to configure. See `CHANGES`.

**Recordings made from a WebRTC phone sending Opus are no longer noise (core).**
- A WebRTC leg is answered with every codec both sides have (Opus, A-law, G.722), and RFC 3264 section 6.1 requires
  us to receive any of them. An application that records (voicemail messages and greetings, `Record` with a silence
  limit) asks the channel for signed linear, and the core picked A-law, the cheapest source, for the read
  translator, while the phone sends Opus. Each Opus frame went into the A-law decoder, which read 960 bytes for 20 ms:
  the packet and whatever was left in the RTP buffer. The file was noise about six times longer than the recording.
- Now a voice frame in one of the channel's codecs that the read translator does not start from rebuilds the read
  path, from that codec to the format the reader asked for (`__ast_read`, as `ast_set_read_format_path()` in later
  Asterisk versions). Only a frame in the translator's own codec is translated, and a frame already in the read
  format (one that `Answer` read while waiting for media and put back) is no longer dropped as incompatible.
- A call between a WebRTC phone and another phone now hands the bridge the WebRTC leg's audio already in the bridge's
  format, instead of making the other leg change its write format (`Codec mismatch … setting write format`).
- A greeting or a message recorded from a WebRTC phone before the upgrade is still noise in its file: record it
  again. See [[WebRTC]], "Opus passthrough".

The project `README.md` is now short; the full catalogue stays in [[Features]] and [[Chan-Sofia]], and the standard
behind each security check is in [[Security]].

## What is new in 1.9.28

Only `chan_sofia.so` changes (the core gets the new version string), and there is nothing to configure. See
`CHANGES`.

**Call forwarding set on the phone works (chan_sofia).**
- A phone with call forwarding answers the INVITE with a redirection (usually `302 Moved Temporarily`) whose
  `Contact` is the new destination. `chan_sofia` ended the call as busy, so the forwarded call never happened;
  `chan_sip` follows it. Now it is followed too (RFC 3261 sections 8.1.3.4 and 21.3.1 to 21.3.3).
- The user part of the `Contact` is called through the dialplan, in the context of the account that redirected
  (`Local/<user part>@<context>`, or `FORWARD_CONTEXT`). The host of the `Contact` is never called: a call only goes
  to a declared peer, and what a phone may reach is what its context allows. `promiscredir` is read and unused.
- The caller gets `181 Call is being forwarded` and the forwarded call a `Diversion` header. Dial's option `i`, a
  `305`, a `tel:` URI or a user part that cannot be an extension keep the old result (busy). An extension already
  dialed in the call is not dialed again, so two phones forwarding to each other do not loop.
- An account with several phones ringing at once: a redirection from one does not stop the others; it is followed
  when the call ends with a `3xx` as its best response (RFC 3261 section 16.7).

**The `Diversion` header is read with its display name and its reason (chan_sofia).** A `Diversion` with a quoted
display name was ignored whole, and `reason=` was never read, so every redirection came out as `unconditional`
(RFC 5806 section 4).
See [[Chan-Sofia]], "Call forwarding set on the phone".

## What is new in 1.9.27

Only `chan_sofia.so` changes (the core gets the new version string), and there is nothing to configure. See
`CHANGES`.

**A request enters without a password only from a valid address of its account (chan_sofia).**
- The `From` of an INVITE names its caller, and whoever sends the request writes it (RFC 3261 section 26.1.1). An
  account with `insecure=invite`, or with no `secret`, was taken by that name alone, from any address, as in
  `chan_sip`.
- A request now enters without a digest only from a valid address of its account:
  - the address and port of its static host, or of a registration that has not lapsed (every registered device
    counts, not only the last one);
  - any port of that address only with `insecure=port`;
  - or, for a `host=dynamic` account, such an address of another account with the same `accountcode`.
- From the exact address of another account the call is that account's. From any other address a `host=dynamic`
  account that has a `secret` answers its digest and enters (a device that moved, or whose NAT port changed); one
  with no `secret` gets the answers of a name that is not an account.
- An account with a static host (`host=<address>` or `host=<name>`) enters only from its host: its `secret` is never
  used for a request that reaches the PBX, so from anywhere else even the right password is refused. It still
  answers the challenge of that host when the PBX calls it.
- This holds for every account. `insecure=invite` is read and decides nothing: a registered phone is no longer
  challenged on every call from where it registered, and no account is taken by its name from elsewhere.
  `force_invite_auth=yes` still asks every INVITE for a digest.
- A call whose `From` is a caller ID is taken by its address: the account that has exactly that address, and
  never any account that merely shares the IP. A phone that registers several accounts from one address and port
  is the account its `From` names.
- After a restart, the registration stored for an account counts until the device registers again.

**A `host=dynamic` account registers only with its secret (chan_sofia).**
- An account with neither `secret` nor `md5secret` registered with its name alone, as in `chan_sip`: anybody could
  register as it and receive its calls. Its REGISTER now always gets the answers of a name that is not an account,
  and counts for the blacklist. An account found by its address (`host=<address>`) needs no secret and never
  registers.

**A digest is good once (chan_sofia).**
- A nonce was good for `nonce_ttl_seconds` for any number of requests: a captured REGISTER or INVITE could be sent
  again, the REGISTER with another `Contact` (the digest does not cover it, RFC 3261 section 26.4.1).
- A nonce now answers one request (RFC 7616 section 5.5); the next gets `401` with `stale=true` and the device
  answers again by itself. The refresh a phone sends (the same REGISTER again) is accepted with no extra message.
  The nonce is bound to the address it was given to. Answers with `qop` and without it are both accepted.

**A call goes only to a declared peer (chan_sofia).**
- A dial target that names no peer of `sofia.conf` or of the realtime table (a host name, an address,
  `user:secret@host`) is refused and no INVITE leaves: `Sofia: call to '<target>' refused: it is not a declared
  peer`, DIALSTATUS `CHANUNAVAIL` (`CONGESTION` when the realtime database did not answer). `chan_sip` calls such a
  target as a host.

**A `sip reload` with `sip_capture_address` set could abort the process (chan_sofia).** The capture settings were
applied from two threads at once; they now go to the SIP stack's own thread only.

Also: a REGISTER that passes its authentication from an address none of the account's live registrations has is
logged (`REGISTER as '<account>' from a new address ...`), and the `permit`/`deny` rules of a realtime row are
applied from the widest network to the most specific one, whatever the order of the columns. The verbose line with
the codec of every inbound leg is gone (the codec stays in `sip show history`).
See [[Chan-Sofia]], "Who enters without a password".

## What is new in 1.9.26

Only `chan_sofia.so` changes (the core gets the new version string). See `CHANGES`.

**One audio codec per inbound leg.** On an inbound leg that is not WebRTC the codec is the first one of the caller's
offer that the account allows (RFC 3264 §6.1), and every SDP of that leg names only that codec. Before, the answer
listed every common codec and the PBX could send in any of them: a prompt stored in Opus went out as Opus to a caller
that had chosen G.711, which dropped it.

**Less transcoding.** When the called leg answers on another codec that the caller also offered, a caller not yet
answered is answered with that codec, and a caller already answered (IVR, queue, early media) gets one re-INVITE to
it. Refused, the call goes on transcoded. WebRTC legs are answered as before.

**An account's `allow=` limits the calls it places too**, as in `chan_sip`; an account without `allow=` has the list
of `[general]`. Check accounts whose devices offer only a codec missing from their `allow=`: they now get `488`.
See [[Chan-Sofia]], "Which audio codec a call uses".

## What is new in 1.9.25

Install Sofia-SIP `v2.1.1` first; then `chan_sofia.so` and `gabpbx` change. See `CHANGES`.

**The listeners follow the network as it changes (Sofia-SIP 2.1.x).**
- With `bindaddr=0.0.0.0` there is one socket per transport, bound to the wildcard address. An interface created
  later, a second address on an interface, an address that changes, or tunnels that share a local address are
  served at once, with no restart.
- A response leaves from the address its request was sent to (RFC 3581 §4). A request to a registered device leaves
  from the address the device registered to, and its `Via` names it.
- `bindinterface=eth0[,tun0]` takes only what arrives on the named interfaces, matched by name each time. See
  [[Chan-Sofia]].

**IPv6.** `bindaddr=::` serves IPv4 and IPv6 together, as in `chan_sip`, over UDP, TCP, TLS, WS and WSS, with media
relayed between an IPv4 leg and an IPv6 leg. With `bindaddr=0.0.0.0` nothing changes. IPv4 access rules never apply
to IPv6 sources: add `deny=::/0` where a list must stay closed. The core now applies every rule of a list that mixes
IPv4 and IPv6 rules (only the first rule's family was applied).

**A phone whose connection is up can be pushed first, and its INVITE held until it registers
(`push_voip_live` / `push_fcm_live = hold`, RFC 8599 §5.6.2).**
- Some phones keep their socket open while they cannot ring: an Android app with the screen off,
  or an iOS app frozen on a socket the NAT dropped.
- With `hold`, such a device is pushed and gets the INVITE on the binding of the REGISTER the push
  triggers, with the push's Call-ID. A device that cannot be pushed still gets the INVITE at once.
- Both options default to `no`, so behaviour is unchanged unless configured.
- A device that registers with `X-Device-ID` but without a push token asks for no push (RFC 8599 §5.6.1),
  as an iOS app running on a Mac does: its stored token is forgotten, and its INVITE goes at once on its
  connection. `sip push purge <peer> <device-id>` forgets one stored token by hand. See [[Chan-Sofia]].

**An MWI SUBSCRIBE to the voicemail number is accepted (chan_sofia).**
- A phone set to subscribe MWI to the voicemail number sends `SUBSCRIBE sip:*97@…` from its own account.
- chan_sofia used to look up the account by the `To` user, `*97`, and answer it as a wrong password. The
  phone's own credentials got 403, and its address was soon blacklisted with every phone behind it.
- The account is now the `From` user, as in `chan_sip` (RFC 3842 sections 3.7 and 3.12).

**A REGISTER whose digest `uri=` and Request-URI differ only by a port is accepted (chan_sofia).**
- PBXs that register to a non-default port answer a stale-nonce `401` with `REGISTER sip:pbx.example.com`
  and `uri="sip:pbx.example.com:5080"`.
- chan_sofia answered `400` and counted it toward the blacklist. The PBX stopped registering, and the
  address of several PBXs behind it was soon blocked.
- For a `REGISTER`, a port on one side only is no longer a mismatch (RFC 3261 sections 10.2 and 22.4).
  Scheme, user and host still have to agree, and other methods keep the full comparison.

**Outgoing INVITEs carry the registered Contact parameters and our port in the `From`, as in `chan_sip` (chan_sofia).**
- A 3CX trunk registered to a non-default port answered `403 "Caller is not identified"` to a call to
  `SIP/<peer>`. It was accepted once the INVITE carried both of these, as `chan_sip` sends them.
- A binding used to be stored as `sip:user@host:port`, dropping parameters such as `rinstance`.
  - The Request-URI and the `To` of a call to `SIP/<peer>` now carry them (RFC 3261 section 16.6), except
    `transport` (taken from the real transport) and `maddr`.
  - The `200` to a REGISTER lists them too.
  - A call to `SIP/<exten>@<peer>` carries none, as before.
- The `To` of an outgoing INVITE now puts the URI in angle brackets, so its `;parameters` stay URI parameters
  (RFC 3261 section 20.10).
- The `From` is `sip:<user>@<host>[:<port>]`. The port is the one of `fromdomain=host:port`, or else ours, and
  only when it is not the transport's standard port. `fromdomain=host:port` no longer comes out as
  `[host:port]`.

## What is new in 1.9.24

**An inbound call from a phone behind NAT is no longer cut at its first session refresh.**
- When such a phone does not do session timers, GABPBX refreshes the session at half its interval (30 minutes with
  the default 3600 s). The SIP stack sent that refresh, and the BYE after it failed (RFC 4028 §10), to the phone's
  private Contact, so the call ended there.
- Every request of such a dialog now goes to the address the INVITE came from, over its transport, as `chan_sip` does
  with `nat=` (peers with `nat=force_rport`/`comedia`, or WS/WSS; an INVITE straight from the device). A call through a
  proxy is unchanged. Only `chan_sofia.so` changes. See `CHANGES`.

## What is new in 1.9.23

**An iPhone can be pushed even when its connection is up (`push_voip_live`, off by default).**
- iOS suspends an app in the background while its socket stays open, so the INVITE waits unread and the phone does
  not ring. With `[general] push_voip_live = yes` a device with an APNs VoIP token gets the VoIP push besides its
  INVITE, with the INVITE's Call-ID (RFC 8599 §5.6.2: push unless the proxy knows the UA is awake). Android devices
  with a live binding are not pushed.
- A refusal from that iPhone ends the call at once; if its flow was dead, the call waits up to `push_wait` for it to
  come back on a new connection.
- Turn it on when the app in use handles a push whose CallKit entry the INVITE already made. See [[Chan-Sofia]] and
  `CHANGES`.

## What is new in 1.9.22

**503 when the account database is down, SDP lines kept across re-INVITEs, re-INVITEs never lost.**
- An account that could not be read because the realtime database was down was answered as if it did not
  exist (401, then 403 and a blacklist count: a softphone stopped for good). The realtime engines now report
  a lookup that could not run and chan_sofia answers `503 Service Unavailable` with `Retry-After` (RFC 3261
  §21.5.4, RFC 5626 §4.2.1) to REGISTER, INVITE, MESSAGE and SUBSCRIBE, with no blacklist count; new
  `[general] realtime_retry_after` (default 20).
- A plain-SIP SDP answer has exactly the offer's m= lines, in order, the declined ones at port 0 (RFC 3264
  §6); our later offers keep the session's lines and add new streams at the end (§8).
- A hold, a resume, a connected-line update or a session refresh that finds another re-INVITE in flight waits
  for its turn instead of being lost; a 491 is retried for every purpose (RFC 3261 §14.1); a refused session
  refresh gets one more attempt before the session may expire (RFC 4028 §10).
- The core, `res_config_pgsql.so`, `res_config_sqlite3.so` and `chan_sofia.so` change together: install the
  four, the core first. See [[Chan-Sofia]] (*Realtime*, *SIP Protocol Coverage*) and `CHANGES`.

## What is new in 1.9.21

**`[general] t38pt_udptl` applies to every peer, as in `chan_sip`.**
- Before, chan_sofia read `t38pt_udptl` and `t38pt_usertpsource` only per peer, so the key in `[general]` did nothing.
- Now it is the default of every peer, from the file or realtime; a peer's own key overrides it, and an empty
  realtime column keeps the default.
- With the 1.9.20 T.38 negotiation, one `t38pt_udptl = yes,redundancy` in `[general]` accepts T.38 from every peer.
- See [[Chan-Sofia]] (*Fax And T.38*) and `CHANGES`.

## What is new in 1.9.20

**Several phones on one BLF, T.38 negotiated like `chan_sip`, directmedia never loses a move.**

- **BLF and presence.** Two devices of one account can now watch the same extension: each subscription is kept per
  device and event package. A device is identified by its `+sip.instance`, or else by its transport, source and
  Contact.
- **Peer T.38 offers.** A peer's T.38 offer waits for the fax application or the other leg, as with `chan_sip`. It
  gets `200` with the image answer when they take it, and `488` on a refusal or after 5 s.
  **Deployment note:** a peer without `t38pt_udptl=yes` now gets `488` at once for a live T.38 offer.
- **End of a fax.** The audio comes back when a fax ends, with RFC 3264 m= line handling.
- **Directmedia and glare.** A directmedia move asked for while a re-INVITE is in flight is offered as soon as that
  re-INVITE completes. A re-INVITE answered `491` is retried after the RFC 3261 §14.1 delay.

See [[Chan-Sofia]] (*Fax And T.38*, *Presence and BLF*) and `CHANGES`.

## What is new in 1.9.19

**Static trunks are qualified, and a multihomed host sends from the right address.** A peer with a
fixed `host=` and `qualify=yes` was never probed and stayed `UNKNOWN`; now, as with `chan_sip`, it is
probed at the address its INVITE goes to, and a call to one whose probe got no answer at all is
refused at once (`CHANUNAVAIL`) so the dialplan moves on; a late answer, an `outboundproxy` or a
`408`/`503` from the far end never refuses a call. The Sofia-SIP library moves to `v2.0.5`: on a host
with several addresses (a VPN tunnel, a second network) every request now leaves from the address the
route picks, as with `chan_sip`, instead of the first local address. See [[Build-and-Installation]]
and `CHANGES`.

## What is new in 1.9.18

**push_log stays bounded.** chan_sofia now purges its `push_log` table by itself, whatever
`push_sender` says: every night at `push_log_purge_time` (default 04:00, local time) it removes
the rows older than `push_log_retention` days (default 7; 0 keeps them all), on its own database
lane and in steps of at most one day of rows. A failed night is reported and tried again the next
one; `sip show push` shows the plan. `res_config_sqlite3`'s realtime delete now takes an operator
in the field name. See [[Chan-Sofia]] and `CHANGES`.

## What is new in 1.9.17

**A stop is never lost.** `systemctl stop gabpbx` could hang until systemd killed the process 20 s
later, on any box, once any child process (a fax or mail script, a push script, MixMonitor, AGI)
had exited since the start: the main thread's signal loop blocked on its wake-up pipe after an
interrupted poll and the next stop's token fed that read instead of the flag check. The loop now
checks its flags after every poll and reads the pipe only when the poll reported data. DEBUG_THREADS
builds no longer wedge at start-up. See `CHANGES`.

## What is new in 1.9.16

**The re-register push goes when each phone's registration is due, and survives a restart.**
Every device with an FCM push token gets a silent re-register push about two minutes before its
registration ends, scheduled from the stored tokens, so a restart loses none and those that fell
due while gabpbx was down go out within two minutes of the start; never to an APNs VoIP token. A
parked push call cut by a crash or a killed stop is cancelled on the Android phones at the next
start. `auth_algorithms` defaults to `md5` again; a peer's address follows a device that stays
when another leaves; presence `NOTIFY`s go to the source of their `SUBSCRIBE`; a `SUBSCRIBE`
inside a call's dialog gets `403 Dialog sharing not supported`; a registration seeded from the
realtime row lapses; no RTCP while a leg's media go direct or during T.38 without audio. See
[Chan-Sofia](Chan-Sofia) and `CHANGES`.

## What is new in 1.9.15

**One answer for every request that cannot authenticate, and a phone that does not answer is not
rung.** A name that is not an account, an address the account's `deny`/`permit` refuses and a
`REGISTER` for a static account now get exactly the answers of a wrong password — `401`, then
`403` — for `REGISTER`, `INVITE`, `MESSAGE` and `SUBSCRIBE`, with the same blacklist counting, so a
scan cannot tell which accounts exist; `alwaysauthreject` always takes its default and
`allowguest` admits no unknown caller. A call to a phone whose qualify went unanswered is refused
at once with cause 20, and any final answer to `OPTIONS` counts as alive. `SUBSCRIBE` and `NOTIFY`
carry a `Contact`; a realtime peer is called at its stored registration only while it can still
be current; a peer's larger `session-minse` gets `422` and an accepted `Session-Expires` is never
raised; a leg's media stop at hangup, also during a transfer's deferred `BYE`. Only
`chan_sofia.so` changes. See [[Chan-Sofia]]; the binary packages are on the
[GitHub release](https://github.com/garacil/gabpbx/releases) with `SHA256SUMS`.

## What is new in 1.9.14

**Calls end when the SIP session ends, and survive what should not end them.** A refused
re-INVITE no longer hangs up an answered call unless the response ends the dialog; session
refreshes are an `UPDATE` without SDP (when the peer allows it) or a re-INVITE with the current
SDP; the `2xx` to our own re-INVITE is acknowledged at once on NAT and WebSocket legs. A late SRTP
packet (a Wi-Fi/mobile handover) no longer re-creates the SRTP session and kills the audio, and a
duplicate one is discarded instead of played as noise — new `rtp.conf` option
`srtpreplayprotection`, default `yes`. A session the stack ends by itself (a `2xx` never ACKed,
an expired session timer, a reliable provisional never PRACKed) now ends the channel. Plain and
SDES audio legs get RTCP; `[general] session-minse` reaches the stack; the digest nonce no longer
reveals which accounts exist; `defaultip=` is used once an expired registration is gone; a reload
that makes a dynamic peer static drops its registrations. **`res_srtp.so` and `res_rtp_gabpbx.so`
must be upgraded together.** See [[Chan-Sofia]]; the binary packages are on the
[GitHub release](https://github.com/garacil/gabpbx/releases) with `SHA256SUMS`.

## What is new in 1.9.13

**An Android phone woken by push stops ringing when the call ends.** On Android the call push
shows the incoming-call card by itself. When the app cannot register again (some vendors stop
the background work that does it), the phone never gets the INVITE nor the CANCEL, and the card
and a connected headset kept ringing after the call was over. Every pushed Android device that
did not get the INVITE now receives an FCM `call_cancel` with the same `uuid` and a reason
(`cancelled`, `answered_elsewhere` or `timeout`), from the native sender and from the script
sender (`send_push_cancel.py`). A cancelled device is pushed again when a redial or a waiting
call needs it. A call parked by the no-answer guard is now released as soon as the caller hangs
up. See *Mobile Push Wake-up* in [[Chan-Sofia]]. The binary packages are on the
[GitHub release](https://github.com/garacil/gabpbx/releases) with `SHA256SUMS`.

## What is new in 1.9.12

**Calls answered after a push wake-up have audio.** A call to an extension whose only devices
were asleep and reachable by push rang the woken phone and was answered, but nobody heard
anything: the branch sent to that phone offered `0.0.0.0` as our media address (in the SDP `c=`,
the ICE candidate, `From` and `Contact`), so no ICE, DTLS or SRTP could start. Each branch now
resolves our address toward its own contact. A peer with any live binding was not affected. See
*Mobile Push Wake-up* in [[Chan-Sofia]].

1.9.12 is also the first release with its **binary packages** published: `.deb` for Debian 12
and 13 and Ubuntu 22.04 and 24.04, `.rpm` for RHEL 9 and its rebuilds, on the
[GitHub release](https://github.com/garacil/gabpbx/releases) with `SHA256SUMS`. See *Binary
packages* in [[Build-and-Installation]].

## What is new in 1.9.11

The release that introduced the **binary packages** (first published with 1.9.12): `.deb` for
Debian 12 and 13 and Ubuntu 22.04 and 24.04, `.rpm` for RHEL 9 and its rebuilds (AlmaLinux, Rocky
Linux), each built and tested in its own distribution. Building there found two bugs, both fixed;
nothing changes in `chan_sofia` since 1.9.10.

- **`app_voicemail` no longer writes one byte past a buffer for each mailbox.** The full mailbox
  name had no room for the `@` between mailbox and context. Most builds overwrote that byte
  silently; Ubuntu 24.04's `_FORTIFY_SOURCE=3` caught it and aborted the start.
- **The tree builds with GCC 11 to 14.** The bundled editline got an option only GCC 14 knows, so a
  clean build failed on Debian 12, Ubuntu 22.04 and 24.04 and RHEL 9, and a fixed `-march=native`
  that tied it to the build CPU.

## What is new in 1.9.10

`chan_sofia` keeps closing the gaps with `chan_sip` found on real calls. Directed pickup and group
pickup work on `chan_sofia` devices, whose channels are now named as `chan_sip` names them; a phone
woken by a push shows the caller's number instead of its own extension; a caller who hides their
number stays hidden everywhere, and a visible caller is never hidden by the called peer's
`callingpres=`; voicemail NOTIFYs carry a `Contact` and a valid `Message-Account`; realtime queue
members show up on the AMI. One restart. Full notes in `CHANGES`.

- **Directed pickup finds `chan_sofia` devices.** `PickupChan(SIP/<device>)` looked for a
  `SIP/<device>-` prefix and never found a channel named after the device alone. It now takes the
  exact name first, then `<name>-<suffix>`, and never uses a name as a bare prefix (`SIP/bob-2` does
  not take `SIP/bob-20`). See *Channel names and call pickup* in [[Chan-Sofia]].
- **The `features.conf` `pickupexten` picks up a call of your pickup group**, as with `chan_sip`,
  instead of getting a `404` from the dialplan.
- **Channels are named `SIP/<device>-<8 hex>`**, the matched or dialled peer plus a per-call serial,
  so two calls of one device no longer share a name and everything that finds the device from a
  channel name gets the right one. **Behaviour change:** match `SIP/<peer>-` rather than the exact
  `SIP/<peer>`, as with `chan_sip`.
- **The push shows the caller.** A phone woken by a push showed its own extension as the caller,
  because the payload was read from the outgoing leg's caller id, where `Dial` stores the dialled
  extension. `caller` and `callerName` now carry the calling party's number, the user of the
  INVITE's `From`. See *Mobile Push Wake-up* in [[Chan-Sofia]].
- **Hidden numbers stay hidden, visible ones stay visible.** The restriction now follows the
  caller's own presentation (the connected line), as in `chan_sip`: a hidden caller is `anonymous`
  in the `From`, PAI/RPID, `Contact` and push, and `callingpres=` applies to calls *from* the peer
  only. **Behaviour change:** a peer's `callingpres=prohib` no longer hides calls to it. See
  *Identity Headers* in [[Chan-Sofia]].
- **Every voicemail NOTIFY carries a `Contact` and a valid `Message-Account`**, built as `chan_sip`
  builds them, so devices that required the `Contact` (RFC 3265 §7.1) accept it. See *What every MWI
  NOTIFY carries* in [[Chan-Sofia]].
- **Realtime queue members announce themselves on the AMI** (`QueueMemberAdded`,
  `QueueMemberRemoved`, `QueueMemberPaused`), and `QueueStatus` lists every realtime queue.

## What is new in 1.9.9

`chan_sofia` keeps closing the gaps with `chan_sip` found on real calls. A caller the dialplan has
already answered (a menu option, a ring group, a queue, a transfer) hears ringback while the callee
rings, `Busy()` and `Congestion()` after `Answer()` play their tones, and the transferee of a
semi-attended transfer hears ringback too; a peer that is not `host=dynamic` can no longer
register; a call forked to several devices keeps ringing the live one, stops them all on a 6xx and
waits for a device woken by push; browsers get a complete BUNDLE offer, an unchanged SSRC when the
far end switches its source, and the full certificate chain over WSS. Set `country=` in
`indications.conf` for local tones; one restart. Full notes in `CHANGES`.

- **A call to a browser offers a complete BUNDLE.** The first INVITE to a WebRTC endpoint now carries
  the audio's ICE/DTLS lines in the bundled video and DataChannel sections too (RFC 8843 §7.1.3, JSEP
  RFC 9429 §5.8.3). Without them a strict browser refused the whole offer, so it could answer no
  incoming call, and another declined the DataChannel whenever video was offered. See *BUNDLE and
  m-line handling* in [[WebRTC]].
- **A dead binding no longer stops a call to the account's other devices.** A forked call ended as
  soon as the branches sent so far had failed, so a binding that failed at once (a browser tab
  closed while its registration was still valid, a DNS error) ended the call before the next, live
  device was called. The fork now waits until every branch has been sent. See *When an outbound
  call fails* in [[Chan-Sofia]].
- **A woken device can still take a call whose live devices failed first.** When an account has
  some devices registered and others asleep behind a push token, the call rings the live ones and
  wakes the others. If the only live binding failed at once (a dead connection), the call ended
  before the woken device could join, and the push woke it for a call that was already over. The
  call now waits for the woken devices, at most `push_wait` (default 24 s) and no longer than it
  takes all of them to join. A `4xx`/`5xx` from the live device no longer ends such a call at once
  either; a `6xx` still does. See *Mobile Push Wake-up* in [[Chan-Sofia]].
- **A push wake-up no longer adds a branch to a call that is being ended.** A device woken while
  every branch of its call had already failed could still be appended and ring for a call that was
  over. A fork takes no new branch once the end of its call has been decided or a `6xx` has been
  received.
- **Declining on one device stops the ringing on all of them.** When one device of a forked call
  answered `603 Decline` or `600 Busy Everywhere`, the others went on ringing until they answered or
  the `Dial` timeout ran out, and the decline was lost (`NOANSWER`). The other devices are now
  cancelled at once, with the `6xx` in a `Reason` header, and the caller gets the `6xx`
  (`DIALSTATUS=BUSY`) as soon as they have stopped (RFC 3261 §16.7 step 5). A device that answers
  in that same instant still gets the call. Phones that send `603`/`600` from a reject or
  do-not-disturb key now stop every device of the account. See *When an outbound call fails* in
  [[Chan-Sofia]].
- **No `Cannot connect` warning for a peer with no address yet.** A call to an unregistered
  `host=dynamic` peer without `defaultip=`, or to a `host=` name that did not resolve, asked the
  kernel for a route to an empty address and logged `WARNING acl.c: Cannot connect` every time; a
  group dial logged one per unregistered member. The route query is now skipped and the same
  fallback address is used, so the call is unchanged and the log stays clean. See *Our address
  toward a peer* in [[Chan-Sofia]].
- **A call to an unregistered dynamic peer with no address is refused as `UNREGISTERED`.** A
  `host=dynamic` peer never registered (or unregistered), with no push wake-up and no
  `defaultip=`, was called at the literal host `dynamic`: the first call waited for the DNS failure
  and the next ones failed with a made-up response. It is now refused before any signalling with
  cause 20, as `chan_sip` does, and a peer whose bindings all expired gets the same cause. See *Our
  address toward a peer* in [[Chan-Sofia]].
- **A WebRTC caller no longer goes silent when the far end switches its audio source.** When the
  other side answers, plays an announcement and then bridges an agent without any SIP, its RTP
  changes SSRC; the WebRTC leg was given a new SSRC too, one its SDP never announced, and the
  browser played silence after the announcement. WebRTC legs now keep their SSRC (with a marker),
  as Asterisk `chan_pjsip` does on bundle legs. See *RTP timeouts and media bridging* in
  [[Chan-Sofia]].
- **WSS serves its full certificate chain.** When the cert directory had no `ca-bundle.crt`,
  `chan_sofia` linked it to the chain-only CA file; WSS reads that file as its chain and sent the
  server certificate without its intermediate, which some clients reject (TLS was not affected).
  `ca-bundle.crt` is no longer created, so WSS takes the full chain from `wss.pem` (the real
  certificate), and a link to the CA file left by an earlier version is removed at startup. A
  `ca-bundle.crt` of your own is not touched. See *TCP And TLS Listener Configuration* in
  [[Chan-Sofia]].
- **A caller answered before the Dial hears ringback.** When the dialplan answered the call first
  (a menu option that dials an extension, a ring group, a queue, a transfer), the caller heard
  silence while the callee rang: `chan_sofia` tried to send a `180` into the established dialog
  instead of letting the core play the ring tone. It now does what `chan_sip` does: the core plays
  the tone zone's ring tone, and `Busy()`/`Congestion()` after `Answer()` play their tones too.
  Set `country=` in `indications.conf` for the local tones. See *Ringback and call-progress tones*
  in [[Chan-Sofia]].
- **The transferee of a semi-attended transfer hears ringback.** When an attended transfer
  completed while the target was still ringing, the transferred caller heard silence until the
  target answered. It now hears the ring tone, as with `chan_sip`. See *Transfers* in [[Chan-Sofia]].
- **A peer that is not `host=dynamic` can no longer register.** `chan_sofia` accepted a REGISTER
  for a fixed-host peer, and its calls then followed the registration instead of `host=`. It is now
  refused as in `chan_sip` (same log line; with `alwaysauthreject` the answers of an unknown peer),
  without banning the address. A device that must register needs `host=dynamic`. See *Registration*
  in [[Chan-Sofia]].

## What is new in 1.9.8

`chan_sofia` behaves as `chan_sip` does on trunks and calls. Outbound registration works with
registrars that challenge or that require `Expires`; the Request-URI decides the extension of an
incoming call; a failed outbound call reaches the dialplan as `BUSY`, `CONGESTION` or
`CHANUNAVAIL` with its Q.850 cause; voicemail lamps reach every device of an account; and H.264
video keeps its media format configuration. Nothing to configure except the opt-in `h264fmtp`
of `chan_sip`; one restart.

- **Outbound registration (`register =>`) works with registrars that challenge or that require
  `Expires`.** Every REGISTER now carries `Expires` (the line's `~expiry`, else `defaultexpiry`);
  some registrars answered `403 Forbidden` with `Warning: 390 Missing Expires` without it. A digest
  challenge is answered on the request that was challenged — before, the answer was queued behind
  it and never sent, so a challenged trunk stayed unregistered. A failed registration is retried
  every `registertimeout` (`403`/`404` give it up until the next reload, as in `chan_sip`), and
  `sip reload` registers the lines it adds or changes. The line takes the full `chan_sip` syntax,
  `[peer?][transport://]user[@domain][:secret[:authuser]]@host[:port][/extension][~expiry]`, so a
  provider whose SIP domain differs from the proxy of each line is registered as `user@domain`
  while the REGISTER goes to the proxy; the Request-URI no longer carries the user (RFC 3261
  §10.2). See *Outbound registration* in [[Chan-Sofia]].
- **The extension of an incoming call comes from the Request-URI, as in `chan_sip`**, not from the
  `To`. A call forwarded by another PBX (Request-URI = the new target, `To` = the number first called)
  now reaches the target, and the `404` for an unknown extension is decided on the Request-URI
  (RFC 3261 §8.2.2.1). A `register =>` line without `/extension` registers the Contact user `s`, as
  in `chan_sip`, so its incoming calls land on `s`. See *The extension of an incoming call* in
  [[Chan-Sofia]].
- **A missing extension called by a matched peer no longer bans its address.** Only a guest INVITE
  (no peer matched) to an extension the default context lacks counts toward the blacklist; before,
  five calls from a trunk to a missing extension banned the trunk's address for `blacklist_ban`
  minutes, and spoofing that address over UDP could get it banned on purpose. See *Blacklist* in
  [[Chan-Sofia]].
- **The blacklist documentation says what a locked address receives.** Its new requests are dropped
  before authentication, routing and the dialplan, but the SIP stack still answers each one (an
  `INVITE` gets `480`, other pending requests `500`, `OPTIONS` `200`); the previous text promised a
  silent drop. See *Blacklist* in [[Chan-Sofia]].
- **`${SIPDOMAIN}` is set on incoming calls, as in `chan_sip`**: the host of the Request-URI, without
  its port. A dialplan rule that tests it (for example, calls addressed to a private `10.x` address)
  now matches. See *The extension of an incoming call* in [[Chan-Sofia]].
- **A presence/BLF `SUBSCRIBE` watches the extension of its Request-URI, as in `chan_sip`**, not the
  `To` user; the `To` still names the `entity` of the NOTIFY body. See *Presence and BLF* in
  [[Chan-Sofia]].
- **An outbound call to a peer with `host=<name>` offers the real address, not `0.0.0.0`.** Our
  address for the SDP and the `Contact` is worked out toward the address the name resolved to, as in
  `chan_sip`; before, with `bindaddr=0.0.0.0`, the INVITE offered `c=IN IP4 0.0.0.0` and a `Contact`
  at `0.0.0.0`, and providers answered `488 Not Acceptable Here`. Peers with an IP literal are
  unchanged. See *Our address toward a peer* in [[Chan-Sofia]].
- **A failed outbound call reaches the dialplan as with `chan_sip`.** A `486 Busy Here` (and `600`,
  `603`) is now `DIALSTATUS=BUSY`, `503`, `480` and other server errors `CONGESTION`, and
  `${HANGUPCAUSE}` carries the Q.850 cause of the status, or of a received `Reason: Q.850` with
  `use_q850_reason=yes`. Before, every failure was `CHANUNAVAIL` with no cause, so a busy
  destination looked unreachable. A call forked to several devices reports the best response of
  its branches (RFC 3261 §16.7). See *When an outbound call fails* in [[Chan-Sofia]].
- **Voicemail MWI reaches every device of an account.** A mailbox change now notifies every
  unexpired registered contact, each over the transport it registered through, not only the last
  device that registered; an inbound `message-summary` SUBSCRIBE is answered (it never was) and
  lives only for the Expires it was granted (RFC 6665 §3.1.1).
- **H.264 video keeps its `a=fmtp` configuration.** `chan_sip` negotiates and relays it with
  `h264fmtp=yes` (RFC 6184 §8.1, §8.2.2), so a video door phone that only works in
  packetization-mode 1 gets video; `chan_sofia` reads it where the Sofia-SIP parser keeps it and
  relays it to both legs.

## What is new in 1.9.7

A memory release. The Sofia-SIP handle the stack creates for every incoming request is now
released the moment `chan_sofia` has queued its final response; before, five kinds of request
kept it for the life of the process. Nothing to configure; one restart.

- **Every REGISTER over udp leaked its handle** — the 401 challenge and the 200 OK alike, about
  2 KB each, 100 MB per 48 000 REGISTERs, so a registrar's memory grew with its registrations and
  an unauthenticated flood could grow it from outside. The handle is now destroyed in one place
  right after the response is queued, unless something owns it: the flow watch of a
  tcp/tls/ws/wss binding, or the delayed challenge timer of a User-Agent-lock rejection, which
  destroys it once the 401 has left.
- **Out-of-dialog INFO, REFER and NOTIFY, and an INVITE rejected before it becomes a call, leaked
  theirs too** — REFER, NOTIFY and INVITE with a dialog leg attached. All reap the handle behind
  the queued response through one guarded helper that never touches a handle bound to a live
  dialog.
- Verified on a live registrar: the handle count stays flat under REGISTER floods of both kinds
  and under out-of-dialog INFO, REFER and NOTIFY; two consecutive 48 000-REGISTER storms leave
  memory at the same level; the replies on the wire are unchanged and no 500 is produced.
- **A NOTIFY that matches no subscription is answered 481** (RFC 6665 §4.1.3), not 200; an
  out-of-dialog INFO keeps its 200, as RFC 6086 asks nothing of the receiver.
- **`SofiaMessageSend` and `astBridge` are in the XML documentation** — `manager show command
  SofiaMessageSend` and `core show application astBridge` answer, and the two start-up warnings
  about them are gone.
- **PostgreSQL realtime cache: reference-counted entries, and a status command that no longer
  crashes.** Readers no longer hold a global mutex while they consume a cached result; a clear
  racing a lookup keeps the counters coherent; `realtime show pgsql status`, which read one slot
  past the connection pool and could kill the process, stops at the last slot; the default
  `max_items` is 200000 with one bucket per entry; and a caller that finds all 31 pooled connections
  busy now sleeps until one is handed back, instead of spinning a core with the pool lock held;
  escaping and the status command borrow connections too, and unloading the module stops the
  invalidation listener and closes the pool.
  See [[PostgreSQL-Realtime-Cache]].
- **The REGISTER log no longer repeats itself** (on `main` since 1.9.1): one `NOTICE` per account,
  then only when the source IP or the `User-Agent` changes; the rest goes to `debug`. See
  *Registration Outcome Logging* in [[Chan-Sofia]].

## What is new in 1.9.1

A maintenance release. A phone woken by a push notification now sees who is calling, and the
per-device registration events a monitoring consumer relies on are correct.

- **The push wake-up that assists a ringing call names the caller.** When an account has
  push-only devices alongside registered ones, the registered ones ring straight away and the
  sleeping ones are woken with a notification carrying the same Call-ID, so a woken device can
  join the same call as an extra branch. That notification was built with the placeholder
  `assist` in both of its caller fields, and those are the two fields the payload delivers to
  the device, so a phone woken this way announced the call as coming from `assist`. The identity
  now comes from the channel, from the same place and under the same lock the parked-call push
  already uses, with the number falling back to `unknown` and the display name to the number.
  The push log still records these wake-ups under the reason `assist`, which is what
  distinguishes them from a parked call in `sip show push`.

- **A binding whose socket closes is reported as a device.** When a ws/wss/tcp/tls registration's
  connection closes, `chan_sofia` emits `PeerStatus: RegisterExpired` with `Cause: Flow closed`,
  `RegContact`, `InstanceId` and `ContactsRemaining` (which can be 0). Before, the binding was removed
  silently, so a consumer keeping one entry per device held it for ever; a browser softphone
  without `+sip.instance` then came back with a new Contact as a new device. The account-level
  `Unregistered` on a flow close stays gated by `flowclose_emit_unregister`.
- **`PeerStatus: Registered` carries the granted TTL.** `Expire` is now the same value as the 200 OK
  `Expires` (the Contact's `;expires=` parameter wins, RFC 3261 §10.3), not the request header: a SIP.js
  phone sending `Expires: 360` with `;expires=3600` was reported as 360 and expired by consumers 7 minutes
  after every refresh.
- **Only udp and tcp on the SIP port.** The listener URL had no transport list, so the stack also bound a
  WebSocket listener on the SIP port and a plain SIP-over-TCP connection was answered `HTTP/1.1 400` at
  random; the URL is now `;transport=udp,tcp`, with ws/wss on their own ports. A restart is needed once.

## What is new in 1.9.0

GABPBX can now **record, play and convert `.opus` files**, and a recording taken from an
Opus call is **at the right level**.

- **Ogg Opus file format (`format_ogg_opus`, RFC 7845).** Standard `.opus` files carrying **native Opus packets**, as `format_g729` does for G.729: `Record`/`MixMonitor`/`Monitor` on an Opus leg store the packets **verbatim** (no decode, no re-encode); `file convert prompt.alaw prompt.opus` and back; `Playback` of a `.opus` prompt to an Opus endpoint is a **passthrough**, to any other endpoint the core builds `opus → slin → codec`. Headers, one packet per Ogg packet, 48 kHz granule positions, the end-of-stream page and the pre-skip (queried from libopus with `OPUS_GET_LOOKAHEAD`, not hard-coded) follow the RFC; files pass Xiph's `opusinfo` clean and decode with `opusdec` within 0.1 dB of the source. Needs `libogg` (`libogg-dev` to build, `libogg0` at run time; `./configure` must report `OGG=1`). See [[Codecs-and-Formats]].
- **Recordings from Opus calls at the right level.** `struct ast_filestream.lastwriteformat` was a 32-bit `int`; formats above bit 31 (Opus is bit 34, G.719 and SPEEX16 bits 32-33) truncated to 0, so `ast_writestream()` **freed and rebuilt the translation path — decoder and destination encoder — on every 20 ms packet**, and each packet was decoded as the first packet of a stream. A −15 dB input recorded at −26 dB to A-law/µ-law, −14 dB to GSM and −4.5 dB (clipping) to G.729. Live calls were never affected (the bridge uses the channel's read translator). The field is now `format_t`.
- **`ast_openvstream()` use-after-free.** The video-file lookup walked every bit up to the top of the video mask, which in this tree runs through the audio bits above 31: an Opus-native channel playing a prompt present as `.opus` had the audio file re-opened as a "video stream", `chan->stream` closed under `ast_streamfile()`, and playback continued on a freed filestream (SIGSEGV). Non-video bits are now skipped; the same latent path existed for `.g719`.

**Rebuild every module**: the filestream structure changed layout. Nothing changes on the SIP wire.

## What is new in 1.8.2

A **WebRTC client that changes network mid-call keeps the call**, and the media follows the
new path in **18.3 ms**, measured per packet on a real Wi-Fi → cellular handover.

- **Mid-call network mobility.** A client whose network disappears re-nominates its other candidate pair — ordinary ICE behaviour, needing no re-INVITE and no ICE restart. GABPBX was refusing those nominations, so media kept being sent to the interface the client had just left for the rest of the call.
- **`a=ice-lite` is now session-level.** RFC 8839 §5.3: *"'ice-lite' is a session-level attribute only"*. It was being emitted per media description, which is invalid.
- **`a=ice-options:ice2` is now advertised, and the peer's parsed.** RFC 8839 §4.2.1.5 and RFC 8445 §10 make it a MUST; without it a peer may assume obsolete RFC 5245 behaviour, so GABPBX was announcing itself as an old implementation while behaving as a current one.
- **A selected pair is kept distinct from the last authenticated check source.** RFC 8445 §12.1 allows any valid pair *before* nomination — that is what aims the DTLS handshake — but afterwards *"an agent MUST send data on those pairs only"*. A consent check (RFC 7675) is not a steering command. The previous selected pair survives an ICE restart (RFC 8839 §4.4.3.2).
- **The PRIORITY tie-break is gone.** RFC 8445 §8.1.1 sits under *Procedures for Full Implementations*; §7.3.2, which governs a **lite** agent, assigns the pair built from an accepted nomination an *"arbitrary priority"*, and §8.2 has no tie-break at all. The rule had no basis here and rejected precisely the nomination a handover carries — a host candidate giving way to a lower-priority server-reflexive one.
- **The DTLS record gate accepts any tuple authenticated in this session.** A client with two live interfaces sends its `ClientHello` from one while its checks arrive from another; gating on a single latched source dropped it, costing seconds of silence at answer even when nothing was moving.
- **Losing forked branches no longer look like missed calls.** The CANCEL carries `Reason: SIP;cause=200;text="Call completed elsewhere"` (RFC 3326 §3.1, `chan_sip` parity), and it is not gated behind `use_q850_reason`.
- **`lockuseragent` no longer locks an account out of its own registration.** It latched the first registrant's User-Agent and demanded an exact match thereafter — so a firmware bump, or a browser User-Agent longer than the 64-byte anchor, locked the peer out and fed the IP blacklist until it banned its own address. The allowlist is now the peer's `useragent` column as a comma-separated **prefix** list, empty meaning no restriction.

Behaviour for a non-ICE peer is unchanged. See [[Chan-Sofia]] and [[WebRTC]].

## What is new in 1.8.1

The mobile push notifications now leave from **inside the driver**, and a device can no
longer occupy two rows of the same account.

- **Native in-process push sender.** Waking a sleeping phone used to fork a helper script per device per call: a fresh TLS handshake to Apple every time, interpreter start-up, and the sends serialised one child at a time — **1341 ms per notification** measured in production. `chan_sofia` now runs **one bounded queue and one event-driven thread** that multiplexes several notifications at once over **persistent HTTP/2 connections** to APNs (production and sandbox) and FCM, as Apple's guidance prescribes. The APNs ES256 JWT and the Google OAuth token are signed with OpenSSL and cached in-thread. Same box: **228–332 ms cold, ~120 ms warm**, and several devices wake concurrently instead of one after another.
- **Nothing changes on the phone.** Payloads are byte-identical to the previous sender and so are the result strings, so dead-token detection, automatic purge, `last_result` and the push log behave exactly as before.
- **`push_sender = native | script`** (default `native`) selects the transport and is re-read on `sip reload`, so switching is a live A/B. Anything that would stop a notification going out — no libcurl, no HTTP/2, `res_curl` unavailable, an unreadable credential — falls back to the script sender **per job** and warns once a minute rather than dropping the push.
- **One token, one installation.** A device row whose push token matches another row of the same account is the same app installation re-keyed, so the stale row is dropped. This closes a duplicate-notification leak that neither the logout delete nor the dead-token purge could clean, because both rows carried the same *valid* token.

See [[Chan-Sofia]] → *Mobile Push Wake-up*.

## What is new in 1.8.0

Call-control and media-path fixes on top of the 1.6/1.7 mobile push work.

- **Self-call ringing.** Dialing your **own extension** rings every *other* registered device of the account and never the one placing the call — any technology. The calling binding is matched by its INVITE source or its `+sip.instance` (surviving a mid-call NAT rebinding) and excluded from ring, fork, wake push and parked-call resume; `busy_on_active` ignores the caller's own binding so an autocall is not answered busy.
- **SRTP↔SRTP bridge audio.** A bridge between two SRTP/DTLS/WebRTC legs was deaf both ways: `sofia_get_rtp_peer` returned `LOCAL`, permitting the P2P relay that re-encrypts each packet under the wrong SSRC/sequence. It now returns `FORBID` for an SRTP leg (chan_sip parity) so the **generic bridge** regenerates each RTP packet correctly.
- **`rtptimeout` enforced.** A 2-second inactivity sweep sends keepalive comfort-noise when the TX side idles and tears down an answered call after `rtptimeout` seconds with no inbound RTP (`rtpholdtimeout` on hold) — a peer that vanishes mid-call without a BYE no longer lingers forever. Port of `chan_sip`'s `check_rtp_timeout`.
- **Attended transfer into an application consult leg** (IVR/echo/voicemail) completes instead of returning `486`, matching `chan_sip`'s three-channel `attempt_transfer`.
- **DTLS-SRTP keying race** that cost ~10 s of dead audio at answer (the callee's `ClientHello` beating our parse of its SDP fingerprint) is closed by deferring the verify until the fingerprint arrives, fail-closed intact.

See [[Chan-Sofia]] → *Self-call ringing* and *RTP timeouts*.

## What is new in 1.7.0

**Push wake-up, phase 2: the 4-second no-answer guard.** 1.6.0 wakes a phone whose
registration is already gone; 1.7.0 catches the app that is **suspended with its
binding still live** — the OS froze it, the tcp/tls/ws/wss socket looks open, and the
INVITE would sink silently until the 32-second Timer B failure. Every outbound INVITE
to a tokened peer now carries a pre-generated Call-ID; if no provisional arrives within
`push_noresponse` seconds (default 4) the call parks in flight and the push announces
the Call-ID already on the wire. The wake REGISTER swaps the leg — the old one detached
first, no CANCEL on the wire — and re-INVITEs the fresh binding with the **same
Call-ID**, so the phone shows exactly one incoming call; a provisional arriving late
simply unparks the entry and the original leg wins. 1.7.0 also makes wake-up
**multi-device correct**: the first wake REGISTER opens a short collect window
(`push_resume_window`, 2 s) and the resume forks **one INVITE per live binding** — every
branch carrying the announced Call-ID — so every woken device rings, the first answer
wins and the rest get a real CANCEL; a device that registers only after the user accepts
the card (10-30 s later) still gets its branch **appended while the call rings** and can
win it. See [[Chan-Sofia]] → *Mobile Push Wake-up*.

## What is new in 1.6.0

**Mobile push wake-up.** A call to a mobile extension whose app is killed or asleep no
longer fails: `chan_sofia` captures each device's push token at REGISTER
(`X-Push-Token`/`X-Device-ID`, kept in a local SQLite store with an in-memory cache),
**parks the call and wakes the phone** through APNs VoIP / FCM v1 sender scripts that
announce a pre-generated Call-ID, then **resumes the parked call to the fresh binding
the moment the device re-registers** — with a clean `NOANSWER` fallback, automatic
dead-token purge, per-peer opt-out and a `sip show push` CLI. Peers without tokens are
untouched. Default **off** (`push=yes` enables). See [[Chan-Sofia]] → *Mobile Push
Wake-up*.

## What is new in 1.5.18

Completes `sofia_indicate`'s coverage of the core's call-control indications. Six
`AST_CONTROL_*` conditions that `chan_sip` handles had no arm in `chan_sofia` and fell
through to the default branch, logging `Don't know how to indicate condition N`.
**No configuration change.**

- **Symptom.** Retrieving a **parked call** logged two `Sofia: Don't know how to indicate
  condition 22` warnings per retrieval. Condition 22 is `AST_CONTROL_CONNECTED_LINE`:
  when a parked call is picked up, the core exchanges connected-line identity between the
  parked channel and the retriever before bridging them.
- **Scope.** The same gap covered `PROCEEDING` (15), `REDIRECTING` (23), `AOC` (28),
  `UPDATE_RTP_PEER` (31) and `FLASH` (9). Beyond the log noise, the real defect was
  functional: with `sendrpid` set, `chan_sip` emits an in-dialog `Remote-Party-ID` /
  `P-Asserted-Identity` update whenever the connected party changes, and `chan_sofia`
  emitted nothing — so a phone never learned who it had actually been connected to after
  a park pickup, transfer or forward.
- **Fix.** `AST_CONTROL_CONNECTED_LINE` now sends that identity update: mid-call as an
  in-dialog re-INVITE carrying the new RPID/PAI, and before answer by latching it onto the
  next `180`/`183`, matching `chan_sip`'s behaviour in both cases. `AST_CONTROL_REDIRECTING`
  emits `181 Call is being forwarded` with a `Diversion` header. `AOC` honours a
  termination request. `PROCEEDING`, `UPDATE_RTP_PEER` and `FLASH` are absorbed silently —
  notably `PROCEEDING` deliberately does **not** send a `100 Trying`, because the SIP stack's
  transaction layer already sends one automatically and a second would duplicate it on the
  wire. Validated live: parked-call retrieval is now warning-free and puts the identity
  re-INVITE on the wire, and a flood of calls with in-dialog re-INVITEs under continuous
  `sip reload` showed no lock or memory errors.

## What is new in 1.5.17

Restores a faithful **`${HANGUPCAUSE}`** after a bridged call ends, fixing a carrier-failover
double-dial / double-billing bug. **No configuration change.**

- **Symptom.** A dialplan that dials a carrier and ends its retry loop on `$[${HANGUPCAUSE}=16]`
  (16 = normal clearing = the call was answered) re-dialed the next carrier even after a call that
  connected and completed normally — a second call, and a second bill, for every answered one — whenever
  the **called party** was the side that hung up.
- **Root cause.** When the callee ends an answered, bridged call, only the leaving channel carries its
  own hangup cause; the surviving caller keeps whatever it had, usually `0`. `apps/app_dial.c` copies the
  dialed party's cause to the caller only inside the `if (!ast_check_hangup(peer))` guard — i.e. only when
  the *caller* hangs up — so on a callee hangup that copy was skipped and `${HANGUPCAUSE}` (the channel's
  own cause) stayed `0`, which the dialplan read as "not answered".
- **Fix.** `ast_bridge_call()` now propagates the hung-up party's hangup cause to the surviving bridged
  channel when the bridge ends, mirroring modern Asterisk's bridging framework (`bridge_dissolve` →
  `channel_set_cause`): an existing positive cause is **preserved**, a zero/unknown real hangup is
  **normalized** to `NORMAL_CLEARING` (16), and a feature/time-limit return with no hung side is a
  **no-op**. `chan_sip` already set the caller's cause on answer and `chan_sofia` did not, so this
  restores `chan_sip` parity: `${HANGUPCAUSE}` is now `16` after any normally-answered call regardless of
  which side hangs up, while busy / no-answer / congestion / reject — which never reach the bridge — are
  unchanged and still fail over. Validated live across `chan_sofia`, `chan_sip` and `Local` channels.

## What is new in 1.5.16

Makes `chan_sofia` BLF work end to end: a watcher subscribing to any configured extension now gets a
live lamp — including extensions that have not registered yet — without the duplicate/stranded hints
seen before. **No configuration change.**

- **Root cause.** `sofia_create_peer_hint()` placed the hint with `ast_context_find_or_create()`, a
  check-then-act (read-lock lookup, unlock, write-lock insert). Under a same-name race the loser was
  prepended to the context **list** but rejected from the context **hashtab** (duplicate name), becoming
  a list-only *orphan* context. Hint resolution (`ast_get_hint` → `pbx_find_extension` → `find_context`)
  reads the **hashtab only**, so a hint on an orphan was unreachable: the `SUBSCRIBE` still answered
  `404` and orphans piled up as duplicates (`core show hints` showed many same-named hints, all
  `Watchers 0`, while the lookup resolved none).
- **Fix.** The hint is added **by context name** with `ast_add_extension()` — it resolves the
  hashtab-authoritative context under the contexts lock and adds atomically, so the hint lands exactly
  where the presence lookup resolves it and survives a `dialplan reload`. A `subscribecontext` is often
  a BLF-only namespace the dialplan does not define, so the context is created **once** only when
  `ast_context_find()` shows it genuinely absent — an already-defined context (e.g. `default`) is never
  re-created and so never duplicated, and a by-name add can never strand the hint on an orphan.
- **Automatic hints.** Hints are created at peer build (config load, realtime register/lookup) and, for
  a configured peer whose hint does not exist yet, **on demand when a watcher subscribes**: the presence
  `SUBSCRIBE` builds the target and creates its hint synchronously, then re-checks, so a BLF `SUBSCRIBE`
  to any configured target is answered `202` instead of `404`. The hint context resolves
  `subscribecontext` first, else the peer `context`; create, remove and lookup all use that resolution,
  and the peer string fields are snapshotted under the peer lock before the dialplan operations.

## What is new in 1.5.15

Two `chan_sofia` presence fixes that made watched-extension (BLF) lamps go stale and never settle into a
full mesh. **No configuration change; no behavior change outside the broken presence paths.**

- **BLF subscriptions no longer die at their first refresh.** The presence `200`/`202` and `NOTIFY`s
  carried the Sofia-SIP stack-default wildcard `Contact` (`<sip:*@host>`), which is not routable. A watcher
  adopts that `Contact` as the dialog remote target (RFC 3261 §12.1.1) and — because a refreshing
  `SUBSCRIBE` and a `NOTIFY` are target-refresh requests (RFC 6665 §3.1/§4.4.1) — refreshes **in-dialog**
  to `SUBSCRIBE sip:*`, which `chan_sofia` cannot resolve to a hint, so it answers `404 Not Found` and
  tears the subscription down as `terminated;reason=timeout`. Every `Event: dialog` subscription therefore
  established and then collapsed on its first renewal, so watcher meshes were uneven and never settled. The
  presence responses and `NOTIFY`s now emit a routable `Contact` whose user-part is the watched extension
  (via the Sofia-SIP `NUTAG_M_USERNAME` tag), on those messages only — the stack still fills in host and
  port; refreshes route back and the subscription persists. MWI (`Event: message-summary`) was unaffected.
- **On-hold device state no longer sticks busy.** The per-peer on-hold counter leaked a `+1` when a call
  was hung up or transferred **while still on hold** (the resume that would decrement it never arrives),
  pinning `SIP/<peer>` `ONHOLD` — which outranks in-use in the device-state calculation — with zero live
  channels, so BLF watchers saw the extension permanently busy. The count is now released on every teardown
  path, tracked independently of a mid-call `notifyhold` reload and bounded against underflow.

## What is new in 1.5.14

A diagnostics addition. **No configuration or behavior change.**

- **`sip show version` CLI.** A new command reports which Sofia-SIP library `chan_sofia` is using: the
  compile-time version it was built against, the runtime version exported by the shared object actually
  loaded (a differing value flags a library newer or older than the headers `chan_sofia` was compiled
  against), and the resolved path of that shared object.

## What is new in 1.5.13

A follow-up to the 1.5.12 audit that closes one more memory-exhaustion leak. **No configuration or
behavior change** for a correctly-configured deployment.

- **Blacklist-drop SIP handle leak closed (DoS under attack).** Under an active SIP brute-force — the
  exact condition the built-in IP blacklist exists to defend against — every out-of-dialog request the
  blacklist dropped (`REGISTER`, `SUBSCRIBE`, `MESSAGE`, `NOTIFY`, `REFER`, `INFO`, `PUBLISH`) leaked the
  fresh protocol handle the stack had created for it, along with its memory pool — and, for `SUBSCRIBE`,
  a dialog leg that is never reclaimed. Only `OPTIONS` was reaped on the drop path, so a sustained flood
  of a blacklisted source grew memory without bound precisely while the box was under attack (the
  anti-brute-force defense amplifying the DoS). The drop path now reaps the unbound handle for every
  out-of-dialog method (the same `magic`-guarded reap already used for `OPTIONS`); a bound, in-dialog
  handle is never touched. Verified on a live box with `malloc_trim` before/after: the leak grew ~5 KB
  per dropped request and could not be reclaimed before the fix, and returns to baseline after it.

## What is new in 1.5.12

A focused **security-hardening** release from a full audit of `chan_sofia` (correctness, memory
safety, exploit-class). Eight fixes; **no configuration or behavior change** for a correctly-configured
deployment.

- **OPTIONS keep-alive handle leak closed (DoS).** An out-of-dialog `OPTIONS` — the common
  registrar/proxy keep-alive — is auto-answered `200` by the stack, but the fresh handle it created was
  never destroyed: every ping leaked a handle and its memory pool, unbounded, remote, unauthenticated.
  The handler now reaps the unbound handle and no longer double-responds.
- **Inbound DataChannel receive queue bounded (DoS).** A peer flooding SCTP application data over an
  established WebRTC DataChannel could grow the shared worker queue and heap copies without limit; a
  per-DataChannel in-flight cap now drops under pressure (SCTP retransmits).
- **`alwaysauthreject` is now a true anti-enumeration control.** An unknown user got a `401` challenge
  while a known user with a bad password got `403`, so a credentialed retry revealed which accounts
  exist. Unknown-user auth now runs through the same digest verifier against an internal bogus account
  (matching `chan_sip`), so the `400`/`401`/`403` result — and its timing — is identical either way.
- **Delayed authentication rejections are now transmitted.** The anti-enumeration delayed `401`/`403`
  was bound to the request being processed, which does not exist in the timer that fires it, so the
  stack silently dropped every delayed reject; it is now bound to the saved request and reaches the wire.
- **Strict stateless-nonce parsing.** A nonce with trailing bytes after its canonical form is now
  rejected (the validator no longer accepts a non-canonical suffix the digest/replay logic keyed on).
- **Masquerade-race use-after-free closed.** Off-thread finders and AMI/log emits that read a peer
  channel's name or linked-call id now take the channel lock, so a concurrent masquerade/rename can no
  longer free that string out from under the read.
- **Malformed / out-of-dialog REFER rejected before accept.** A `REFER` with no `Refer-To` or no active
  call was answered `202 Accepted` first (orphaning a transfer subscription) then dropped; it is now
  rejected `400`/`481` before the 202.

## What is new in 1.5.11

- **Local-hold offer direction (experimental, default off).** chan_sofia has always answered a local
  hold with music-on-hold only, never telling the held peer over SIP. With `[general] hold_reinvite =
  sendonly` (or `inactive`), a local hold now also re-INVITEs the peer to `a=sendonly` (peer stops sending
  and hears our MOH, RFC 6337) or `a=inactive`, restoring `a=sendrecv` on UNHOLD; a rejected/unanswered
  hold re-INVITE rolls back. A typed re-INVITE purpose keeps directmedia, T.38 and local-hold response
  handling isolated from each other. Default `no` = prior MOH-only behavior. Shipped experimental and
  **off by default** — the enabled path is validated end to end in a controlled test; still off by default
  pending production soak, validate before enabling.

## What is new in 1.5.10

- **Forked-call early media (experimental, default off).** When a call to a peer forks to multiple
  registered contacts, chan_sofia keeps the caller muted until one branch answers. With the new
  `[general] fork_early_media = yes`, once the fork narrows to a single live non-WebRTC branch that sends
  a 180/183 with SDP, the caller hears that branch's early media (receive-only). Conservative by design:
  never binds while two or more branches are live, never sends media upstream before answer, no-op for
  WebRTC, and hands media to the winner (or restores silence) on answer/failure. Shipped experimental and
  **off by default** — the enabled path is validated end to end in a controlled test; still off by default pending production soak, validate before enabling.

## What is new in 1.5.9

Q.850 signaling reaches full `chan_sip` parity on rejected calls.

- **Q.850 Reason on INVITE rejects.** With `use_q850_reason = yes`, chan_sofia now stamps an RFC 3326
  `Reason: Q.850;cause=N;text="..."` header on INVITE-rejection responses (404, 480, 484, 486, 488, 503,
  and the in-dialog re-INVITE / UPDATE / T.38 488 rejects), not only on the BYE/CANCEL requests it already
  handled, so upstream proxies and billing see the real Q.850 cause behind a rejected call. The cause is
  taken from the channel hangup cause, or mapped from the SIP status via a port of chan_sip's
  `hangup_sip2cause` for pre-channel rejects. Gated by `use_q850_reason` (default no).

## What is new in 1.5.8

A correctness follow-up to the audit — SDP body sizing, early-media signaling parity with `chan_sip`,
MWI summary completeness and RTCP report handling.

- **SDP buffer headroom.** A WebRTC video answer using BUNDLE with several H.264/VP8 payload types, their
  per-payload `a=rtcp-fb` lines and ICE candidates could exceed the fixed 2048-byte SDP body buffers,
  making the SDP builder fail closed and emit no SDP. The six response/offer SDP buffers now hold 4096
  bytes, and the internal video attribute accumulators hold 2048 bytes (those can fill before the outer
  buffer on a rich video m-line), so a valid video answer is no longer silently dropped.
- **`progressinband=no` vs `never`.** With `progressinband=no`, a RINGING indication now degrades to
  in-band ringback once a 183 Session Progress has already been sent (early media exists), matching
  `chan_sip`; previously `no` collapsed onto `never`.
- **MWI multi-class summaries.** The `application/simple-message-summary` parser (RFC 3842) now aggregates
  the new/old message counts across all message classes (Voice, Fax, Pager, Multimedia, Text), each
  saturated, with the `Messages-Waiting` line as the fallback when no per-class counts are present.
- **RTCP multi-block reports.** An RTCP SR/RR carrying more than one reception report block (RFC 3550)
  now selects the block that concerns our own SSRC for RTT/jitter/loss statistics, instead of always
  using the first block.

## What is new in 1.5.7

A further **audit-hardening** batch — correctness, security, concurrency and robustness across `chan_sofia`,
`sofia_sdp`, `sdp_crypto`, `res_rtp` and the RTP engine.

- **RTP codec-map concurrency.** The per-instance codec payload map has no lock of its own, so installing a freshly
  negotiated map on the SIP/SDP thread raced the media threads reading it; every live-map install and every
  media-thread reader now serialize under the RTP instance lock, and the peer-to-peer bridge takes its two instance
  locks separately so opposite bridge directions cannot deadlock. The outbound **SRTP** protect+send is likewise
  serialized against DTLS-SRTP (re)install and RTCP transmit on the same session.
- **SRTP key hygiene.** `sdp_crypto` never logs the local SRTP master key, zeroizes key material before free
  (RFC 4568 §9.1), rejects an over-long inline key instead of truncating it, and echoes the accepted crypto tag on a
  re-keying re-INVITE (RFC 4568 §5.1.2).
- **BUNDLE answer correctness.** A WebRTC answer lists the `a=group:BUNDLE` mids in the **offered m-line order**
  (RFC 8843 §7.3.1) instead of a fixed audio-first order, and the mid/group buffers are sized end to end for
  standards-legal long mids (no dropped group line, no truncated mid).
- **T.38 and video re-offers.** An **image-only T.38** re-INVITE is answered with `m=image` only (no phantom
  `m=audio`, RFC 3264 §6); a later re-INVITE on a leg that offered WebRTC video keeps offering `m=video` (the emit is
  gated on the live video capability); and a **forked** call applies its winning branch's negotiated audio codec to
  the answered channel instead of relying on transcoding.
- **Robustness.** A malformed trailing RTCP sub-packet no longer discards a keyframe request latched earlier in the
  same compound packet; the native bridge takes the second channel's video/text remote-address baselines from the
  video/text instances; a very large `blacklist_ban` no longer overflows into a permanent ban; a refused
  `sip reload` no longer mutates the live blacklist window; REGISTER rejects bind their final response to the
  request; and the per-peer lock is destroyed on teardown.

## What is new in 1.5.6

An **audit-hardening** batch across `chan_sofia`, `sdp_crypto`, `sofia_t38` and `res_rtp` — security, protocol
correctness and concurrency.

- **SRTP key confidentiality.** `sdp_crypto` no longer echoes the caller-controlled `a=crypto` attribute — which
  carries the inline master key+salt (RFC 4568 §6.1) — at log level; the "lifetime unsupported" and malformed-line
  paths now log only non-secret fields (RFC 4568 §9.1).
- **Per-suite key advertised == installed.** In per-suite-fresh-key mode the emitted `a=crypto` now advertises the
  same key the local SRTP policy actually installed (a single selector feeds both), so the remote no longer decrypts
  with the wrong key; and the "unchanged crypto" short-circuit compares suite + selected index + key (not the key
  bytes alone), so a suite switch (`…_80` ↔ `…_32`) with a reused key correctly re-keys.
- **RTCP concurrency.** The scheduled RTCP SR/RR and the video-update **PLI** now serialize on the SRTCP session
  (they protected+sent on the same libsrtp session concurrently); **T.38** parameter interpretation and the
  **late-offer ACK** SDP parse now run under the proper lock; and outbound-call paths no longer read freeable peer
  string fields (`host`/`name`) during a `sip reload`.
- **Inbound UAS hangup.** An unanswered inbound INVITE is now rejected with a final response mapped from the hangup
  cause (`chan_sip` parity — 403/486/503/… instead of `CANCEL`), with a guard so a call already rejected by
  `Busy()`/`Congestion()` never emits a double final response.
- **Response binding.** In-dialog **UPDATE** and **NOTIFY** responses are bound to their server transaction
  (`NUTAG_WITH_THIS`), so the 500/200 actually reaches the wire instead of being dropped and retransmitted to timeout.
- **Fork BLF.** A forked call's winner now decrements the peer ringing counter on answer, so device state moves
  RINGING → INUSE instead of staying RINGING for the whole call.

## What is new in 1.5.5

- **`fromuser` overrides the outbound `From` user (chan_sip parity).** A peer's `fromuser` was only a
  *fallback* for the outbound `From` URI user — used solely when no caller-ID resolved. chan_sip treats it
  as an **override** that wins over the resolved caller-ID (`chan_sip.c:12900-12901`), so a peer with no
  `callerid` whose channel carried the inbound SIP username emitted that username in the outbound `From`
  instead of the configured `fromuser` (which some carriers reject). `fromuser`, when set, now overrides the
  `From` URI user in both allowed and restricted presentation. Only the `From` URI user changes — the
  display name, presentation, `Contact`, and any RPID/PAI headers are untouched (chan_sip's RPID builder
  never consumes `fromuser`). Restricted presentation now matches chan_sip exactly
  (`"Anonymous" <sip:<fromuser>@anonymous.invalid>`), and `usereqphone` tests the final `From` user so a
  non-numeric `fromuser` no longer inherits `;user=phone`. Completes the empty-callerid outbound parity from
  1.5.3/1.5.4.

## What is new in 1.5.4

- **Outbound `From` never leaks the peer section name; `[general] callerid` default.** The outbound `From`
  identity resolver used the **peer/section name** as a fallback when no caller-ID could be resolved (no
  channel/connected-line identity, no peer `cid_num`, no `fromuser`) — so an anonymous inbound call from a
  peer with no callerid could leak the peer's account/auth name into the `From`. chan_sip never does this.
  The `peer->name` fallback is removed, and a new `[general] callerid` sets the last-resort fallback From
  identity (chan_sip `default_callerid` parity, default `gabpbx`; shown in `sip show settings` as "Default
  callerid"). It is only used when nothing else resolves an identity and does not override a real caller-ID.
  Completes the empty-callerid parity from 1.5.3 (an inbound `From` still passes through unchanged when the
  peer callerid is unset). Also silences a pre-existing build warning — chan_sofia now compiles with **zero
  warnings**.

## What is new in 1.5.3

- **Peer callerid on the outbound From (chan_sip parity) + `apply_peer_callerid`.** A peer that
  authenticates with one SIP username but is configured with `callerid=<number>` was leaking its **SIP
  username** into the outbound `From` instead of presenting the configured number (which upstream
  proxies/SBCs may reject). Two-part fix: (1) a peer's `callerid=` is now split into the `cid_num`/`cid_name`
  fields the driver actually uses — previously a duplicate config handler shadowed the split in both the
  static and realtime loaders, so the configured callerid never took effect; (2) new `[general]
  apply_peer_callerid` (default **`yes`**, chan_sip parity) forces the matched peer's
  `cid_num`/`cid_name`/`callingpres` onto an inbound call when no **trusted** RPID/PAI was accepted, so the
  configured callerid appears in the outbound `From`. A trusted RPID/PAI still wins; `shrinkcallerid` is
  honored; `apply_peer_callerid=no` keeps the inbound `From` user (pass-through). The source of truth is the
  peer `callerid` field; a dialplan `Set(CALLERID(num/name))` remains an optional later override. Applies on
  `sip reload`.

## What is new in 1.5.2

- **`auth_qop` — chan_sip legacy no-qop MD5 digest challenge.** Some legacy handsets only authenticate
  against chan_sip's exact 401 challenge (the RFC 2069 form `Digest algorithm=MD5, realm="…", nonce="…"`
  with **no `qop`**); against chan_sofia's RFC 2617/7616 `qop="auth"` form they failed the second REGISTER
  with `403`. New `[general] auth_qop` (default **`no`**) emits the chan_sip legacy no-qop MD5 challenge —
  with `auth_algorithms=md5` it is byte-for-byte chan_sip's — while `auth_qop=yes` restores `qop="auth"`
  with `nc`/`cnonce` replay protection. MD5 only (SHA-256 always keeps `qop`); applies on `sip reload`.
  ⚠️ The default `no` (RFC 2069) has no digest replay protection, matching chan_sip — pair it with
  TLS/WSS, or set `auth_qop=yes` where handsets allow.

## What is new in 1.5.1

- **`sip reload` no longer falsely refused on `tls_min_version`.** On a config with no explicit
  `tls_min_version=` line, the reload check compared the running effective default (TLS 1.2) against an
  empty scratch default and reported a phantom listener change, refusing every `sip reload` with
  `listener config changed (tls_min_version)` until a full restart. The scratch now seeds the same
  effective default (shared with the load path so the two cannot drift), while a genuine change such as
  `tls_min_version=1.3` is still correctly detected as requiring a restart.

## What is new in 1.5.0

- **Video between a legacy SIP video phone and a WebRTC leg.** A SIP phone that
  offers H.264 (RTP/AVP) can now exchange two-way video with a browser leg, with
  no transcoding. The answer sent to the caller is narrowed to the video codec
  the far/bridge leg actually negotiated (RFC 3264 §6): codecs the far leg cannot
  produce are dropped instead of merely reordered, so the caller does not lock its
  video onto a payload type the peer will never send. H.264 `a=fmtp`
  (`profile-level-id` / `packetization-mode`, RFC 6184 §8.2.2) is relayed and, when
  the two sides cannot agree, video fails closed to audio rather than sending a
  stream the peer drops. The intersection is SDP-only — no channel format state is
  mutated mid-call — and a keyframe request crosses the bridge in both directions
  (SIP INFO `picture_fast_update` ⇄ RTCP PLI/FIR, RFC 5168/4585/5104). The INFO
  answer is now bound to its own transaction (`NUTAG_WITH_THIS`), removing a
  ~32-second Timer-F cut. See **[[WebRTC]]**.
- **SDP o= version stickiness (RFC 3264 §8).** A re-offer that repeats the same
  session origin with an unchanged (`<=`) version is treated as a no-op, so a
  learned symmetric-RTP remote address survives an `UPDATE`/re-INVITE — matching
  `chan_sip` `process_sdp_o` and preserving audio across NAT keepalive re-offers.
  The `ignoresdpversion` option is honoured (default `no`).
- **DTMF logging.** `sip set debug dtmf on|off` logs every received DTMF digit
  (RFC 2833/telephone-event, SIP INFO, or inband) to the CLI and the messages log,
  the way `chan_sip` did — useful when diagnosing IVR and feature-code entry.
  Default off. See **[[Chan-Sofia]]**.

## What is new in 1.4.2

- **WebRTC call hold/resume works end to end.** Pressing Hold on a WebRTC phone
  no longer tears the call down, and **video resumes by itself on unhold, exactly
  like audio** — in every combination of WebRTC and desk-phone endpoints, on
  either side of the call. Five fixes: the SDP answer now mirrors the offered
  per-media direction (RFC 3264 §6.1); answers mirror **every** offered m-line
  using the current offer/answer transaction role (RFC 3264 §6); the fork-winner
  handover preserves the SDP stream identity (`cname`/`msid`, RFC 7022/8830);
  negotiated video payload types survive renegotiation (RFC 3264 §8.3.2); and
  **RTCP keyframe feedback (PSFB PLI/FIR, RFC 4585/5104)** is implemented end to
  end — advertised as `a=rtcp-fb`, relayed across the bridge, and transmitted
  SRTCP-protected over the ICE-selected tuple. See **[[WebRTC]]**.

## What is new in 1.4.1

- **WebRTC fork-winner media fix.** When a call forks to an extension registered
  from both a browser (wss) and a desk phone (udp) and the browser answers first,
  the call now carries two-way audio and video (previously the winning leg's DTLS
  never completed because stale media descriptors starved its socket). See
  **[[WebRTC]]**.
- **Native peer-to-peer SIP text messaging.** An out-of-dialog `MESSAGE` between
  two registered users is delivered to the recipient's live devices, resolved
  through the same auto-created hint namespace as BLF and fanned out to every
  registered contact (RFC 3428). New option `message_autorelay` (default on);
  the `message_context` dialplan route remains available as a fallback. See
  **[[Features]]**.

## What is new in 1.4.0

- **Reliable WebRTC audio.** The ICE media tuple is now latched on every
  integrity-authenticated connectivity check, not only the nominated pair,
  removing intermittent one-way audio and the 10–20 s startup gap and making
  inbound calls to a browser come up cleanly (RFC 8445 / RFC 7675). See
  **[[WebRTC]]**.
- **Bundled WebRTC video.** A new option `webrtc_video_bundle` (per-peer and
  `[general]`, default off, requires `webrtc=yes`) carries audio and video over a
  single ICE/DTLS transport with payload-type demux and the RTP MID header
  extension (RFC 8843 max-bundle, RFC 8285). See **[[WebRTC]]**.
- **Per-Contact registration.** Each Contact in a REGISTER now binds, refreshes
  and de-registers independently with its own `;expires` (RFC 3261 §10.3), and a
  call to a peer whose bindings have all expired returns `CHANUNAVAIL` instead of
  routing to a stale binding. See **[[Chan-Sofia]]**.
- **DTMF parity with `chan_sip`.** The negotiated DTMF mode is reflected end to
  end: telephone-event is advertised only for RFC 2833 modes, `dtmfmode=auto`
  resolves at SDP commit with a fax-safe detector reconfigure, and inbound SIP
  INFO signals are parsed. See **[[Features]]**.
- **TLS 1.2 accepted by default.** `tls_min_version` now defaults to TLS 1.2
  (1.2 and 1.3) instead of 1.3-only, so endpoints that cap at TLS 1.2 connect.
  See **[[Security]]**.
- **Live decrypted SIP capture.** `sip_capture_address` streams every decrypted
  SIP message (udp/tcp/tls/ws/wss, with SDP) as HEP to a Homer/sipcapture
  server, `sip_capture_file` writes the same to a text file, and `rtp set debug
  ice` / `sip set debug fork` add targeted tracers. See **[[Operations]]**.

## What is new in 1.3.5

- **Inbound WebRTC calls now connect.** A call placed **to** a wss-registered
  browser (GABPBX as the SDP offerer) comes up with two-way audio, alongside the
  already-working browser-originated calls. Two RFC-grounded fixes make it work:
  an ICE **role-conflict repair** (GABPBX replies `487 Role Conflict` so the
  browser flips to controlling and nominates a pair, RFC 8445), and **deferring
  inbound DTLS** until the answer's `a=fingerprint` is installed instead of
  failing closed (RFC 5763/8842). Rejected video tears down only its own
  pre-armed DTLS/ICE and never drops the audio call. See **[[WebRTC]]**.
- **SDP/ICE diagnostics.** `sip set debug sdp [on|off]` traces the generated
  offer SDP, the WebRTC offer-gate decision, the incoming answer SDP and the
  offerer answer-apply path — the WSS/TLS signalling **already decrypted**. Every
  `Sofia: …` debug line now carries a `[from-user|to-user|callid]` transaction
  tag. See **[[Operations]]**.

## What is new in 1.1.2

- **WebRTC media is no longer roadmap.** Two WSS browsers can hold a real
  two-way audio call, with two-way video (VP8/H.264) on top. See **[[WebRTC]]**.
- **Opus relays without transcoding.** Three core fixes (codec selection, the
  48 kHz clock rate, and the RTP smoother) let a both-Opus call pass through
  cleanly. See **[[Features]] → Opus**.
- The full `chan_sofia` SIP and media catalogue is documented one feature at a
  time in **[[Features]]**.

## First Chapter

- [[Chan-Sofia]] - the Sofia-SIP based SIP channel driver and `chan_sip`
  replacement.
- [[Features]] - the complete `chan_sofia` capability catalogue, one by one, mobile push
  included.
- [[WebRTC]] - browser SIP over WSS, DTLS-SRTP, ICE-lite, audio and video.
- [[Migrating-from-chan_sip]] - the two-line swap and what carries over.
- [[Security]] - the security and robustness posture.

## Current Chapters

- [[Architecture]]
- [[Build-and-Installation]]
- [[Module-Families]]
- [[Channel-Drivers]]
- [[Applications]]
- [[Dialplan-Functions]]
- [[Codecs-and-Formats]]
- [[Realtime-and-Resources]]
- [[CDR-CEL]]
- [[PBX-and-Bridges]]
- [[Operations]]

## Source Policy

Documentation in this wiki follows the source code first. When a behavior is
uncertain, the source file and sample configuration are authoritative.
