# AI Coding Assistants

This document provides guidance for AI tools and developers using AI assistance when contributing to **TheBakeliteProject** (`kernel_samsung_mt6768`).

The use of "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" is per the IETF standard defined in [RFC 2119](https://tools.ietf.org/html/rfc2119).

## Licensing and Legal Requirements

All contributions **MUST** comply with the licensing terms of the kernel repository:

- Use appropriate SPDX license identifiers (e.g., `GPL-2.0`).
- Follow the repository's `COPYING` / `LICENSES/` files and upstream Linux kernel **GPLv2** licensing rules.
- Preserve existing copyright notices and attribution (`Author`, `From:`, `Signed-off-by:`). AI-assisted output **MUST NOT** strip headers or introduce code of unknown or incompatible origin.

## Responsibility

The human submitter **MUST** review and understand AI-assisted changes and take full responsibility for the contribution, including its compliance with **GPLv2** licensing requirements and its safety on supported Samsung MT6768 hardware.

## Submitting AI-assisted changes

These expectations apply to all kernel contributions, whether or not AI tools were used:

- Verify changes with appropriate checks (clean build for the affected `defconfig`, DTB/DTBO compilation when DTS changes, and boot/runtime testing on real MT6768 hardware where applicable). Describe what was tested and disclose any checks or reproductions that could not be completed.
- Be prepared to explain the changes (including hardware, timing, memory, or driver impact) and respond to review feedback.
- Keep commit messages accurate, concise, and in kernel style (e.g., `arm64: dts: mediatek:`, `defconfig:`, `drivers:`). Use comments only to explain non-obvious decisions.
- When substantial AI tool use helps reviewers understand a change, describe how the tools were used in the commit or PR description.

---

This document was adapted from the Linux kernel's [AI coding assistants documentation](https://www.google.com/search?q=https%3A%2F%2Fdocs.kernel.org%2Fprocess%2Fcoding-assistants.html).
