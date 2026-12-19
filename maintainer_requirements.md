# Maintainer Requirements

Before applying to become a maintainer for TheBakeliteProject (`kernel_samsung_mt6768`), make sure you meet the requirements below. These exist to ensure a consistent, stable, and well-maintained kernel for all supported Samsung MT6768 users.

The use of "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" is per the IETF standard defined in [RFC 2119](https://www.google.com/search?q=https%3A%2F%2Ftools.ietf.org%2Fhtml%2Frfc2119).

**Failure to meet any requirement marked MUST or MUST NOT will result in immediate disqualification, without exception.**

## Core requirements

1.1. You **MUST** own at least one supported Samsung MT6768 device you intend to maintain. Blind builds are not permitted. Devices with minimal hardware differences from yours **MAY** be co-maintained, provided you are also actively maintaining your own device.

1.2. You **SHOULD** have a solid understanding of Git, kernel version control practices (rebasing, cherry-picking, clean reverts), and building Linux/Android kernels with the project's toolchain (`[Clang/LLVM version]`).

1.3. You **MUST** have prior experience maintaining this kernel (or a closely related MT6768 kernel tree) unofficially for a reasonable period before applying. Submitting an application immediately after your first build will result in instant rejection.

1.4. You **MUST** ensure your builds are stable enough for daily use before submitting them as official or tagging a release. A passing compile check alone is not sufficient. Stability expectations **MAY** vary by device — if exceptions apply, explain them clearly in your application or PR.

1.5. You **MUST** make all kernel sources used in your builds publicly available, in compliance with **GPL-2.0**. This allows the team and community to verify your work.

1.6. You **MUST NOT** include stolen or uncredited commits. Any code taken from upstream Linux/ACK, Samsung OSRC, or other developers **MUST** preserve original authorship and proper attribution (`From:`, `Signed-off-by:`, `Author`, and source commit references). Failure to do so is both unethical and grounds for disqualification.

1.7. You **MUST** provide the actual kernel sources being used. Any attempt to misrepresent your sources will result in instant rejection.

1.8. You **MUST NOT** provide false or misleading information on your application, PRs, or test reports. Dishonesty results in instant rejection.

1.9. You **SHOULD** have made meaningful contributions towards Android kernel or Samsung MT6768 development. This demonstrates active involvement and technical competence.

1.10. You **SHOULD NOT** be maintaining an excessive number of kernel or ROM projects simultaneously. Overcommitting leads to reduced quality across all your maintained projects.

1.11. You **MUST** have a GitHub account with two-factor authentication (2FA) enabled. `[Add GitLab requirement if applicable.]`

1.12. You **MUST** wait at least `[90 days]` after a rejection before applying again. Reapplying sooner will result in instant rejection. Use this time to address the feedback given on your previous application.

1.13. Your kernel tree **MUST NOT** include any root solution or rootkit — such as KernelSU, Magisk, APatch, SukiSU, or any of their variants — in the default branch, even if disabled by default or behind a config option. `[Update or remove this rule if TheBakeliteProject permits optional root solutions on separate branches.]`

1.14. You **MUST NOT** hardcode single-device fixes into common MT6768 code if they negatively affect other supported models. Device-specific changes **MUST** be isolated using `defconfig`, DT overlays, or proper guards.

1.15. You **MUST NOT** force-push to shared/protected branches, delete publicly released tags, commit build artifacts (`out/`, `Image*`, `*.dtb`, `*.dtbo`, `*.ko`), or commit secrets/tokens to the repository.

1.16. You **SHOULD NOT** bundle unrelated refactors, bulk backports, or untested "tweaks" from unrelated SoCs into a single PR. Changes **SHOULD** remain small, atomic, and clean.

## Qualitative considerations

In addition to the core requirements, the following will be taken into account when reviewing your application:

- Your previous and current kernel/Android development work
- The quality and cleanliness of your commit history, `defconfig`, and DTS changes
- How effectively you diagnose issues using logs (`dmesg`, `pstore`/`ramoops`, `last_kmsg`, `logcat`)
- Your responsiveness, communication style, and willingness to collaborate with other maintainers and testers