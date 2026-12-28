# SOC Shift Handover for Splunk

**Download:** [soc_shift_handover_for_splunk-1.0.0.tgz](https://github.com/zmour/soc_shift_handover_for_splunk/releases/latest)

![Overview, with demo data](.github/overview.png)

Hands the SOC over from one shift to the next: open findings, late ones, notes, a ready summary, and a signed acceptance.

- Version: 1.0.0
- Author: Ali Zemour (ali.zemour@gmail.com)
- Needs: Splunk Enterprise Security, or your own alerts through the macro `sh_findings`
- The 3D chart needs Splunk Cloud Platform 10.1.2507 or Splunk Enterprise 10.2, or later

## Install

Install it on the search head that runs Enterprise Security. Nothing to set. The first numbers come within 10 minutes. Shift hours are in the macro `sh_shift`.

## What it writes

Handovers and history, in the KV store of the app. It never changes a finding.

## Limits

- The summary is built from rules, not by an AI model.
- Shift hours use the time zone of the search head.

## Third-party content

three.js (MIT), see LICENSES/three.txt

## License

Apache-2.0. Bundled libraries keep their own license.

## Screenshots

The values are samples.

![Overview](.github/screenshots/1_overview.png)

![Handover](.github/screenshots/2_handover.png)

![Log](.github/screenshots/3_log.png)

![Guide](.github/screenshots/4_guide.png)
