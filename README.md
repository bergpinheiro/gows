# GOWS

WhatsApp golang based engine for [WAHA](https://waha.devlike.pro/) — **binary repository**.

This repository hosts binary releases built from a private fork of
[devlikeapro/gows-plus](https://github.com/devlikeapro/gows-plus). The original GOWS engine is
developed by [devlikeapro](https://github.com/devlikeapro) and is available for the
[**WAHA PRO**](https://waha.devlike.pro/pricing/) tier.

## Release channels

| Tag | Channel | Contents |
| --- | --- | --- |
| `v1.0.x` | stable (Latest) | production engine — no calls feature |

Each release ships `gows-amd64`, `gows-arm64` and `gows.proto`.

## Credits

- **[devlikeapro](https://github.com/devlikeapro)** — original GOWS engine and the
  [WAHA](https://waha.devlike.pro/) project this engine serves.
- **[whatsmeow](https://github.com/tulir/whatsmeow)** by Tulir Asokan — the WhatsApp Web
  multidevice protocol library (MPL-2.0). Fork with the patches used in these builds:
  [bergpinheiro/whatsmeow](https://github.com/bergpinheiro/whatsmeow).
- **[meowcaller](https://github.com/purpshell/meowcaller)** by Rajeh Taher (purpshell) — WhatsApp
  VoIP library powering the calls channel (MIT). *(call builds only)*
- **[Pion](https://github.com/pion)** — WebRTC stack for the live-call bridge (MIT). *(call builds only)*

Full attribution and license texts: see [THIRD-PARTY-LICENSES.md](./THIRD-PARTY-LICENSES.md) in this repository.
