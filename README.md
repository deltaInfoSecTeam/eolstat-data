# linux-support-radar-data

Nightly data snapshot for linux-support-radar (support dates, CVEs, backport data).
Published as release assets; the newest release is `latest`. Older releases are removed.

| File | Content |
|---|---|
| `data.json` | Compiled product and CVE data |
| `eolstat.html`, `eolstat-offline.zip`, `SHA256SUMS` | Built page and offline package |
| `nvd-cache.tar.xz` | NVD CVE cache for incremental updates |
| `STAND` | Build date and source commit |
| `THIRD-PARTY-NOTICES.txt` | Sources, licences and required notices of the data |
| `MANIFEST.sha256`, `MANIFEST.sha256.sig` | Checksums of the data files above, SSH signature (namespace `eolstat-feed`) |

Verify (public key in `feed-signers`):

```bash
ssh-keygen -Y verify -f feed-signers -I feed -n eolstat-feed -s MANIFEST.sha256.sig < MANIFEST.sha256
sha256sum -c MANIFEST.sha256
```

## Sources and licences

Full notices and licence texts: [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt) (also attached to every release).

- endoflife.date: MIT License.
- Debian distro-info-data: ISC License.
- Fedora Bodhi, Alpine `releases.json`, Red Hat Product Life Cycles: vendor data, terms of the respective website.
- NVD (NIST): This product uses data from the NVD API but is not endorsed or certified by the NVD.
- CISA Known Exploited Vulnerabilities catalog: CC0 1.0.
- EPSS: FIRST.org, data provided by Empirical Security, used with attribution.
- OSV (osv.dev), licence of each source: Debian and Red Hat CC BY 4.0, AlmaLinux MIT, Rocky Linux BSD,
  Alpine SecDB and Ubuntu Security Notices CC BY-SA 4.0. Backport data derived from Alpine and Ubuntu
  records is shared under CC BY-SA 4.0.
- MITRE ATT&CK mappings: Center for Threat-Informed Defense, Apache License 2.0.
