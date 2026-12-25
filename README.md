# China Medical Benchmarks 2026 (`china-medical-benchmarks-2026`)

Open-access reference datasets for **cross-border healthcare coordination in mainland China**, published under **CC-BY-4.0** by [China Medical Care](https://www.chinamedical.care/open-data) (深圳市临研科技有限公司, Unified Social Credit Code: `91440300MA5HFBU8XB`).

## Coverage (2026.12, verified 2026-12-18)

- **Partner Hospital Network (`110` hospitals, `7` joint precision tumour wards)**: Geographic regions across China, verified hospital grades, clinical specialties, precision oncology ward designations, public official websites, switchboards, and WGS-84 coordinates (where verified; unverified fields are marked `"Contact to confirm"`).
- **2026 4-Tier Medical Cost Benchmarks (`10` common procedures across 4 tiers)**: Published standard public ceilings in Beijing, Shanghai, Guangzhou, and Shenzhen vs. indicative VIP wing, International Medical Center (IMC), and Private International hospital price bands in CNY (1 USD ≈ 6.7 RMB reference scale only).
- **Primary Regulatory Sources (`14` official citations)**: Direct links to NHSA, NHC, NMPA, NIA, State Council, and municipal Medical Insurance Bureau portals.

## Files

| File | Format | Description |
| :--- | :--- | :--- |
| `data/hospitals_china_partner_network.csv` | CSV (RFC 4180) | 110 verified Grade 3A partner hospitals |
| `data/hospitals_china_partner_network.json` | JSON | Machine-readable hospital profiles + metadata |
| `data/medical_cost_benchmarks_4tier_2026.csv` | CSV (RFC 4180) | 10 procedure benchmarks across 4 tiers (2026) |
| `data/medical_cost_benchmarks_4tier_2026.json` | JSON | Full multilingual procedure benchmarks + companion costs |
| `sources/primary_regulatory_sources.csv` | CSV | Government policy & pricing bureau URLs |
| `schema/hospitals.schema.json` | JSON Schema | Validation schema for hospital dataset |
| `schema/cost-benchmarks.schema.json` | JSON Schema | Validation schema for 4-tier cost dataset |

## Live API & Website Endpoints

- Open Data & Errata Policy: https://www.chinamedical.care/open-data
- Permanent Zenodo Archive (CC-BY-4.0): https://doi.org/10.5281/zenodo.25366919
- Figshare Mirror Archive (CC-BY-4.0): https://doi.org/10.6084/m9.figshare.35384425
- Hugging Face Dataset (CC-BY-4.0): https://huggingface.co/datasets/ChinaMedicalCare/china-medical-benchmarks-2026
- Zotero Public Regulatory Group: https://www.zotero.org/groups/6803720/chinamedicalcare
- Glama MCP Directory Listing: https://glama.ai/mcp/servers/ChinaMedicalCare/chinamedical-mcp
- Official MCP Registry (`care.chinamedical/mcp` v1.0.0): https://registry.modelcontextprotocol.io/v0.1/servers/care.chinamedical%2Fmcp/versions/latest
- 4-Tier Cost Estimator: https://www.chinamedical.care/tools/cost-estimator
- Read-only Public REST APIs: https://www.chinamedical.care/openapi.json
- Read-only MCP Server: https://www.chinamedical.care/mcp
- Documentation & Attribution: https://www.chinamedical.care/developers

## Medical & Pricing Disclaimer

For informational and cost-benchmark reference only. China Medical Care is a non-clinical coordination service and does not diagnose, prescribe, or issue clinical quotations. Treatment decisions and final fees are determined exclusively by licensed physicians and partner hospitals.

For corrections or errata, contact **care@chinamedical.care** (response within 2–3 business days).

## Citation

```bibtex
@dataset{chinamedical_benchmarks_2026,
  author       = {{China Medical Care}},
  title        = {China Medical Benchmarks 2026: Partner Hospital Network and 4-Tier Fee Schedules},
  year         = {2026},
  version      = {2026.12},
  publisher    = {China Medical Care / Zenodo},
  doi          = {10.5281/zenodo.25366919},
  url          = {https://doi.org/10.5281/zenodo.25366919},
  note         = {CC-BY-4.0}
}
```
