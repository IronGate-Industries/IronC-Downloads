# IronC Early Access downloads

IronC is a Java 21 desktop IDE for C and C++. The [Releases page](https://github.com/IronGate-Industries/IronC-Downloads/releases)
is the destination for packaged builds. The legacy feed still serves Windows
x64 versions 0.1.1 and 0.1.2 during the transition.

## Install on Windows x64

1. Download the ZIP and compare its SHA-256 with the published checksum.
2. In File Explorer, select **Extract all** and open the extracted folder.
3. Double-click **IronC.exe**. Java is included.
4. Keep versions in separate folders when switching build waves.

To calculate the checksum in PowerShell, run
`Get-FileHash .\IronC-Windows-x64-VERSION.zip -Algorithm SHA256`.
The legacy signed manifest contains the package hash. The IronC source checkout
also includes `tools/verify-published-release.sh` to check the signature and hash.

An unsigned launcher may trigger a Windows **Unknown publisher** or SmartScreen
prompt. Verify the download and follow your device policy. If the policy permits
it, SmartScreen may show **More info** and then **Run anyway**. Ask your
administrator if a managed device blocks IronC.

## Switching from the legacy updater

IronC 0.1.2 and earlier use the legacy feed. When a Releases-compatible build
is published, download and extract it manually once. Later builds can read
signed Releases metadata and choose a version through **Browse IronC Build Waves**.

This distribution currently targets Windows x64. Arduino CLI and board cores
are separate requirements. [Source, setup, and known issues](https://github.com/IronGate-Industries/IronC/tree/arduino-runtime-candidate)
