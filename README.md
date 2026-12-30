# ps5-payload-dev-modules

Reusable modules for PS5 payload apps. Each module lives in `modules/<name>/` and has its own
releases, tagged `<name>/vX.Y.Z`. Apps copy a module in at a tag, into `third_party/<name>/`.

To release a module, run **Promote stable release** on `dev` with its new tag. The workflow
tags the commit and moves `main` to it.

| Module | What it does | Latest |
|---|---|---|
| `log-upload` | Users send their app's logs from the PS5 to one Cloudflare Worker, grouped per app | not released yet |

## License

GPL-3.0-or-later