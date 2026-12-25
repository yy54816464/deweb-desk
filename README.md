# DeWeb Desk

DeWeb Desk is the on-chain desktop for the TapeOut ecosystem: the latest Android, Windows PC and Web Desk source snapshots, collected in one repository.

## Contents

- `android/` — Android shell, **Android 443** (`versionCode 443`, `com.deweb.shell`). Wallet namespace isolation, shortcut sites, multi-window and on-chain Web Desk flows.
- `pc/` — Windows PC Shell, **0.1.18** (WPF + WebView2). Wallet request lifecycle, OKX external-link handling, site-window isolation and update tooling.
- `web/` — Web Desk, build **4EBD7464** (`499,972` bytes). Session-isolated encrypted cloud sync, LWW settings/folders/wallpaper, security headers and regression tests.

## TapeOut

DeWeb Desk is built for the **TapeOut** on-chain ecosystem. The Web Desk includes the TapeOut official protocol (`https://tapeout.net/`) and the TapeOut app directory (`https://tapeout.link/`).

## Source origins

- Android: `https://github.com/yy54816464/deweb-desktop-android` (main `d85b6ae`)
- PC: `https://github.com/yy54816464/deweb-desktop-pc` (main `b72e0ae`)
- Web: `https://github.com/yy54816464/deweb-desktop-web` (main `c1bbe5d`)

## License

MIT. See `LICENSE`; each subdirectory keeps its own `LICENSE`, third-party notices and license files.
