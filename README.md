# ISA OPTION ROM

This 8-bit ISA card features an onboard SST39SF010 flash ROM, organized into
four 32 KiB banks, designed to function as a legacy BIOS Option ROM. The ROM can
be mapped to standard upper memory regions such as `0xC0000`, `0xC8000`,
`0xD0000`, or `0xD8000` - locations traditionally scanned by the BIOS during
POST. Both the active memory address and the selected ROM bank are configurable
via two 2-bit DIP switches, allowing flexible deployment of multiple ROM images.
This setup enables the card to seamlessly integrate custom firmware extensions
into the boot process without requiring BIOS modification or OS-level drivers.