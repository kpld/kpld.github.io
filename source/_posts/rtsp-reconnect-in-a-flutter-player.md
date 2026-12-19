---
title: "RTSP Reconnect in a Flutter Player: What Actually Breaks, and What Fixed It"
description: >-
  RTSP playback is easy to demo and hard to keep alive. Verifying
  auto-reconnect in StreamProbe — a Flutter UI over a hand-written Kotlin
  Media3 layer — on a real set-top box turned up two things worth writing
  down: UDP-first transport with a short TCP fallback, and a live-buffer
  display bug hiding in TIME_UNSET.
date: 2026-12-19
categories: [Streaming, Android TV]
tags: [flutter, media3, rtsp, android tv, streaming, reconnect]
---

RTSP playback is easy to demo and hard to keep alive. A camera reboots, a
publisher restarts, the server process dies and comes back — and the player
either recovers on its own or sits on a frozen frame until someone walks over
and presses buttons. On a TV box, nobody walks over.

<!-- more -->

[StreamProbe](https://github.com/kpld/flutter-stream-probe) is a small
streaming player and diagnostics tool I built to have public, checkable
evidence for this kind of work: a Flutter UI, with playback running on a
hand-written Kotlin Media3 layer over Platform Channels — no player plugin.
It handles RTSP/HLS/DASH, shows live diagnostics (first-frame time, dropped
frames, rebuffering), supports D-pad remote navigation, and reconnects
automatically when a stream drops. This post is about verifying that last
part on real hardware, and the two things that needed fixing along the way.

## The test setup

Everything ran on a LAN, and I want to be precise about that scope: this
verifies reconnect logic and transport behaviour, not behaviour on a lossy
public network.

- **Player:** StreamProbe on an HK1 BOX set-top box (Amlogic S905X3,
  Android 9).
- **Server:** MediaMTX serving RTSP on the local network.
- **Publisher:** FFmpeg pushing a stream into MediaMTX.

Then I broke it two different ways:

1. **Restart the publisher** (kill and relaunch the FFmpeg process) while
   playback was running.
2. **Restart the server** (kill and relaunch MediaMTX itself), which drops
   every session at once.

In both cases the player detected the drop, reconnected, and resumed
playback on its own, quickly, with no interaction. That sounds like the
minimum bar — and it is — but it is exactly the bar that a lot of
plugin-based players quietly fail, because reconnect is where the layers
between the UI and the decoder stop agreeing about who owns the state.

## Pitfall 1: forcing RTP over TCP makes some sources hang

Media3's RTSP client can run RTP over UDP or interleaved over the TCP
control connection. Forcing TCP (`setForceUseRtpTcp(true)`) is a common
recommendation for reliability, and it is the wrong default if your sources
vary: some RTSP servers only offer UDP. VLC's built-in RTSP server is one
example — point a TCP-forced player at it and you don't get an error, you
get a long, silent wait for a timeout.

The configuration that behaved well across sources was UDP first, with a
short timeout before falling back to RTP over TCP:

```kotlin
RtspMediaSource.Factory()
    .setForceUseRtpTcp(false)
    .setTimeoutMs(4_000L)
```

Four seconds is long enough for a healthy UDP path to prove itself and
short enough that a UDP-blocked network doesn't leave the user staring at a
spinner. On the LAN test source, first frame came up in **1059 ms** with
zero dropped frames.

## Pitfall 2: live streams report TIME_UNSET, and your UI will believe it

The diagnostics panel showed a nonsense live-buffer value during RTSP
playback. The cause: for live streams, Media3 reports several duration-like
values as `C.TIME_UNSET` rather than a real number. If the UI formats that
sentinel as if it were milliseconds, you get garbage on screen — and worse,
any reconnect or stall logic keyed off that value inherits the garbage.

The fix is boring and total: check for `TIME_UNSET` at the boundary where
player state crosses into UI state, and represent "unknown" as unknown all
the way up, instead of letting a sentinel leak into arithmetic. It is the
kind of bug that never shows up in a VOD demo and always shows up in the
field.

## Why the native layer is hand-written

None of the above is exotic. The reason it took deliberate work is that in
a Flutter app, the player usually arrives as a plugin, and the plugin's
abstraction decides for you which of these knobs exist. Transport mode,
timeouts, reconnect policy, raw player state for diagnostics — when the
plugin doesn't expose them, the fix isn't a configuration change, it's a
fork.

Writing the Media3 layer by hand and defining the Platform Channel contract
myself meant every one of those decisions stayed reachable. The Flutter
side does what Flutter is good at — UI, navigation, state presentation —
and the Kotlin side owns the parts where streaming actually breaks. That
split is the whole design, and reconnect is where it pays off.

The code is public: [github.com/kpld/flutter-stream-probe](https://github.com/kpld/flutter-stream-probe).
If your player freezes when a camera reboots, the interesting question
isn't which framework the UI uses — it's who owns the reconnect state, and
whether you can reach the knobs when it misbehaves.
