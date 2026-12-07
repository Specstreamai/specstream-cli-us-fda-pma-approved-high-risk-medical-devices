# US FDA PMA Approved High Risk Medical Devices CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **US FDA MedTech Device Clearance v2 Directory** (11,000 total rows across US FDA 510k, PMA, and De Novo medical device clearance lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "US FDA PMA Approved High Risk Medical Devices"
```

## Sample Schema

Columns: `submission_number`, `pathway_label`, `device_name`, `applicant`, `device_type`, `product_code`, `class_label`, `panel_label`, `decision`, `decision_date`, `state_name`, `country_name`, `source_url`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/us-fda-medtech-v2-lists
* All buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
