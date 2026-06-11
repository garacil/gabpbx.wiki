# GABPBX Wiki

GABPBX is a GPLv2 open source PBX based on the Asterisk 1.8 architecture and
maintained as the Germán Aracil Boned PBX project.

This wiki documents GABPBX as a system: architecture, modules, configuration,
operation and implementation notes taken from the source tree.

The first tagged release is **GABPBX 1.0**, which marks `chan_sofia` as a
production-ready drop-in replacement for `chan_sip`. See the [[Chan-Sofia]] page
(its *Concurrency and Reliability* section) for the locking model and the
reliability baseline.

## First Chapter

- [[Chan-Sofia]] - the Sofia-SIP based SIP channel driver and `chan_sip`
  replacement.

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

## Planned Deep Dives

The next pass should expand the most important modules one by one:

1. `res_config_pgsql`
2. `codec_opus`
3. `res_rtp_gabpbx`
4. `res_srtp`
5. `app_dial`
6. `app_queue`
7. `app_voicemail`
8. `pbx_config`

## Source Policy

Documentation in this wiki should follow the source code first. When a behavior
is uncertain, the source file and sample configuration are authoritative.
