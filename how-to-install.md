# How to install llreplace

Each [release](https://github.com/landenlabs/llreplace/releases) has `llreplace-<version>-x64.zip`, which contains:

| File | What it is |
|------|------------|
| `llreplace.exe` | The command line tool (signed). Runs on its own if you just want to copy it somewhere |
| `llreplace-<version>-x64.msix` | Signed MSIX package that installs `llreplace.exe` and puts the `llreplace` command on your PATH |
| `llreplace.cer` | Public half of the signing certificate |
| `install-msix.ps1` / `uninstall-msix.ps1` | Install and remove scripts |

`llreplace.exe` and the `.msix` are also attached to the release on their own. Both are signed with the same certificate.

## Install

1. Right-click the zip, choose **Properties**, tick **Unblock**, click **OK**, then extract it.
2. In a normal (non-admin) PowerShell in the extracted folder, run:

   ```powershell
   powershell -ExecutionPolicy Bypass -File .\install-msix.ps1
   ```

3. Open a new terminal and run `llreplace -?`.

The script does the following:
- It adds the signing certificate to `LocalMachine\TrustedPeople`. This needs one UAC prompt and is skipped if the certificate is already trusted.
- It installs the MSIX for your user, replacing any older version.
- The package registers an *app execution alias* `llreplace.exe` in `%LOCALAPPDATA%\Microsoft\WindowsApps`. That folder is on the PATH by default, so `llreplace` runs from cmd, PowerShell and Windows Terminal. The tool has no Start menu entry.

If `llreplace` isn't found, check **Settings → Apps → Advanced app settings → App execution aliases** and make sure `llreplace` is on. If an older copy of `llreplace.exe` sits in a folder earlier on your PATH (for example `c:\opt\bin`), that copy runs instead; the script warns you when this happens.

### Without the MSIX

To skip the package, copy `llreplace.exe` to any folder on your PATH. It's signed, but Windows shows the publisher as unverified unless the certificate is trusted (see below).

## About the signing certificate

Release builds are signed with a **self-signed** certificate (`CN=LanDen Labs`). No commercial CA is used.

| Windows check | Does the self-signed certificate help? |
|---------------|----------------------------------------|
| MSIX signature check (`Add-AppxPackage`) | **Yes.** Once the certificate is in *Trusted People*, the package installs without Developer Mode. |
| Authenticode on `llreplace.exe` | Partly. The signature proves the file wasn't changed, but Windows shows the publisher as unverified because the certificate isn't in a trusted root. |
| Microsoft Defender SmartScreen | No. A new download can still show *"Windows protected your PC"*; choose **More info → Run anyway**. Unblocking the zip before you extract it avoids most of these prompts. |
| Smart App Control (Windows 11) | **No.** It only accepts certificates from the Microsoft Trusted Root Program. If it blocks `llreplace`, it has to be turned off. |
| Work-PC policy (WDAC, sideloading) | No. Ask IT. |

A new self-signed certificate is created for each CI release, so each release you install leaves its own certificate. `uninstall-msix.ps1` removes all of them. Local builds made with `scripts\build-dist.ps1` reuse a single certificate from `CurrentUser\My`.

Every LanDen Labs tool is signed with the same certificate subject (`CN=LanDen Labs`), so once one is trusted the others install without another UAC prompt.

## Uninstall

```powershell
powershell -ExecutionPolicy Bypass -File .\uninstall-msix.ps1            # package + certificate(s)
powershell -ExecutionPolicy Bypass -File .\uninstall-msix.ps1 -KeepCert  # package only
powershell -ExecutionPolicy Bypass -File .\uninstall-msix.ps1 -KeepApp   # certificate only
powershell -ExecutionPolicy Bypass -File .\uninstall-msix.ps1 -WhatIf    # preview
```

You can also remove the package from **Settings → Apps → Installed apps → llreplace**. That leaves the certificate in place.

The script only removes **self-signed** `CN=LanDen Labs` certificates. It keeps them if another LanDen Labs package, such as another ll* tool, is still installed; pass `-Force` to remove them anyway.

## Build a signed zip yourself

```powershell
install.bat                                                       # Release build (or build Release in Visual Studio)
powershell -ExecutionPolicy Bypass -File scripts\build-dist.ps1   # -> dist\llreplace-<version>-x64.zip
```

This needs the Windows SDK (`makeappx.exe`, `signtool.exe`). If you pass `-PfxPath` / `-PfxPassword` or `-CertThumbprint`, that certificate is used instead of the self-signed one. Use `-ExePath` to pick a specific `llreplace.exe`.

In CI (`.github/workflows/build.yml`) the repo secrets `MSIX_CERT_BASE64` (base64 `.pfx`) and `MSIX_CERT_PASSWORD` select a real certificate. Without them, a new self-signed certificate is generated for each build and its private key is thrown away afterwards.

## macOS

Each release also has two macOS files. Both are universal binaries (Apple Silicon and Intel):

| File | What it is |
|------|------------|
| `llreplace-<version>-macos.pkg` | Installer that puts `llreplace` in `/usr/local/bin`, which is on the default PATH |
| `llreplace-<version>-macos.zip` | The bare `llreplace` binary, if you'd rather copy it yourself |

### Install the pkg

Double-click the `.pkg` and follow the installer, then open a new Terminal and run `llreplace -?`.

If macOS says the package "can't be opened" or is from an unidentified developer, the build wasn't
Developer ID signed and notarized. Either open **System Settings → Privacy & Security** and click
**Open Anyway**, or install it from Terminal, which skips that check:

```sh
sudo installer -pkg ~/Downloads/llreplace-<version>-macos.pkg -target /
```

### Use the zip instead

```sh
unzip llreplace-<version>-macos.zip
xattr -d com.apple.quarantine llreplace     # only needed if it was downloaded with a browser
sudo mv llreplace /usr/local/bin/
```

### Uninstall on macOS

```sh
sudo rm /usr/local/bin/llreplace
sudo pkgutil --forget com.landenlabs.llreplace
```

### Build the pkg yourself

```sh
scripts/build-dist-mac.sh          # -> dist/llreplace-<version>-macos.pkg and .zip
```

It uses the Release binary from `build/Release` or `DerivedData/Build/Products/Release`, or the one
you pass with `-b`. The binary must be universal.

In CI, the repo secrets `MACOS_CERT_P12_BASE64` (base64 `.p12` with *Developer ID Application* and
*Developer ID Installer* identities) and `MACOS_CERT_PASSWORD` turn on Developer ID signing. Adding
`NOTARY_APPLE_ID`, `NOTARY_TEAM_ID` and `NOTARY_PASSWORD` (an app-specific password) also notarizes
and staples the pkg, so it opens with no warning. Without these secrets the binary is ad-hoc signed
and the pkg is unsigned.
