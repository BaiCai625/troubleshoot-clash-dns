# Troubleshoot Clash DNS and routing

A Codex skill for diagnosing websites and APIs that fail when Clash Verge System Proxy or TUN is enabled. It uses the matched routing rule, the connection error, and Windows DNS lookups to identify where the request failed. When the evidence points to DNS, it guides a hostname-specific fix and explains how to undo it.

## Install on Windows

Download this repository and copy the folder containing `SKILL.md` to `%USERPROFILE%\.codex\skills\troubleshoot-clash-dns`. If you have set `CODEX_HOME`, use `%CODEX_HOME%\skills\troubleshoot-clash-dns` instead. Make sure `SKILL.md` sits directly inside that folder.

## Use in Codex

Start a new chat and describe which settings reproduce the failure. Include the affected hostname or API base URL and omit credentials.

> Use $troubleshoot-clash-dns to diagnose why api.example.com works with Clash Verge off but times out when TUN is enabled.

See [SKILL.md](SKILL.md) for the diagnostic steps, configuration example, and rollback procedure.
