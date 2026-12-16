---
layout: default
title: ThinkPad E14 Gen 2 (06cb:00da) の指紋認証を Ubuntu / Linux Mint 向けに汎用化・公開しました
date: 2026-12-16
description: "Synaptics 06cb:00da 指紋リーダー向けに synaTudor + 00da パッチを Ubuntu 24.04 / Linux Mint 22.3 対応へ修正・汎用化し、GitHub で公開しました。"
---

<div data-lang-content="ja" markdown="1">

# ThinkPad E14 Gen 2 (`06cb:00da`) の指紋認証を Ubuntu / Linux Mint 向けに汎用化・公開しました

Linux Mint 22.3（Ubuntu 24.04 ベース）上の ThinkPad E14 Gen 2 に搭載されている Synaptics 指紋リーダー（USB ID `06cb:00da`）は、標準の `libfprint` / `fprintd` ではデバイスが認識されません。

既存の [`Popax21/synaTudor`](https://github.com/Popax21/synaTudor) および `06cb:00da` 向けパッチ [`francescomcrtl/synaptics-00da-linux`](https://github.com/francescomcrtl/synaptics-00da-linux)（GPL-2.0）をベースに、Debian / Ubuntu 24.04 / Linux Mint 22 系でもそのままビルド・導入できるように修正・汎用化したリポジトリを公開しました。

## 主な修正・汎用化ポイント

1. **`libfprint-tod/meson.build` の udev ルール配置先修正**
   `udevdir` 変数直下ではなく `udevdir/rules.d` に `60-tudor-libfprint-tod.rules` を配置するよう修正しました。
2. **`download_driver.sh` の DLL 名フォールバックと SHA-256 検証**
   Lenovo 公式パッケージ（`r19fp02w.exe`）内の `104` / `108` 両方の DLL 名に対応し、インストーラの SHA-256 ハッシュ検証（`SKIP_DRIVER_HASH_CHECK=1` で例外回避可）を追加しました。
3. **`install.sh` のディストロ自動判別**
   `/etc/os-release` から Debian/Ubuntu/Linux Mint（`apt-get`）と Arch/CachyOS（`pacman`）を自動判別し、依存導入および `fprintd-enroll` / `pam-auth-update --enable fprintd` まで案内します。

## 実機での確認結果

ThinkPad E14 Gen 2（Linux Mint 22.3）にて `fprintd-enroll`・`fprintd-verify` および PAM 認証（ログイン・`sudo`）の動作を確認済みです。

## 権利・ライセンスについて

本リポジトリは元の `synaptics-00da-linux` と同じく **GPL-2.0** であり、プロプライエタリな Windows ドライババイナリ自体は一切含んでいません（ビルド時に利用者の環境で公式配布元から取得・ハッシュ検証する方式です）。

## リンク

- [377H-Miru/synaptics-00da-linux (GitHub)](https://github.com/377H-Miru/synaptics-00da-linux)
- [Popax21/synaTudor (Upstream)](https://github.com/Popax21/synaTudor)
- [francescomcrtl/synaptics-00da-linux (Base 00da patches)](https://github.com/francescomcrtl/synaptics-00da-linux)

</div>

<div data-lang-content="en" markdown="1">

# Publishing a Ubuntu / Linux Mint Universal Installer for ThinkPad E14 Gen 2 (`06cb:00da`) Fingerprint Reader

The Synaptics fingerprint reader (`06cb:00da`) on the ThinkPad E14 Gen 2 is not supported out of the box by upstream `libfprint` / `fprintd` on Ubuntu 24.04 / Linux Mint 22.3.

Building on [`Popax21/synaTudor`](https://github.com/Popax21/synaTudor) and [`francescomcrtl/synaptics-00da-linux`](https://github.com/francescomcrtl/synaptics-00da-linux) (GPL-2.0), I adapted and published a universal installer/patch set supporting both Debian/Ubuntu/Linux Mint and Arch-based distributions.

## Key Changes

1. **udev rules install path (`libfprint-tod/meson.build`)**: Install `60-tudor-libfprint-tod.rules` under `udevdir/rules.d` so udev picks it up on Debian/Ubuntu/Mint.
2. **Driver DLL fallback & SHA-256 check (`download_driver.sh`)**: Support both `104` and `108` DLL filenames from Lenovo's official `r19fp02w.exe` and verify its SHA-256 checksum (with `SKIP_DRIVER_HASH_CHECK=1` override).
3. **Multi-distro `install.sh`**: Auto-detect Debian/Ubuntu/Linux Mint (`apt-get`) vs Arch/CachyOS (`pacman`) and guide `fprintd-enroll` / `pam-auth-update --enable fprintd`.

## Verification & Licensing

Verified `fprintd-enroll`, `fprintd-verify`, and PAM (`sudo` / login) on ThinkPad E14 Gen 2 (Linux Mint 22.3). Released under **GPL-2.0**; no proprietary Windows driver binaries are redistributed in the repository.

## Links

- [377H-Miru/synaptics-00da-linux (GitHub)](https://github.com/377H-Miru/synaptics-00da-linux)
- [Popax21/synaTudor (Upstream)](https://github.com/Popax21/synaTudor)
- [francescomcrtl/synaptics-00da-linux (Base 00da patches)](https://github.com/francescomcrtl/synaptics-00da-linux)

</div>
