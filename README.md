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

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network. Privacy policy URL: https://github.com/fe2131-art/tos-2fauth#privacy-policy

## Third-party API disclosure

Third-party API disclosure: this packaging adds no third-party API calls, analytics or telemetry of its own. Any external connections are made by the upstream application itself as part of its own features (such as integrations, notifications or update checks that the user configures or enables), sending only the data needed for those features to the destinations involved; see the upstream documentation linked above for details.
