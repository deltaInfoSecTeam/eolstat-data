# linux-support-radar-data

Nightly data snapshot for linux-support-radar (support dates, CVEs, backport data).
Published as release assets; the newest release is `latest`. Older releases are removed.

| File | Content |
|---|---|
| `data.json` | Compiled product and CVE data |
| `eolstat.html`, `eolstat-offline.zip`, `SHA256SUMS` | Built page and offline package |
| `nvd-cache.tar.xz` | NVD CVE cache for incremental updates |
| `STAND` | Build date and source commit |
| `MANIFEST.sha256`, `MANIFEST.sha256.sig` | Checksums of all files, SSH signature (namespace `eolstat-feed`) |

Verify (public key in `feed-signers`):

```bash
ssh-keygen -Y verify -f feed-signers -I feed -n eolstat-feed -s MANIFEST.sha256.sig < MANIFEST.sha256
sha256sum -c MANIFEST.sha256
```

## Sources and licences

- NVD (NIST): This product uses data from the NVD API but is not endorsed or certified by the NVD.
- endoflife.date: MIT License.
- OSV (osv.dev): Apache License 2.0, per-source terms apply.
- EPSS: FIRST.org, used with attribution.
- CISA Known Exploited Vulnerabilities catalog: CISA.
- MITRE ATT&CK mappings: Center for Threat-Informed Defense, Apache License 2.0.
