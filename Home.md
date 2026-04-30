# GABPBX Wiki

GABPBX is a GPLv2 open source PBX based on the Asterisk 1.8 architecture and
maintained as the Germán Aracil Boned PBX project.

This wiki documents GABPBX as a system: architecture, modules, configuration,
operation and implementation notes taken from the source tree.

## First Chapter

- [[Chan-Sofia]] - the Sofia-SIP based SIP channel driver and `chan_sip`
  replacement.

## Planned Chapters

The wiki will be expanded in this order:

1. Channel drivers: `chan_sofia`, `chan_sip`, DAHDI, IAX2, Local, console and
   legacy protocol channels.
2. Core PBX engine: channels, bridging, RTP, dialplan, loader, config, CLI,
   AMI and realtime.
3. Applications: Dial, Queue, Voicemail, Playback, Record, ConfBridge,
   MixMonitor, Fax and utility dialplan applications.
4. Dialplan functions: SIP functions, CDR/CEL, string, math, realtime, ODBC,
   channel, caller ID, device state and utility functions.
5. Codecs and formats: Opus, alaw, ulaw, GSM, G.722, Speex, SLIN, WAV, H.263,
   H.264 and passthrough formats.
6. Realtime and databases: PostgreSQL, ODBC, SQLite, MySQL compatibility,
   cache behavior and schema notes.
7. Security and operations: TLS, SRTP, NAT, blacklists, authentication, AMI
   security, logging and service management.
8. Build and installation: dependencies, menuselect, modules, packaging and
   runtime verification.

## Source Policy

Documentation in this wiki should follow the source code first. When a behavior
is uncertain, the source file and sample configuration are authoritative.
