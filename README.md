# TheBakeliteProject — Bug Hunters & Testers Guide

Welcome to the Bug Hunters & Testers documentation for **TheBakeliteProject**, supporting Samsung MediaTek MT6768 devices (including A22, M32, M22, and F22).

The use of "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED", "MAY", and "OPTIONAL" is per the IETF standard defined in [RFC 2119](https://tools.ietf.org/html/rfc2119).

## Documents & Issue Templates

| File | Purpose |
| :--- | :--- |
| `BUG_HUNTERS.md` | Rules, log requirements, security disclosure policy, and conduct guidelines for bug hunters and testers. |
| `bug-hunter-tester-application.yml` | Apply to join as a Bug Hunter, Tester, or both. |
| `bug-hunter-report.yml` | Report a reproducible kernel bug, crash, panic, regression, or build failure. |
| `tester-report.yml` | Submit structured hardware boot and subsystem test results. |

## Quick Start

1. Read `BUG_HUNTERS.md` before submitting any application or report.
2. Apply using `bug-hunter-tester-application.yml` (under `.github/ISSUE_TEMPLATE/`) with the MT6768 device(s) you own and your Telegram handle.
3. Use `bug-hunter-report.yml` to report reproducible bugs with logs (`dmesg`, `pstore`/`ramoops`, `last_kmsg`, or `logcat`).
4. Use `tester-report.yml` to post boot and subsystem verification results for new test builds.

## Security Notice

- You **MUST NOT** post unpatched kernel vulnerabilities, working exploits, or PoC code in public Issues, Telegram groups, or forums.
- Report security vulnerabilities privately to the repository owner (`ncatt@tuta.io`).

## Recognition

Valid bug reports and verified test reports **MAY** be credited in release notes and commit trailers (`Reported-by:`, `Tested-by:`).
