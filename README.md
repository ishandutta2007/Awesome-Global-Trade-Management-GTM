![Awesome Global Trade Management Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🌍 Awesome-Global-Trade-Management-GTM

## 🚀 Top Global Trade Management (GTM) Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Customs Compliance & Declarations, Harmonized System (HS) Tariff Classification, Denied-Party & Sanctions Screening, Free Trade Agreement (FTA) Rules of Origin, Cross-Border Logistics & Trade Finance*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms / global trade suites** and **open-source projects** for **Global Trade Management (GTM)**. These systems orchestrate cross-border import/export operations—automating Harmonized System (HS/HTS) tariff classification, customs duty and landed-cost calculation, OFAC/EU/UN denied-party and export-control screening, Free Trade Agreement (FTA) rules-of-origin qualification, electronic customs declarations, international freight visibility, and trade document assembly (Commercial Invoices, Packing Lists, Certificates of Origin, Bills of Lading).



**Examples** include SAP Global Trade Services (GTS), E2open (Amber Road), Descartes Systems Group, Thomson Reuters ONESOURCE Global Trade (Integration Point), QAD Precision, Flexport, project44, and Livingston International (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for sanctions & denied-party screening (`OpenSanctions & Yente`, `OpenScreening`), HS tariff classification & customs data (`HS-Code Datasets / OpenCustoms`, `ASYCUDA / UNCTAD`), international ERP & landed-cost trade suites (`Odoo Community & OCA Logistics/Customs`, `ERPNext`, `Dolibarr`), trade document & EDI/UN-EDIFACT automation (`Bots Open Source EDI`, `Docassemble`, `Invopop GOBL`, `Paperless-ngx`), and maritime/supply-chain visibility (`OpenStreetMap / OpenSeaMap`, `Traccar`, `OpenBoxes`) — ideal for supply-chain architects, customs compliance engineers, logistics tech builders, and open-source contributors.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## 📊 Sector Overview & Market Dynamics

The Global Trade Management (GTM) software market is estimated at **$1.5 billion to $3.1 billion** in 2026 (growing at ~10–12% CAGR), driven by tariff volatility, mandatory e-customs filings, and regulatory mandates like CBAM. The sector is **moderately concentrated at the enterprise tier**—where major suites (SAP, E2open, Descartes, Thomson Reuters) hold ~55–60% of revenue due to high ERP switching costs—while remaining **highly fragmented across SMEs and regional customs-brokerage niches**.

## 🏢 SaaS/Hosted Platforms

| Platform | Description | Pricing (Starting Tier) | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[SAP Global Trade Services (SAP GTS)](https://sap.com)** | Enterprise global trade compliance and customs management suite automating import/export declarations, sanctioned-party list screening, export license determination, and preference/FTA processing. | Partner-hosted managed cloud starts around **€2,500+/month**; enterprise FUE/user licensing via quote | No self-serve free trial for GTS; free introductory educational courses via SAP Learning Hub (no live ERP/GTS sandbox) | ~$36B+ annual revenue (SAP SE) |
| **[Kuehne+Nagel (myKN) & Expeditors](https://kuehne-nagel.com)** | Global freight forwarding and customs management portals providing end-to-end ocean/air cargo tracking, electronic customs filing, and carbon-emissions reporting. | **$0** platform access fee; pay per-shipment spot market or contracted freight/customs rates | **Free forever** portal registration & instant spot-rate quoting on myKN (no subscription fee; pay only for booked shipments) | ~$29B–$32B annual revenue (CHF 24.5B; Kuehne+Nagel) |
| **[Thomson Reuters ONESOURCE Global Trade](https://thomsonreuters.com)** | Cloud global trade automation suite managing import/export compliance, Foreign-Trade Zones (FTZ), Free Trade Agreement qualification, and automated duty/tax calculation. | Enterprise module-based subscription via quote (typically **five-figure+ annual contracts** per module/entity) | **30-day free trial** available for select regional Trade Lane Analyzer / analytical tools; custom demo only for full suite | ~$8.0B TTM revenue ($7.48B FY25) |
| **[Flexport](https://flexport.com)** | Technology-driven global freight forwarding, customs brokerage, and trade management platform providing SKU-level shipment visibility, tariff classification, and trade finance. | **$0** base software fee; monetized via per-shipment freight/customs fees & fulfillment storage minimums | No ongoing free trial for core freight software; targeted promotional **Flexport+ membership trials** for qualifying US accounts | ~$2.1B annual revenue ($3.8B private valuation) |
| **[Livingston International](https://livingstonintl.com)** | Customs brokerage and global trade consulting platform offering digital customs clearance, tariff classification, trade compliance audits, and international freight forwarding. | Per-entry customs brokerage & consulting fees (preliminary estimates via online **Brokerage Calculator**; quote for volume) | No self-serve free trial; free preliminary **online Brokerage Calculator** estimates for US/Canada entries | ~$1.0B–$1.3B annual revenue |
| **[Avalara Cross-Border](https://avalara.com)** | Cloud tax and cross-border compliance API automating real-time HS tariff code classification, customs duties, import VAT/GST, and landed-cost calculation at checkout. | Core compliance starts around **$79/month per state**; Cross-Border quoted by transaction volume & jurisdictions | **90-day free trial** (no credit card required), capped at **1,000 total transactions** and **5 orders/invoices per minute** across 200+ countries | ~$789M+ annual revenue ($8.4B acquisition valuation) |
| **[Descartes Systems Group (Visual Compliance & Customs)](https://descartes.com)** | Global logistics and trade compliance cloud offering denied-party screening, customs manifest filing (ACE, ICS2, ACI), tariff classification, and global trade intelligence. | Starts at **~$2,000–$5,000/year** for single-user low-volume tiers; **~$20,000/year** typical mid-market (50k screenings) | No self-serve free trial; scheduled **live personalized demos** and compliance walkthroughs | $729.0M annual revenue (FY26) |
| **[E2open (including Amber Road)](https://e2open.com)** | Cloud supply-chain and Global Trade Management platform uniting global trade content across 230+ countries, restricted-party screening, duty drawback, FTA management, and ocean/air visibility. | Carrier connectivity tiers start at **$549–$18,000+/year**; Amber Road enterprise GTM suite via custom quote | **Free forever** basic carrier Web Connect tier (for basic load volume connectivity); enterprise GTM requires sales demo | ~$600M annual revenue |
| **[QAD Precision (Global Trade & Transportation Execution)](https://qad.com)** | Enterprise global trade management and multi-carrier shipping platform automating export documentation, denied-party screening, landed-cost estimation, and parcel/freight execution. | Enterprise cloud subscriptions start around **$150–$250+ per user/month** plus implementation fees | No free trial or free plan; formal **sales-led software demonstration** and scoping required | ~$400M–$450M est. annual revenue ($2.0B acquisition valuation) |
| **[project44](https://project44.com)** | Supply-chain visibility platform delivering real-time predictive tracking across ocean, air, rail, and over-the-road cross-border freight, port congestion, and customs milestones. | Auxiliary modules start around **$500/user/month**; full Movement enterprise suite quoted by shipment volume | **Free forever** carrier network onboarding & public **Tariff Simulator** web tool; no free trial for core enterprise Movement platform | ~$200M+ est. annual revenue ($2.7B valuation) |



## Open-Source GitHub Projects



- **[OpenSanctions & Yente (`opensanctions/yente`)](https://github.com)**  

  MIT-licensed self-hosted AML/KYC and export-control denied-party screening API matching trading partners, vessels, and directors against OFAC SDN, EU, UN, UK, and BIS entity lists in real time.



- **[Odoo Community & OCA Logistics / Customs (`OCA/stock-logistics-warehouse` & `OCA/edi`)](https://github.com)**  

  AGPL-3.0 / LGPL-3.0 modular open-source ERP and supply-chain suite supporting HS tariff codes, country of origin, Incoterms, landed-cost allocation, commercial invoices, and customs packing lists.



- **[ERPNext (`frappe/erpnext`)](https://github.com)**  

  GPL-3.0 full-featured open-source ERP providing multi-currency import/export invoicing, Landed Cost Vouchers (distributing freight, insurance, and customs duties onto SKU valuation), and batch/serial traceability.



- **[Bots Open Source EDI Translator (`bots-edi/bots`)](https://github.com)**  

  GPL-3.0 mature Python Electronic Data Interchange (EDI) translator supporting UN/EDIFACT (`CUSDEC`, `CUSCAR`, `IFTMIN`, `INVOIC`), ANSI X12, and XML customs and logistics messages.



- **[Harmonized System (HS) Open Datasets & Parsers (`datasets/harmonized-system`)](https://github.com)**  

  Open-data WCO Harmonized System 2-, 4-, and 6-digit commodity classification tables paired with Python/JS lookup libraries for building automated tariff-code search and ML classification models.



- **[Docassemble (`jhpyle/docassemble`)](https://github.com)**  

  MIT-licensed open-source guided-interview and document assembly system generating standardized Commercial Invoices, Certificates of Origin, Shipper's Letters of Instruction (SLI), and export declarations.



- **[Paperless-ngx (`paperless-ngx/paperless-ngx`)](https://github.com)**  

  GPL-3.0 open-source Document Management System with Tesseract OCR used by import/export compliance teams to index, tag, and archive Bills of Lading, Air Waybills, and customs clearance packets for 5–7 year audits.



- **[OpenBoxes (`openboxes/openboxes`)](https://github.com)**  

  EPL-1.0 open-source supply-chain and inventory management system designed for international shipments, cross-border cold-chain logistics, lot expiration tracking, and customs packing manifests.



- **[Traccar (`traccar/traccar`)](https://github.com)**  

  Apache-2.0 open-source GPS tracking server supporting 2,000+ hardware protocols for real-time cross-border container, truck, and fleet telemetry with geofencing alerts.



- **[Invopop GOBL (`invopop/gobl`)](https://github.com)**  

  Apache-2.0 open-source Go business language and JSON/XML engine generating cross-border tax-compliant electronic invoices, VAT/GST calculations, and Peppol/UBL trade documents.



- **[OpenStreetMap & OpenSeaMap (`openseamap`)](https://github.com)**  

  Open-data global nautical charts, port infrastructure maps, and AIS vessel-tracking visualization tools supporting maritime route planning and port-call analytics.



- **[Zingg (`zinggAI/zingg`)](https://github.com)**  

  AGPL-3.0 open-source scalable entity resolution engine built on Apache Spark for deduplicating global suppliers, consignees, and Ultimate Beneficial Owners (UBOs) across trade compliance datasets.



- **[Apache Camel (`apache/camel`)](https://github.com)**  

  Apache-2.0 enterprise integration framework connecting ERP systems with customs gateways, AS2/SFTP trading-partner networks, REST/SOAP carrier APIs, and Kafka shipment event streams.



- **[Dolibarr ERP/CRM (`Dolibarr/dolibarr`)](https://github.com)**  

  GPL-3.0 modular PHP open-source ERP supporting Incoterms, product HS customs codes, country of origin, multi-currency export quotes/invoices, and shipment tracking.



- **[OpenFisca (`openfisca/openfisca-core`)](https://github.com)**  

  AGPL-3.0 rules-as-code calculation engine adaptable for modeling ad-valorem customs duty tariffs, anti-dumping surcharges, de-minimis thresholds, and import VAT/GST formulas.



- **[GoRules ZEN Engine (`gorules/zen`)](https://github.com)**  

  MIT-licensed high-performance Rust/Node/Python decision-table engine used to evaluate export-control license requirements, country embargo matrices, and Incoterms responsibilities in real time.



- **[Apache Superset (`apache/superset`) & Metabase (`metabase/metabase`)](https://github.com)**  

  Apache-2.0 / AGPL-3.0 open-source BI platforms used to build global trade analytics dashboards tracking duty spend by HS chapter, port dwell times, carrier on-time performance, and FTA utilization.



### Additional Strong Open-Source Options



- **[SFTPGo (`drakkan/sftpgo`)](https://github.com)** for an AGPL-3.0 encrypted SFTP/FTPS/S3 file-transfer server exchanging EDIFACT customs manifests and broker files with immutable audit logs.
