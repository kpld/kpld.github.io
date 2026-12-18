---
layout: page
title: About
permalink: /about/
---

I'm Li Bo, a software engineer in Beijing with 20 years of commercial
C/C++ experience — Android native (NDK/JNI), audio/video communication,
embedded host software, and desktop Qt/MFC.

My main track is streaming players for non-standard sources: adding
private protocols to FFmpeg/ijkplayer and Media3 so a player can open
streams that stock players can't. Both implementations of my KDSP
private-protocol player — the ijkplayer one and the Media3 one — are
open source on [GitHub](https://github.com/kpld) and were verified on
real devices before publishing.

Background in short:

- **2010–2018, Beijing Union Voole** — Android set-top-box platform
  work: Android framework, a domestic TVOS, OS modification, Linux
  kernel configuration and trimming. Android TV is still Android; only
  the remote/focus interaction differs.
- **Private-cloud video product** — architected the product and led its
  PC client (end-to-end 1-to-1 call pipeline, NAT traversal, FFmpeg
  upgrade) and mobile port (screen casting, ijkplayer customization,
  RTP/RTSP/RTMP + WebRTC). Echo cancellation came from extracting and
  integrating WebRTC's AEC/AECM modules myself.
- **2023–2026, Qt engineer** — sole developer of Qt mesh-network
  management software for wireless ad-hoc chips: design, development,
  testing, releases.
- **Recent public work** — StreamProbe, a Flutter streaming probe with
  a hand-written Platform Channel to a native Media3 layer (no player
  plugin), verified on an HK1 BOX Android TV box, including RTSP
  playback with auto-reconnect; plus desktop tools like a cross-platform
  hex editor in C++.

I take freelance work in this area — private-protocol player diagnosis,
proof-of-concept, and production integration:
[Upwork profile](https://www.upwork.com/freelancers/~0176a0ae7100731865).
