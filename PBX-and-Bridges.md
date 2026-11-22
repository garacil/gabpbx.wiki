# PBX Engines And Bridges

PBX engines execute dialplans. Bridge modules connect channels once call setup
has selected both sides of a call.

## PBX Engines

| Module | Source | Purpose |
| --- | --- | --- |
| `pbx_config.so` | `pbx/pbx_config.c` | Classic `extensions.conf` dialplan engine. |
| `pbx_ael.so` | `pbx/pbx_ael.c` | AEL dialplan engine. |
| `pbx_lua.so` | `pbx/pbx_lua.c` | Lua dialplan support. |
| `pbx_realtime.so` | `pbx/pbx_realtime.c` | Realtime PBX switch. |
| `pbx_spool.so` | `pbx/pbx_spool.c` | Outgoing spool call files. |
| `pbx_loopback.so` | `pbx/pbx_loopback.c` | Loopback switch. |
| `pbx_dundi.so` | `pbx/pbx_dundi.c` | DUNDi support. |

Important config files:

```text
configs/extensions.conf.sample
configs/extensions.ael.sample
configs/extensions.lua.sample
configs/dundi.conf.sample
```

## Bridge Modules

| Module | Source | Purpose |
| --- | --- | --- |
| `bridge_simple.so` | `bridges/bridge_simple.c` | Simple two-party bridge behavior. |
| `bridge_softmix.so` | `bridges/bridge_softmix.c` | Softmix bridge for conferences/mixing. |
| `bridge_multiplexed.so` | `bridges/bridge_multiplexed.c` | Multiplexed bridge technology. |
| `bridge_builtin_features.so` | `bridges/bridge_builtin_features.c` | Built-in bridge features. |

## Dialplan Configuration

Classic dialplan:

```text
/etc/gabpbx/extensions.conf
```

Example:

```ini
[internal]
exten => 100,1,Dial(SIP/phone100,30)
same => n,Hangup()
```

With `chan_sofia`, the public channel name remains `SIP`, so existing dialplan
syntax stays compatible.

## Bridge Role In SIP Calls

For SIP calls, channel drivers handle signaling and media negotiation; bridge
modules handle channel-to-channel media flow after call setup.

Transfers, direct media decisions, hold behavior, call recording and call
features all interact with bridge state, so bridge behavior is central to
production SIP correctness.

## Running an application when the call is answered

Since 1.9.30 the calling leg can name, before it dials, an application to run on it once somebody has answered and
the two legs are about to be joined:

```ini
exten => 100,1,Set(BRIDGE_START_APP=MyApp|arg1|arg2)
same => n,Dial(SIP/phone100,30)
```

- It runs on the calling leg (the one that runs `Dial()` or `Queue()`), once, in `ast_bridge_call()`.
- `BRIDGEPEER` is already set: it names the leg that answered, so the application can act on who answered.
- It runs before `AUTO_MONITOR` is read, so it can still ask for the call to be recorded from the answer.
- The variable is cleared before the application runs: a later bridge of the same leg (a consultation call, a
  transfer) does not run it again.
- The arguments follow the first `|`; an application that does not exist is ignored.

## One-touch recording

The one-touch record code (`automon`, `*1` in `features.conf`) records the leg of the other party. Since 1.9.30 it only
stops a recording it started itself: when the call is already being recorded on either leg by anything else (a
`Monitor()` of the dialplan, `AUTO_MONITOR`), pressing it does nothing. A recording it starts is marked on its leg
with `TOUCH_MONITOR_ACTIVE` and is stopped when the same party presses the code again. `automixmon` is not affected.
