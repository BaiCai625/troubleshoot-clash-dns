---
name: troubleshoot-clash-dns
description: Diagnose websites and APIs that fail when Clash Verge System Proxy or TUN is enabled. Use logs and DNS tests to distinguish routing, DNS, and connectivity problems and guide a targeted, reversible fix.
---

# Troubleshoot Clash DNS and routing

## Diagnose

1. Get the exact website hostname or API base URL if the user has not supplied it. Omit credentials and query strings. Never request API keys.
2. Record the failing System Proxy and TUN settings. Compare the same request from the same client and network with both settings off. If it also fails there, investigate the shared symptom before attributing it to Clash.
3. Restore the failing settings, reproduce the issue, and inspect the Clash log for the hostname at the time of the request. Record the matched rule, selected policy, and exact error where available. A `DIRECT` match tells you which route Clash selected. Check the outcome separately.
4. Identify the failure stage. A lookup timeout or NXDOMAIN points to DNS. A timeout connecting to a resolved IP or a refused connection points to TCP connectivity. A certificate error points to TLS. An HTTP error means an HTTP responder replied. If the evidence is ambiguous, report what remains unknown before proposing a change.
5. For a DNS failure, temporarily turn System Proxy and TUN off. In Windows PowerShell, substitute the exact hostname and a resolver appropriate to the current network, then compare the default lookup with the explicit lookup.

   ```powershell
   nslookup <hostname>
   Get-DnsClientServerAddress -AddressFamily IPv4,IPv6
   nslookup <hostname> <candidate-dns-server>
   ```

   Check the active network adapter's DNS servers. A campus resolver may be reachable only on the campus network or its VPN. A `198.18.x.x` answer may be a Clash fake IP. With TUN DNS interception active, naming a server in `nslookup` does not establish which resolver actually answered.

   The user previously reported that `202.120.224.26` resolved both `console.cfff.fudan.edu.cn` and `icourse.fudan.edu.cn` on a Fudan network. Treat it as a candidate there and retest the affected hostname on the current connection.

## Apply a targeted fix

If the failing log shows a DNS error on a `DIRECT` route and the candidate resolver returns a suitable address, consider an exact-host `nameserver-policy` entry. Inspect the active profile's extension script and current DNS policy first. Record any previous value for the hostname so it can be restored.

Insert the following assignments inside the existing `main` function, after any code that builds the DNS settings and before it returns the config. Substitute the affected hostname and tested resolver. Preserve the rest of the script and its return value. If the script is empty, use the editor's script template with a single `main` function.

```javascript
config.dns = config.dns || {};
config.dns["nameserver-policy"] = config.dns["nameserver-policy"] || {};
config.dns["nameserver-policy"]["example.edu"] = "DNS_SERVER_IP";
```

Keep existing routing rules. Add a host-specific `DIRECT` rule only if the observed rule selects an unsuitable route and the user's access requirements call for direct access. Avoid pinning a website IP as a default fix because the address may change.

## Verify and undo

Save and apply the active profile. Restore the user's desired System Proxy and TUN settings and retry the original website or API request. If both were affected, test both. If the issue persists, inspect a fresh log entry and confirm the hostname's policy is present in the effective configuration before changing anything else.

To undo the change, remove the added hostname assignment or restore its previous value. Remove any routing rule added for this fix, reapply the profile, and retest with the same settings.
