---
title: "Adding a Private Protocol to ijkplayer: From URLProtocol to Real-Device Playback"
description: >-
  Industrial devices often stream raw H.264 over a private TCP/UDP protocol
  that stock players can't open. Instead of changing the device side, teach
  the player the protocol: adding a custom FFmpeg URLProtocol to ijkplayer,
  the build wiring, and three pitfalls found on real hardware.
date: 2026-12-18
categories: [Streaming, FFmpeg]
tags: [ffmpeg, ijkplayer, custom protocol, URLProtocol, android, streaming]
---

Industrial devices — cameras, encoders, all kinds of embedded terminals —
often emit raw H.264 over a private TCP/UDP protocol, and standard players
can't open those streams. When this requirement lands, there are usually two
ways out: change the server/device protocol (touching deployed hardware:
expensive and slow), or teach the player the protocol. This post is about
the second route — how I added a private protocol, `kdsp://`, to
ijkplayer/FFmpeg, from the protocol-layer code to playback on a real device,
including the pitfalls along the way.

<!-- more -->

## 1. First, work out what's missing: the protocol, or the decoding?

FFmpeg's input side has two layers:

- **Protocol layer (URLProtocol)** — decides where the bytes come from:
  a file, HTTP, RTSP, or your private channel.
- **Demuxer layer** — decides how the bytes are parsed: MP4, TS, or a raw
  H.264 stream.

In the vast majority of private-protocol cases, **the codec format is
standard (H.264/H.265/AAC); only the transport channel is private**. For
those, you only add a protocol layer and reuse the existing `h264` demuxer.
Don't start by writing a demuxer, and certainly don't touch the decoder.
Getting this layering judgement right changes the amount of work by an
order of magnitude.

## 2. Implementation: the skeleton of a URLProtocol

Add a new `kdsp.c` in libavformat. The core is three callbacks:
open / read / close.

```c
typedef struct KdspContext {
    int fd;                 /* TCP socket */
    /* private packet-header parsing state goes here */
} KdspContext;

static int kdsp_open(URLContext *h, const char *uri, int flags)
{
    KdspContext *c = h->priv_data;
    /* 1. parse kdsp://host:port
       2. establish the TCP connection
       3. send the private handshake / stream request */
}

static int kdsp_read(URLContext *h, unsigned char *buf, int size)
{
    KdspContext *c = h->priv_data;
    /* read from the socket, strip the private packet headers, and hand
       only the raw stream upward; handle short reads, headers split
       across read boundaries, and return EOF / an error code on drop */
}

static int kdsp_close(URLContext *h)
{
    /* close the socket, release state */
}

const URLProtocol ff_kdsp_protocol = {
    .name           = "kdsp",
    .url_open       = kdsp_open,
    .url_read       = kdsp_read,
    .url_close      = kdsp_close,
    .priv_data_size = sizeof(KdspContext),
};
```

Note that I did not implement `url_seek` — a raw TCP stream isn't seekable,
so returning "not supported" is correct. But do confirm the player's
buffering and progress-bar logic degrades gracefully on non-seekable input;
don't leave a landmine there.

`kdsp.c` alone isn't enough; it has to be wired into the build and
registration system in four places:

1. `libavformat/protocols.c` — add `extern const URLProtocol ff_kdsp_protocol;`
   and the corresponding entry in the protocol table.
2. `libavformat/Makefile` — add `kdsp.o` to `OBJS`.
3. Build configuration — `--enable-protocol=kdsp`, and confirm
   `--enable-demuxer=h264` is on (the raw stream depends on it for parsing).
4. If the protocol internally opens a nested lower-level connection (say, a
   signalling channel first), newer FFmpeg versions require
   `ffurl_open_whitelist` instead of the old `ffurl_open`, or the nested
   open gets rejected by the whitelist mechanism.

## 3. Three pitfalls I actually hit

**Pitfall 1: the player layer's protocol whitelist.**
ijkplayer carries protocol whitelists at both the Java layer and the
ijkavformat layer. A new protocol that isn't on the list gets rejected
right at the `avformat_open_input` stage, and the error message is not
exactly self-explanatory. `kdsp` has to be added to the whitelist
explicitly (the protocol whitelist configuration on the Java side in
`IjkMediaPlayer`, plus the native side). If you don't get past this gate,
nothing downstream matters — the stream simply won't open.

**Pitfall 2: don't convert Annex B to AVCC.**
The device's raw stream is Annex B format (`00 00 00 01` start codes). At
one point I "helpfully" converted it to AVCC (length-prefixed) before
feeding the decoder, and both decoders silently refused it — no error,
just no picture. Switching back to passing Annex B through untouched made
it work immediately. Lesson: in the raw-stream feeding path, don't be
clever; give the decoder what it recognises. And for "silent refusal"
problems, don't guess — capturing a reference stream that plays and
comparing byte by byte is the fastest way to find the difference.

**Pitfall 3: disprove the hypothesis with an experiment before changing code.**
During debugging I suspected buffer size was the culprit behind stuttering,
ran a controlled experiment, and the hypothesis was disproved — the real
problem was elsewhere. Playback problems are exactly where tweaking
parameters on intuition hurts most. Have the server push a `testsrc` test
stream with timestamps and frame counters burned into the picture: whether
it played, whether frames were dropped — your eyes can verify it directly,
which beats guessing from logs.

## 4. Verification: three implementation routes, all working

I built the same protocol three ways, and all three were verified playing
on a real device (OnePlus Ace 2 Pro):

- **The native ijkplayer route** (the one in this post): protocol-layer C
  code plus the `h264` demuxer.
  ([private-protocol-player-demo](https://github.com/kpld/private-protocol-player-demo))
- **A GSYVideoPlayer port**: moving `kdsp.c` into CarGuo's ijkplayer
  `ffmpeg-5.0` branch (FFmpeg n5.1.10). The change points correspond
  exactly to the four wiring spots above, which shows the approach carries
  across FFmpeg versions.
  ([kdsp-gsy-demo](https://github.com/kpld/kdsp-gsy-demo))
- **The Media3 route**: a custom `DataSource` plus a custom `Extractor` in
  Java, no FFmpeg involved. When the protocol logic can live entirely at
  the application layer and you don't need codec-level control, this route
  is lighter; when you need deep protocol/codec control or cross-platform
  reuse, take the FFmpeg route.
  ([kdsp-media3-demo](https://github.com/kpld/kdsp-media3-demo))

For self-testing, a small script simulating the device pushing a stream is
enough — no need to wait for real hardware to be on your desk.

## 5. When is this approach the right one?

- The device-side protocol can't change (deployed devices, third-party
  firmware), but the codec format is standard.
- The existing player (an ijkplayer-family player) works fine otherwise
  and is only missing an entry point.
- You need to land on Android quickly, and may later port to desktop or
  other platforms (the protocol-layer C code is reusable).

Conversely, if the codec format itself is private too — private frame
structure, private compression — that's a different order of work. Do
format reverse-engineering and a feasibility assessment first; don't just
start building.

---

*I do diagnosis, proof-of-concept, and production integration for this kind
of private-protocol streaming: if your player can't open a private stream,
or you want to confirm feasibility cheaply before committing to full
development, get in touch. Code examples are on
[GitHub](https://github.com/kpld) — all three KDSP implementations
(ijkplayer, GSYVideoPlayer and Media3) are open source there.*
