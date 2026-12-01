# Third-Party Licenses

The `gows` binaries distributed at <https://github.com/bergpinheiro/gows/releases> embed the
third-party components below. Components marked **(call builds only)** ship only in the
call builds, not in the stable `v1.0.x` releases.

The full dependency list is recorded in `src/go.mod` and embedded in each binary
(inspect with `go version -m gows-amd64`).

---

## whatsmeow — MPL-2.0

WhatsApp Web multidevice protocol library by Tulir Asokan.

- Upstream: <https://github.com/tulir/whatsmeow>
- Fork used in these builds: <https://github.com/bergpinheiro/whatsmeow> (source of the exact
  MPL-covered files compiled into the binaries, per Mozilla Public License 2.0 §3.2)
- License: Mozilla Public License 2.0 — <https://www.mozilla.org/en-US/MPL/2.0/>

## meowcaller — MIT (call builds only)

WhatsApp VoIP Go library for whatsmeow, by Rajeh Taher (purpshell).
<https://github.com/purpshell/meowcaller>

```text
MIT License

Copyright (c) 2026 Rajeh Taher

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## libsignal — GPL-3.0

Signal protocol implementation in Go (`go.mau.fi/libsignal`, fork of
libsignal-protocol-go), used by whatsmeow for end-to-end encryption.
License: GNU General Public License v3.0 — <https://www.gnu.org/licenses/gpl-3.0.html>

## Pion (WebRTC stack) — MIT (call builds only)

`github.com/pion/*` packages (WebRTC, SRTP, RTP, ICE, …) used for the live-call
WebRTC bridge. License: MIT — <https://github.com/pion/webrtc/blob/master/LICENSE>

## gRPC-Go — Apache-2.0

`google.golang.org/grpc`. License: Apache License 2.0.

## Protocol Buffers (Go) — BSD-3-Clause

`google.golang.org/protobuf` and `github.com/gogo/protobuf`. License: BSD 3-Clause.

## Runtime C libraries

- **libvips** (image processing, via `github.com/h2non/bimg` [MIT]) — LGPL-2.1+
- **libopus / libopusfile** (audio codec, call builds only) — BSD-3-Clause

These are dynamically linked at runtime and provided by the runtime image, not
embedded in the `gows` binary.
