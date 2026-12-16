# HP ZBook Studio x360 G5 - OpenCore EFI Backup

- CPU: Intel Xeon E-2176M
- RAM: 32 GB
- GPU: Intel UHD P630 (NVIDIA Quadro P1000 disabled via -wegnoegpu)
- macOS: Sonoma 14.8.9
- SMBIOS: MacBookPro15,1

Serial numbers (SystemSerialNumber, MLB, SystemUUID, ROM) are redacted in config.plist.
Fill in your own values before use.

## Files

- `OC/config.plist` - current config with 9-port USBMap enabled, USBInjectAll disabled, XhciPortLimit off (updated 2026-12-16).
- `HP-ZBook-Studio-x360-G5-EFI-2026-12-16.zip` - slimmed EFI backup (OC folder: OpenCore.efi, config.plist, ACPI, Drivers, Kexts).

Note: the zip omits `OC/Resources`, `OC/Tools`, `AirportItlwm_Sonoma_14_4.kext` and `IntelBluetoothFirmware.kext` to keep the size down; download those kexts from their upstream projects before use. config.plist still references them.

Built-in HP HD Camera (05c8:0808) does not start under macOS due to non-compliant UVC 1.5 PROBE negotiation; works in Windows.
