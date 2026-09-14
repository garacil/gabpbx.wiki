# Codecs And Formats

Codecs translate audio frames. Formats read and write media files.

## Codec Translators

| Module | Source | Purpose |
| --- | --- | --- |
| `codec_opus.so` | `codecs/codec_opus.c` | Opus coder/decoder using `libopus`. |
| `codec_alaw.so` | `codecs/codec_alaw.c` | A-law coder/decoder. |
| `codec_ulaw.so` | `codecs/codec_ulaw.c` | mu-law coder/decoder. |
| `codec_a_mu.so` | `codecs/codec_a_mu.c` | Direct A-law/mu-law conversion. |
| `codec_g722.so` | `codecs/codec_g722.c` | ITU G.722 transcoder. |
| `codec_g726.so` | `codecs/codec_g726.c` | ITU G.726 transcoder. |
| `codec_gsm.so` | `codecs/codec_gsm.c` | GSM coder/decoder. |
| `codec_ilbc.so` | `codecs/codec_ilbc.c` | iLBC coder/decoder. |
| `codec_lpc10.so` | `codecs/codec_lpc10.c` | LPC10 coder/decoder. |
| `codec_speex.so` | `codecs/codec_speex.c` | Speex coder/decoder. |
| `codec_adpcm.so` | `codecs/codec_adpcm.c` | ADPCM coder/decoder. |
| `codec_resample.so` | `codecs/codec_resample.c` | Signed linear resampling. |
| `codec_dahdi.so` | `codecs/codec_dahdi.c` | Generic DAHDI transcoder translator. |

## Opus

`codec_opus` is important for modern SIP and browser-oriented deployments.

Requirements:

```text
libopus
pkg-config
```

Configuration:

```text
configs/codecs.conf.sample
```

Example:

```ini
[opus]
bitrate => 32000
fec => true
dtx => false
```

Runtime:

```text
*CLI> opus show
```

SIP peer example:

```ini
disallow=all
allow=opus
allow=alaw
allow=ulaw
```

## Ogg Opus files (`format_ogg_opus`, since 1.9.0)

`format_ogg_opus` reads and writes the standard **Ogg Opus** container (RFC 7845) under
the `.opus` extension. The file holds **native Opus packets** and the module hands them to
the core as Opus frames — the same design as `format_g729` for G.729 — so the codec
translators do any conversion:

| Operation | What happens |
| --- | --- |
| `Record()`, `MixMonitor()`, `Monitor()` on an Opus leg | The packets are stored **verbatim**: no decode, no re-encode, a faithful capture of the wire. |
| `Record()` on any other leg, `file convert prompt.alaw prompt.opus` | One pass through `codec_opus` (8 kHz slin in → Opus). |
| `Playback()` of a `.opus` prompt to an Opus endpoint | **Passthrough** — no transcoder on the channel (`core show channel` shows `WriteTranscode: No`). |
| `Playback()` of a `.opus` prompt to any other endpoint | The core builds `opus → slin → codec`, as for any file format. |
| `file convert x.opus y.ulaw` | Offline decode through the same translators. |

Requirements: `libogg-dev` (build, `./configure` must report `OGG=1` or the module is left
out silently), `libogg0` (run time), plus libopus. With `autoload=no` add
`load => format_ogg_opus.so` to `modules.conf`. `core show file formats` lists it as
`opus  ogg_opus  opus`.

What is written: identification header alone on the BOS page and comment header finishing
its own page (RFC 7845 §3); one Opus packet per Ogg packet; granule positions counting
48 kHz samples of completed packets only (§4, §4.1); `OpusHead` version 1, mono, input rate
0, gain 0, channel mapping family 0 (§5.1); `OpusTags` with vendor + `ENCODER`/`COMMENT`
(§5.2); an end-of-stream page always (an empty recording puts it on the comment header);
pre-skip = the libopus look-ahead queried at load with `OPUS_GET_LOOKAHEAD` (312 samples on
libopus 1.5.2), as the libopus documentation asks. Files validate clean with Xiph's
`opusinfo` and decode with `opusdec` within 0.1 dB of the source.

What is read: header fields are bounds-checked before use (§8); family 0, or family 1 with
a single stream, is accepted (a multi-stream file cannot be passed through as Opus frames
and is rejected); zero-octet packets (§3) and packets above 7,680 octets (§6) are skipped;
durations come from the TOC (RFC 6716 §3.1); seeks count 48 kHz samples and land on packet
boundaries; a non-zero output gain or pre-skip in a foreign file is logged and left to the
far-end decoder (opaque packets cannot be scaled or cropped).

Verification tools: `opusinfo file.opus` (header sanity), `opusdec file.opus out.wav`
(reference decode), both from the `opus-tools` package.

## File Format Modules

| Module | Purpose |
| --- | --- |
| `format_wav` | Microsoft WAV/WAV16 signed linear. |
| `format_wav_gsm` | WAV with GSM. |
| `format_pcm` | Raw/Sun ulaw/alaw PCM and G.722. |
| `format_sln` | Raw signed linear audio. |
| `format_sln16` | Raw signed linear 16 kHz audio. |
| `format_gsm` | Raw GSM data. |
| `format_g729` | Raw G.729 data. |
| `format_g726` | Raw G.726 data. |
| `format_g723` | G.723.1 timestamp file format. |
| `format_ilbc` | Raw iLBC data. |
| `format_g719` | ITU G.719. |
| `format_siren7` | Siren7. |
| `format_siren14` | Siren14. |
| `format_ogg_vorbis` | OGG/Vorbis audio. |
| `format_ogg_opus` | Ogg Opus (`.opus`, RFC 7845) carrying native Opus packets — verbatim recordings of Opus legs, passthrough playback to Opus endpoints. Needs `libogg`. Since 1.9.0. |
| `format_vox` | Dialogic VOX ADPCM. |
| `format_jpeg` | JPEG image format. |
| `format_h263` | Raw H.263 video. |
| `format_h264` | Raw H.264 video. |

## Add-on Format

| Module | Purpose |
| --- | --- |
| `format_mp3` | MP3 format add-on. |

## Media Troubleshooting

If there is one-way audio or failed negotiation:

- Check codec lists on both peers.
- Check RTP payload types in SIP debug.
- Keep `directmedia=no` while testing.
- Verify NAT settings.
- Verify transcoding modules are loaded.
- Verify format modules are loaded when playback/recording files fail.
