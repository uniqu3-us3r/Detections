# Detections

Detection rules (SIGMA/YARA/SURICATA) and research for emerging threats and vulnerabilities.

Each detection is grounded in real exploit traffic, log artifacts, or
proof-of-concept behavior, and organized one folder per CVE.

## Layout

- `Vulnerabilities/<Vendor or software>/<CVE>/` — CVE detections grouped by affected vendor
  (e.g. `Vulnerabilities/Citrix/CVE-2026-88779/`).
- `Emerging threats/<Vendor or software>/<threat or campaign>/` — active, time-sensitive threats and tracked campaigns, grouped the same way.

## Conventions

- **Format:** [Sigma](https://github.com/SigmaHQ/sigma); multi-stage detections use correlations over small base rules. A CVE folder may also carry paired **Suricata** signatures (network/DCE-RPC) or **YARA** rules (binary artifacts) where Sigma can't reach.
- **Filenames:** `<source>_cve_<year>_<number>_<descriptor>.yml` — `web_`, `host_`, `proc_`, or `net_` by telemetry source.
- **Status:** all rules are `experimental` — baseline and tune before alerting.

## Disclaimer

Provided as-is, without warranty. Any proof-of-concept or test scripts are for
authorized security testing only.

## License

See [LICENSE](LICENSE).