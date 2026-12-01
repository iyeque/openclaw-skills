# Changelog

## 2026-12-01

- Device Control 1.3.3 removes the Windows/WSL taskkill process-tree option, so close operations target only the confirmed PID and never its descendants.
- Clarified the skill documentation and examples to describe PID-only graceful termination across Linux, macOS, Windows, and WSL.
- Added explicit safety language so the complete close behavior is visible to scanners and users.

## 2026-11-27

- Device Control 1.3.2 now lists matching app processes and closes one verified PID only.
- Replaced name-wide `pkill`/`taskkill /IM /F` behavior with graceful PID-targeted termination.
- Added mandatory `--confirm yes` for close operations and documented the remaining unsaved-work risk.
- Corrected the skill description and examples so they no longer claim that name matching closes one exact process.

## 2026-10-04

- Synced the security-reviewed ClawHub releases into the public portfolio repository.
- Added explicit network and local-search opt-ins to Unified Web Search 1.3.1.
- Removed process usernames from default Local System Info output in 1.2.1.
- Enforced the documented PDF page bound in PDF Reader 1.2.1.
- Maintained fail-closed remote TTS and language selection in Audio Processing 1.3.0.
- Maintained allowlisted application control in Device Control 1.3.0.
