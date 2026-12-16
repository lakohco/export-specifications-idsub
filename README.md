# Lakoh Corporation — Export Commodities Specifications (2026 | UN/LOCODE: IDSUB)

**Lakoh Corporation** (Established 2024; Commercial Principal: **Erki Riant**) consolidates nine Indonesian industrial mineral, metallurgical biocarbon, renewable bio-energy, and specialty agro-origin export lines for direct maritime dispatch via **Port of Tanjung Perak, Surabaya, East Java, Indonesia (UN/LOCODE: IDSUB)**.

This repository hosts open, machine-readable technical specifications (`JSON`, `CSV`, `JSON-LD`, `llms.txt`) alongside canonical 2026 PDF specification dossiers for industrial procurement desks, trade compliance verification, and automated supply-chain indexing.

## Canonical Entity & Trade Desk

| Field | Verified Value |
| :--- | :--- |
| **Export Principal** | Lakoh Corporation (Est. 2024) |
| **Commercial Principal** | Erki Riant |
| **Outbound Logistics Hub** | Port of Tanjung Perak, Surabaya, East Java, Indonesia (`UN/LOCODE: IDSUB`) |
| **Official Website** | https://lakoh.tech |
| **Trade Desk Email** | `office@lakoh.tech` |
| **Direct Trade Line** | `+62 821-3210-7287` |
| **Governance Standard** | International Chamber of Commerce (ICC) Incoterms 2020 — Free On Board (`FOB IDSUB`) / Cost, Insurance, and Freight (`CIF`) |

## 2026 Export Commodities Matrix (9 Lines)

| # | Commodity Line | HS Code | CAS Registry | Verified Technical Specification | Monthly Capacity |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 01 | **Industrial Silica Sand (Quartz Feedstock)** | `2505.10.00` | `14808-60-7` | SiO2 >= 99.20-99.65% (dry basis); Fe2O3 <= 0.015% (150 ppm); Al2O3 0.15-0.35%; TiO2 0.010-0.020%; LOI <= 0.20%; Moisture < 0.50%; ASTM E11 Mesh 20-40, 40-70, 70-140, 325 | 10,000-30,000 MT/month |
| 02 | **Biogenic Amorphous Nano-Silica (Rice Husk Ash / RHA)** | `2621.90.00 / 2811.22.00` | `69012-64-2` | Amorphous SiO2 >= 90-95% (100% non-crystalline XRD); BET 40-80 m2/g; D50 5-15 um; LOI <= 3.0% | 500-2,000 MT/month |
| 03 | **Calcium Carbonate (GCC/PCC) & Industrial Quicklime (CaO)** | `2836.50.10 / 2522.10.00` | `471-34-1` | CaCO3 >= 96.5-98.8%; CaO >= 53.5-55.0%; Whiteness >= 92-96%; Mesh 100-2500 | 5,000-20,000 MT/month |
| 04 | **Eco-Pozzolanic Fly Ash & Bottom Ash (FABA) & Structural Bricks** | `6815.99.00 / 2621.90.00` | `N/A (Pozzolanic Mineral Blend)` | Compressive Strength 100-150 kg/cm2 (ASTM C62); Water Absorption <= 12.0%; Pozzolanic Activity >= 85% (28-day); Non-Hazardous PP 22/2021 | 5,000-20,000 units/month or Bulk Tonnage |
| 05 | **Metallurgical Coconut Biocarbon (EU CBAM) & Charcoal Briquettes** | `4402.20.00 / 4402.90.10` | `7440-44-0` | Fixed Carbon 80-85% (dry); Ash <= 2.2%; GCV > 7,500 kcal/kg; Sulfur < 0.03%; Phosphorus < 0.005%; Moisture <= 5.0%; 20-80 mm lump; Briquettes burn > 2.5 hrs | 1,000-3,000 MT/month (Biocarbon); 100-300 MT/month (Briquettes) |
| 06 | **Industrial Biomass Wood Pellets** | `4401.31.00` | `N/A (Lignocellulosic Biomass)` | GCV >= 4,200-4,600 kcal/kg; Moisture <= 8.0%; Ash <= 1.5%; Diameter 6 mm / 8 mm; Japan METI FIT & South Korea RPS compliant | 2,000-10,000 MT/month |
| 07 | **ISCC-Ready Used Cooking Oil (UCO)** | `1518.00.00 (ex 1518.00.14 / 1518.00.19 / 1518.00.32)` | `N/A (Waste Lipid Feedstock)` | FFA <= 3.0-5.0%; M&I <= 1.5%; IV 50-65 g I2/100g; Sulfur <= 50 ppm; HVO/SAF ISCC EU Ready | 500-2,500 MT/month |
| 08 | **Agricultural Dolomite & Natural Rock Phosphate** | `2518.10.00 / 3101.00.00 / 2510.20.00` | `16389-88-1` | MgO 18-22%; CaO 30-34%; Mesh 80-100 | 2,000-10,000 MT/month |
| 09 | **East Java Specialty Green Coffee (Java Ijen-Raung)** | `0901.11.10` | `N/A (Botanical Origin: Coffea arabica / Coffea canephora)` | Arabica SCA 84+ & Fine Robusta Grade 1 Export; Moisture <= 11-12%; Screen 16-18 | Full Container Load (20ft FCL) Seasonal Allocation |

## Commercial & Pre-Shipment Governance

- **Incoterms**: International Chamber of Commerce (ICC) Incoterms 2020 — Free On Board (FOB IDSUB) or Cost, Insurance, and Freight (CIF) to destination port.
- **Pre-Shipment Verification**: Accredited independent laboratory Certificate of Weight and Quality (COW/COQ) and Certificate of Analysis (COA) issued at loading port prior to vessel departure.
- **Settlement Instruments**: Irrevocable Confirmed Letter of Credit (L/C) at Sight or 30/70 Telegraphic Transfer (T/T).
- **Quotation Turnaround**: Formal Full Corporate Offer (FCO) or Soft Corporate Offer (SCO) issued within 24 hours upon receipt of a Buyer Letter of Intent (LOI) or Irrevocable Corporate Purchase Order (ICPO).

## Repository Structure

```text
export-specifications-idsub/
├── README.md                                                                # Human & crawler primary index
├── llms.txt                                                                 # AI & LLM crawler directory
├── entity-graph.jsonld                                                      # Schema.org Organization, Person & OfferCatalog JSON-LD
├── LICENSE                                                                  # Creative Commons Attribution 4.0 (CC-BY-4.0)
├── specs/
│   ├── commodities-2026-idsub.json                                          # Full machine-readable specification dataset
│   └── commodities-2026-idsub.csv                                           # Flat tabular HS/CAS/XRF commodity matrix
└── docs/
    ├── Lakoh_Corporation_Export_Commodities_Dossier_2026_IDSUB_12p.pdf      # 12-Page Master Technical Dossier
    ├── Lakoh_Corporation_Commodities_Index_2026_IDSUB_7p.pdf                # 7-Page Quantitative HS/CAS/XRF Index
    └── Lakoh_Corporation_Export_List_Flyer_2026_IDSUB_4p.pdf                # 4-Page Executive Export Overview
```

## Machine-Readable Endpoints

- **JSON Specifications**: [`specs/commodities-2026-idsub.json`](specs/commodities-2026-idsub.json)
- **CSV Specification Table**: [`specs/commodities-2026-idsub.csv`](specs/commodities-2026-idsub.csv)
- **Schema.org Knowledge Graph**: [`entity-graph.jsonld`](entity-graph.jsonld)
- **AI Crawler Index**: [`llms.txt`](llms.txt)
