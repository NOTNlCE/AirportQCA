# AirportQCA for macOS Tahoe

`AirportQCA.kext` brings native Wi-Fi to the Qualcomm Atheros QCA9377 PCIe adapter (`168c:0042`). On the tested OpenCore system, macOS displayed networks on both bands, connected to a WPA2-Personal network on 5 GHz, and restored scanning and connectivity after system sleep.

This is a fork of a fork to add Killer 1435 Support on my XPS 9380.

This Wi-Fi-only project is a fork of [Xtuber14/AirportQCA](https://github.com/Xtuber14/AirportQCA).

> [!NOTE]
> This is a hobby project developed with extensive AI assistance and validated on physical hardware through trial and error. No professional macOS or Hackintosh developer directed the fork's changes. Keep a bootable backup EFI for testing a kernel extension.

## What works

- **Native Wi-Fi controls.** Scan and connect from the macOS Wi-Fi menu or System Settings.
- **Dual-band discovery.** Both 2.4 GHz and 5 GHz networks appeared in scans. The recorded association and data test used 5 GHz.
- **WPA2-Personal and internet access.** The recorded connection used 5 GHz channel 48 at 80 MHz. The QCA9377 interface carried the system's default route.
- **Sleep and wake.** Wi-Fi resumed scanning and reconnected to a saved network through two system sleep/wake cycles. The maintainer observed no noticeable drop in internet speed after wake. No controlled throughput benchmark was recorded.

The driver boots Qualcomm firmware over the ath10k BMI, Copy Engine, HTC, and WMI paths, exchanges data over HTT, and integrates with Tahoe's IO80211 and Skywalk interfaces. Skywalk power callbacks trigger radio recovery after system sleep.

## Tested compatibility

| Item | Observed on the test system |
| --- | --- |
| macOS | Tahoe 26.7.3 (`25G342`), Intel `x86_64` |
| Host | OpenCore Hackintosh, Intel Core i5-11400F, SMBIOS `MacPro7,1` |
| Adapter | Qualcomm Atheros QCA9377 hw1.0, PCI `168c:0042`, revision `0x31` |
| Card subsystem | Lenovo `17aa:0901`, with matching board calibration bundled |
| Firmware | `WLAN.TF.2.1-00021-QCARMSWP-1` |
| Router configuration | WPA2-Personal infrastructure network, 5 GHz, channel 48, 80 MHz. Router model and firmware were not recorded. |
| Wi-Fi interface | `en1` carried the default route on this host. The interface name can vary. |

Compatibility has been verified on one macOS build and one card subsystem. Cards with the same PCI ID can require different board calibration. The build uses Tahoe's private Wi-Fi interfaces, so validate the ABI against the exact macOS build before testing elsewhere. Other router models and configurations, 2.4 GHz association, WPA3/SAE, and enterprise authentication remain unverified. AirDrop and Continuity require features outside this driver's infrastructure Wi-Fi scope.

See the [compatibility report](docs/QCA9377_WIFI_COMPATIBILITY.md) for board data provenance, firmware details, the tested executable UUID and SHA-256, and host-side test commands.

## Build from source

The tested toolchain was Xcode 26.5 (`17F42`) with the macOS 26.5 SDK. Use a macOS SDK that includes the Kernel.framework headers and have `make`, `xxd`, and Python 3 available. The checkout includes the firmware and the WCL and Apple80211 headers used by its build.

```sh
git clone --branch qca9377-wifi https://github.com/NavajyotiBayan/AirportQCA.git
cd AirportQCA
xcodebuild -version
xcrun --show-sdk-path
make -C kext -j4 QCA_SCAN_TEST=ath10k-join
```

The default build creates `build/AirportQCA.kext` and checks the Mach-O header and Info.plist.

| Build setting | Value |
| --- | --- |
| `QCA_SCAN_TEST` | `ath10k-join` enables the tested scan and association path |
| `SDKROOT` | Auto-detected with `xcrun`. Override to select another installed SDK. |
| `BUILD_DIR` | Defaults to `../build`, relative to `kext/` |
| Architecture and Wi-Fi ABI | `x86_64` and `__MAC_26_0` in the Makefile |

Run the ABI check on the machine and macOS build that will boot the kext. The validator reads that system's boot kernel collection.

```sh
dwarfdump --uuid build/AirportQCA.kext/Contents/MacOS/AirportQCA
PYTHONDONTWRITEBYTECODE=1 python3 tools/kextabi/validate.py \
  build/AirportQCA.kext/Contents/MacOS/AirportQCA
```

## Install with OpenCore

1. Keep a bootable copy of your working EFI and use a separate test EFI. Copy `build/AirportQCA.kext` into its `EFI/OC/Kexts/` directory.
2. In `EFI/OC/config.plist`, enable one `AirportQCA.kext` entry under `Kernel > Add`. If a copy is already configured, replace the bundle and reuse the entry.

   | Key | Value |
   | --- | --- |
   | `Arch` | `x86_64` |
   | `BundlePath` | `AirportQCA.kext` |
   | `Enabled` | `true` |
   | `ExecutablePath` | `Contents/MacOS/AirportQCA` |
   | `PlistPath` | `Contents/Info.plist` |

3. Boot through the test EFI and compare the loaded kext UUID with the UUID printed during verification.
4. Check that both bands appear in the Wi-Fi menu, then connect to a saved WPA2-Personal network and verify that internet traffic uses the Wi-Fi interface. Repeat the scan and reconnect check after two system sleep/wake cycles.

## Diagnostics

Run these commands after boot or wake. If Wi-Fi fails, capture the output before rebooting.

```sh
sw_vers
kmutil showloaded | grep AirportQCA
route -n get default | grep 'interface:'
ioreg -l -w0 | grep -E '"QCA(StartStage|JoinState|JoinHandshakeOutcome|ScanCmdRet|PowerEventSource|SleepCount|WakeCount|WakeStage)"'
```

| What to check | Expected result on the tested system |
| --- | --- |
| Firmware startup | The QCA PCI device reports `QCAStartStage=fw-done`. |
| Association | `QCAJoinState=connected` and `QCAJoinHandshakeOutcome=connected`. |
| Scan request | `QCAScanCmdRet=0x00000000` after successful scan submission. Verify SSID visibility in the Wi-Fi menu. |
| Network path | The default route uses the Wi-Fi interface while testing Wi-Fi traffic. |
| Wake recovery | After sleep, `QCAPowerEventSource=skywalk-interface`, `QCAWakeStage=done`, and the sleep and wake counters advance. |

When reporting a result, include the macOS build, PCI and subsystem IDs, loaded kext UUID, router model and firmware if known, security mode, band, channel, and whether scanning, association, and routing worked before and after wake.

## Credits and licensing

- Xtuber14 and the AirportQCA contributors created the original QCA9377 macOS driver. This fork retains their Git history and source notices. [Xtuber14/AirportQCA](https://github.com/Xtuber14/AirportQCA)
- Laobamac's itlwm fork is the reference for WCL. OpenIntelWireless's AirportItlwm is a reference for native Wi-Fi and Skywalk integration. [laobamac/itlwm](https://github.com/laobamac/itlwm) · [OpenIntelWireless/itlwm](https://github.com/OpenIntelWireless/itlwm)
- The Linux wireless and ath10k contributors provided the reference for Qualcomm firmware boot, DMA, WMI, and HTT. [Linux ath10k](https://wireless.docs.kernel.org/en/latest/en/users/drivers/ath10k.html)
- Qualcomm Atheros supplied the firmware and board data distributed through linux-firmware. [Firmware provenance](docs/QCA9377_WIFI_COMPATIBILITY.md#board-data-provenance) · [Qualcomm firmware license](firmware/ath10k/LICENSE.QualcommAtheros_ath10k)
- Apple XNU and IOKit are references for kernel integration. OpenCore provides the bootloader and the reference for prelinked kext injection. [Apple XNU](https://github.com/apple-oss-distributions/xnu) · [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg)
- Misternear's independent Wi-Fi fork served as a reference for the organization of this guide. [misternear/AirportQCA](https://github.com/misternear/AirportQCA)

The fork retains the upstream [GNU GPL v3 license](LICENSE). Bundled firmware and third-party files retain their own terms and notices.
