# theBakeliteProject - Docs for Bug Hunters/Testers

## Bug Hunters & Testers Guidelines

Thank you for helping improve **TheBakeliteProject**. Bug hunters and testers play a critical role in keeping the kernel stable, secure, and reliable across supported Samsung MT6768 devices (including A22, M32, M22, and F22).

The use of "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" is per the IETF standard defined in [RFC 2119](https://tools.ietf.org/html/rfc2119).

### Scope

Valid reports include reproducible issues in `kernel_samsung_mt6768` such as:

- Bootloops, kernel panics, random reboots, and freezes
- Hardware/subsystem regressions (display, touchscreen, Wi-Fi/Bluetooth, audio, camera, charging, battery, thermal, RIL, encryption)
- Build failures or broken `defconfig` / DTS targets
- Kernel security vulnerabilities (privilege escalation, memory corruption, arbitrary read/write, info leaks)

### Reporting Regular Bugs

When opening a public bug report, you **MUST** include:

1. **Device model and codename** (e.g., Galaxy A22 / `a22`, M32 / `m32`, M22 / `m22`, F22 / `f22`).
2. **Exact kernel build** (branch, commit hash, release tag, or build date).
3. **Android / ROM version** and stock firmware base used during testing.
4. **Clear reproduction steps** and expected vs. actual behavior.
5. **Relevant logs** attached directly (e.g., `dmesg`, `pstore`/`ramoops`, `last_kmsg`, `logcat`, or build logs for compile errors).

Reports missing logs or basic device details **MAY** be labeled `needs-info` or closed if the issue cannot be reproduced.

### Reporting Security Vulnerabilities

- Security vulnerabilities **MUST** be reported privately to the repository owner (`[owner email / GitHub private security advisory / Telegram contact]`).
- You **MUST NOT** publicly disclose unpatched kernel vulnerabilities, working exploits, or PoC code in public Issues, Telegram groups, or forums before a fix has been released and coordinated with the maintainers.

### Rules & Conduct

- You **MUST** only test on devices you own or have explicit permission to test.
- You **MUST NOT** submit fabricated, spam, duplicate, or unverified AI-generated bug reports.
- You **SHOULD** test against the latest supported build on the target branch before reporting an older bug.
- You **SHOULD** verify whether the issue reproduces after ruling out unrelated modifications (e.g., third-party modules or custom ROM bugs).
- You **SHOULD** keep discussions constructive, concise, and focused on technical details.

### Recognition

Valid bug reports and verified fixes **MAY** be credited in release notes and commit trailers (such as `Reported-by:` or `Tested-by:`).
