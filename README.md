# 2FAuth for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[2FAuth](https://github.com/Bubka/2FAuth)
— a self-hosted two-factor authentication manager:
store your 2FA accounts and generate TOTP, HOTP
and Steam Guard codes — for TerraMaster NAS
devices running TOS 7.0+.

Single container, no external database (SQLite).
Packaged from the official 2FAuth container image,
`2fauth/2fauth:9.1.0` (amd64 + arm64). The account
database, storage and a randomly generated
encryption key are stored in the TOS data folder.

## License

2FAuth is licensed under the **AGPL-3.0**; see
`upstream-LICENSE.txt`.

## First run

Open the app from the TOS desktop and register
your account on first start, then consider
disabling public registration in the settings.
The encryption key is generated randomly on first
start and saved as `.app_key` in the TOS data
folder — keep it private and backed up, as your
stored secrets cannot be decrypted without it.
The connection is unencrypted HTTP, so use it only
on a trusted LAN and never expose it to the
internet. The first download is about 43 MB.

## Package contents

The submitted package
(`twofauth-fe2131art.tar.gz`, one per architecture)
contains `config.ini`, `docker-compose.yml`,
`twofauth-fe2131art.lang` and `twofauth-fe2131art.svg`.
Run `python3 build_packages.py` to rebuild both
packages deterministically; the resulting sha256
values match the submitted release assets.
