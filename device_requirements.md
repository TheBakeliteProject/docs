# Device Requirements

All official TheBakeliteProject kernel builds for supported Samsung MT6768 devices **MUST** meet the following technical requirements.

The use of "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" is per the IETF standard defined in [RFC 2119](https://tools.ietf.org/html/rfc2119).

 1. Kernel-side SELinux support **MUST** remain enabled and functional (**Enforcing**-capable) in release builds. Workarounds that force SELinux permissive in kernel space **MUST NOT** be included by default.

 2. Exact kernel sources used to produce each release **MUST** be publicly available. Prebuilt stock kernels **SHOULD NOT** be used.

 3. Kernel builds **MUST NOT** include unused `defconfig` entries, dead drivers, obsolete patches, placebo tweaks, or anything that introduces unnecessary or unwanted behavior.

 4. Encryption and storage/crypto drivers required for stock data encryption **MUST** remain enabled and functional to protect user data security and privacy.

 5. Overclocking, aggressive undervolting/overvolting, disabled thermal or battery safety limits, or any modification that could cause hardware damage or instability **MUST NOT** be included.

 6. All kernel contributions **MUST** be **GPLv2** licensed.

 7. Copyright notices and commit attribution (`Author`, `From:`, `Signed-off-by:`) from upstream Linux/ACK, Samsung OSRC, or other developers **MUST NOT** be removed. Existing headers are only ever added to, never modified or stripped.

 8. Device-specific fixes for individual MT6768 models **MUST NOT** be hardcoded into common MT6768 code when they impact other supported models; isolate them via `defconfig`, DTS/DTBO, or proper guards.

 9. Kernel builds **MUST** compile cleanly for the target `defconfig` (including kernel image and DTB/DTBO when DTS files change) using `[project toolchain]`, without introducing new critical `Kbuild`, `Kconfig`, or `DTC` errors.

10. Release kernel builds **MUST** be boot-tested on real target hardware before being tagged as `stable`.

11. Build artifacts (`out/`, `Image*`, `*.dtb`, `*.dtbo`, `*.ko`, temporary logs) **MUST NOT** be committed to the repository.

> **INFO:** Exceptions to some requirements **MAY** be granted when compliance is technically infeasible or disproportionately difficult due to device-specific hardware or firmware limitations. Exceptions will not be granted simply to defer work that can reasonably be fixed.