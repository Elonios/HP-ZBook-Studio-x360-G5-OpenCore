# HP ZBook Studio x360 G5 - OpenCore EFI Backup

- CPU: Intel Xeon E-2176M
- RAM: 32 GB
- GPU: Intel UHD P630 (NVIDIA Quadro P1000 disabled via -wegnoegpu)
- macOS: Sonoma 14.8.9
- SMBIOS: MacBookPro15,1

Serial numbers (SystemSerialNumber, MLB, SystemUUID, ROM) are redacted in config.plist.
Fill in your own values before use.

Note: built-in HP HD Camera (05c8:0808) does not start under macOS due to non-compliant UVC 1.5 PROBE negotiation; works in Windows. USBMap (9 ports) is applied in the live EFI.
