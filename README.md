<p align="center">
  <img src="brand/codravel-icon-128.png" width="96" height="96" alt="Codravel">
</p>

<h1 align="center">Codravel releases</h1>

<p align="center"><b>Installers and the signed update feed for Codravel, a secure workspace for running many AI coding agents at once.</b></p>

<p align="center">
  Windows · Linux &nbsp;·&nbsp; Apache-2.0 &nbsp;·&nbsp; by <a href="https://sjd.co.il">SJD AI Labs</a>
</p>

---

This repository holds only what an installed Codravel needs to update itself, and the installers for a first install. The source code is kept in a private repository.

## Download

Every version is a [release](../../releases). Take the newest one:

- Windows 10 and 11: `Codravel_<version>_x64-setup.exe` (per user, no administrator rights).
- Linux x86_64: `Codravel_<version>_amd64.AppImage`, or the `.deb` for Debian and Ubuntu.

Once installed, Codravel checks this feed for new versions and offers to install them; nothing is installed without your click.

## Check what you downloaded

- **Update feed.** Each installer has a `.sig` file. Codravel installs an update only when its signature matches the update key built into the app.
- **Windows.** The programs and the installer are signed with Codravel's own certificate, `keys/codravel-codesign.cer` (publisher "SJD · Shomron Joseph David"). It is self-signed, so Windows shows the publisher only where that certificate is trusted.
- **Linux.** `SHA256SUMS` lists the packages and `SHA256SUMS.asc` signs it with Codravel's GPG key, `keys/codravel-signing-key.asc` (fingerprint `66E0 77D8 6B1B ED34 6BD2 5A06 702E 2FDE A2A0 EDFE`):

  ```
  gpg --import keys/codravel-signing-key.asc
  gpg --verify SHA256SUMS.asc SHA256SUMS
  sha256sum -c SHA256SUMS
  ```

## Security

Report a security problem privately to **office@sjd.co.il** ([SECURITY.md](SECURITY.md)).

---

<p align="center">
  <a href="https://sjd.co.il"><img src="brand/sjd-mark-120.png" width="48" height="48" alt="SJD"></a><br>
  Codravel is made by <a href="https://sjd.co.il">SJD AI Labs</a> · Shomron Joseph David
</p>
