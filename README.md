# Detections

Detection rules (SIGMA/YARA/SURICATA) and research for emerging threats and vulnerabilities.

Each detection is grounded in real exploit traffic, log artifacts, or
proof-of-concept behavior, and organized one folder per CVE.

## Layout

- `Vulnerabilities/<Vendor>/<CVE> - (<Product>)/` — CVE detections grouped by vendor, with the
  affected product in the folder name (e.g. `Vulnerabilities/Citrix/CVE-2026-88779 - (NetScaler ADC)/`).
  When the vendor and the product are the same (e.g. `TeamViewer`) or the software is an open-source
  project (e.g. `OpenSSH`, `PHP`), the folder is `<Software>/<CVE>/` with no product suffix.
  A nickname, if any, follows in parentheses (e.g. `CVE-2026-142748 - (IIS) (NemesIIS)`).
- `Emerging threats/<Software>/<threat or campaign>/` — active, time-sensitive threats and tracked campaigns.

## Conventions

- **Format:** [Sigma](https://github.com/SigmaHQ/sigma); multi-stage detections use correlations over small base rules. A CVE folder may also carry paired **Suricata** signatures (network/DCE-RPC) or **YARA** rules (binary artifacts) where Sigma can't reach.
- **Filenames:** `<source>_cve_<year>_<number>_<descriptor>.yml`, all lowercase with underscores — `web_`, `host_`, `proc_`, `file_`, or `net_` by telemetry source. Suricata files use the same pattern with a `.rules` extension.
- **Status:** all rules are `experimental` — baseline and tune before alerting.

## Disclaimer

Provided as-is, without warranty. Any proof-of-concept or test scripts are for
authorized security testing only.

## License

See [LICENSE](LICENSE).