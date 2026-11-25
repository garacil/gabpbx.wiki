# Migrating from chan_sip

`chan_sofia` is built to be a drop-in replacement for `chan_sip`. The public
compatibility surface — channel type, realtime family, CLI verbs, AMI actions
and dialplan functions — is deliberately preserved, so most systems switch with
a two-line change to `modules.conf` and no dialplan, realtime or AMI rewrite.

This page is the migration checklist. The full feature list is **[[Features]]**;
the deep dive is **[[Chan-Sofia]]**.

## The swap

`chan_sofia` and `chan_sip` are **mutually exclusive** — both register the `SIP`
channel type and the `sippeers` realtime family, so exactly one may be loaded.

In `modules.conf`:

```ini
noload => chan_sip.so
load   => chan_sofia.so
```

Then put the peer configuration in `sofia.conf` (the parser accepts
`sip.conf`-style `[peer]` blocks), and restart GABPBX so the active SIP driver
changes cleanly.

## What carries over unchanged

| Surface | chan_sip | chan_sofia |
| :-- | :-- | :-- |
| Channel type | `SIP/<peer>-<8 hex>` | `SIP/<peer>-<8 hex>` since 1.9.10 (tech type `SIP`, `SOFIA_CHANNEL_TYPE` in `channels/sofia/include/chan_sofia_internal.h`) |
| Realtime family | `sippeers` (+ `sipregs`) | `sippeers` (+ `sipregs`), `sofia_find_peer_realtime_build()` in `channels/chan_sofia.c` |
| CLI | `sip show peers`, `sip show peer`, `sip show registry`, `sip reload`, `sip set debug`, … | same verbs, `channels/sofia/sofia_cli.c` |
| AMI actions | `SIPpeers`, `SIPshowpeer`, `SIPqualifypeer`, `SIPshowregistry`, `SIPnotify` | same actions, `channels/sofia/sofia_ami.c` |
| Dialplan functions | `${SIPPEER()}`, `${SIP_HEADER()}`, `${SIPCHANINFO()}`, `${CHECKSIPDOMAIN()}` | same names, `func_sofia_sip_header_read()` in `channels/chan_sofia.c` |
| Per-peer options | `host`/`context`/`secret`/`nat`/`allow`/`disallow`/`directmedia`/`qualify`/… | same vocabulary, `sofia_apply_peer_variables()` in `channels/chan_sofia.c` |

Because the channel tech is `SIP` (not `Sofia`) and channels are named as `chan_sip` names
them (the matched or dialled peer plus a per-call serial, since 1.9.10), every
`${CHANNEL(...)}` consumer, CDR record and AMI event sees `SIP/<peer>-<8 hex>` exactly as before.
Call pickup behaves the same too: `PickupChan(SIP/<peer>)` finds the device's ringing call, and
the `features.conf` `pickupexten` picks up a call of the caller's pickup group (1.9.10).
`callingpres=` applies to calls *from* the peer, as in `chan_sip`; a call *to* a peer keeps the
caller's own presentation (1.9.10).

## Option notes

- **`directmedia` / `canreinvite`** — both accepted; `canreinvite` is the legacy
  alias. Keep `directmedia=no` until RTP paths are proven.
- **`transport=`** — accepted for compatibility on a peer block
  (`sofia_apply_peer_variables()` in `channels/chan_sofia.c`). The actual transport a phone uses is
  learned from how it registered.
- **`nat=force_rport,comedia`** — the standard setting for NATed phones; drives
  in-dialog routing to the registered source and overrides the SDP RTP remote
  with the real source.
- **`insecure=invite`** — read, and it decides nothing: a call enters without a
  digest from a valid address of its account (its static host and port, or its
  registration), with or without it; from any other address a `host=dynamic`
  account is asked for its digest, and an account with a static host is
  refused, whatever its `secret` (which only answers the challenge of its host
  when the PBX calls it). A trunk that sends from another port than `port=`
  needs `insecure=port`. A `host=dynamic` account with no `secret` cannot
  register. A PBX that sends its extensions' calls under their own account
  names (accounts whose host is elsewhere) gets them as each extension's when
  the extensions share its `accountcode`.
- **`Dial(SIP/<host>)`, `Dial(SIP/<number>@<host>)` to a host that is no
  peer** — `chan_sip` calls it as a host; `chan_sofia` refuses it: a call
  always goes through a peer declared in `sofia.conf` or in the realtime table
  (`Sofia: call to '<target>' refused: it is not a declared peer`, DIALSTATUS
  `CHANUNAVAIL`). Declare the provider as a peer. `srvlookup` is read and
  decides nothing.
- **`allow=` / `disallow=`** — an account's list limits the calls it places as
  well as the calls it receives, as in `chan_sip`; an account without `allow=`
  has the list of `[general]`. A device that offers only a codec missing from its
  account's `allow=` gets `488` (1.9.26). On an inbound leg the codec is the first
  of the caller's offer that the account allows, and only that one is answered.

## DTMF parity

DTMF handling matches `chan_sip` across every mode, so `dtmfmode` on a migrated
peer behaves as it did before:

- **`dtmfmode`** — `rfc2833`, `info`, `inband` and `auto` are all accepted.
  `auto` is resolved at SDP commit: the `telephone-event` payload is advertised
  only for RFC 2833 modes, and the negotiated mode is reflected in the channel's
  RTP DTMF property, so runtime behavior tracks the actual answer rather than the
  configured default. The DSP reconfigure done for `auto` is fax-safe (CNG
  detection is preserved).
- Inbound SIP `INFO` DTMF is parsed in both the named and numeric `Signal`
  forms (for example `Signal=10` → `*`, `Signal=11` → `#`), including Flash.
- `SIPDtmfMode()` re-syncs the mode mid-call, and `AST_OPTION_DIGIT_DETECT`
  is honored — same dialplan behavior as `chan_sip`.

## Per-Contact registration

Registration follows RFC 3261 §10.3 per-Contact, like `chan_sip`: one AOR can
hold several simultaneous bindings (for example a desk phone and a browser), and
each Contact binds, refreshes and de-registers independently.

- Each Contact honors its own `;expires`; a per-binding `expires=0` removes only
  that binding, and the `200 OK` returns each binding's own expiry.
- `sip show peer <name> detail` reports per-binding state
  (`AVAILABLE` / `EXPIRED` / `IN-CALL`), which is useful for confirming which
  contacts are live during cutover.
- A call to a peer whose bindings have all expired returns `CHANUNAVAIL` instead
  of routing to a stale binding.

## Things `chan_sofia` adds (you do not have to use them)

These are off by default unless configured, so a straight swap behaves like
`chan_sip` and you adopt the extras when ready:

- **Mobile push** for iOS and Android softphones (`push=yes`; APNs VoIP and FCM,
  RFC 8599) — see **[[Features]] → Mobile push**.
- Listeners that follow the network (`bindaddr=0.0.0.0`), `bindinterface=`, and
  IPv4 with IPv6 together (`bindaddr=::`).
- SIP Outbound (RFC 5626), Path (RFC 3327), Service-Route (RFC 3608), GRUU.
- Outbound PUBLISH, generic outbound SUBSCRIBE, outbound MWI watcher.
- SHA-256 digest auth, mutual TLS, TLS hardening, the local SIP blacklist.
- **WebRTC** (DTLS-SRTP + ICE-lite, audio and video) — see **[[WebRTC]]**.
- Per-call SIP history with verbose call analysis.

See **[[Features]]** for each, with its source location.

## Migration checklist

1. Move (or write) peer blocks into `sofia.conf`; the `sip.conf` per-peer
   vocabulary loads unchanged.
2. If you use realtime, point the `sippeers` family at the same table; `sipregs`
   is auto-detected if present.
3. Confirm `[general]` bind ports (`bindport`, `tlsbindport`, and for browsers
   `wssbindport`) are what you expect — these are baked in at load and a
   `sip reload` will refuse a change to them.
4. `noload chan_sip.so` + `load chan_sofia.so` and restart GABPBX.
5. Verify with `sip show settings`, `sip show peers`, and `sip show peer <name>`
   (registrations, contacts, codecs, NAT, call counters).
6. Watch AMI registration and security events during cutover.
7. Adopt the new features (TLS, SRTP, WebRTC, history) once the basic call path
   is proven.

## Production checklist

- Use strong secrets; disable guest calls unless required.
- Set the correct external address and `localnet`.
- Use `nat=force_rport,comedia` for NATed phones.
- Keep `directmedia=no` until RTP paths are proven.
- Set call limits for trunks and shared accounts; disable transfers on
  untrusted trunks.
- Enable TLS/SRTP/WebRTC only after certificates and endpoint support are
  verified.
- After editing `sofia.conf` as root, restore ownership
  (`chown gabpbx:gabpbx /etc/gabpbx/sofia.conf`).
