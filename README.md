# Awesome-Global-Trade-Management-GTM

# Top Global Trade Management (GTM) Ecosystem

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

## SaaS/Hosted Platforms

- **[SAP Global Trade Services (SAP GTS)](https://sap.com)**  
  Enterprise global trade compliance and customs management suite automating import/export declarations, sanctioned-party list screening, export license determination, and preference/FTA processing.

- **[E2open (including Amber Road)](https://e2open.com)**  
  Cloud supply-chain and Global Trade Management platform uniting global trade content across 230+ countries, restricted-party screening, duty drawback, FTA management, and ocean/air visibility.

- **[Descartes Systems Group (Descartes Visual Compliance & Customs)](https://descartes.com)**  
  Global logistics and trade compliance cloud offering denied-party screening, customs manifest filing (ACE, ICS2, ACI), tariff classification, and global trade intelligence.

- **[Thomson Reuters ONESOURCE Global Trade (including Integration Point)](https://thomsonreuters.com)**  
  Cloud global trade automation suite managing import/export compliance, Foreign-Trade Zones (FTZ), Free Trade Agreement qualification, and automated duty/tax calculation.

- **[QAD Precision (Global Trade & Transportation Execution)](https://qad.com)**  
  Enterprise global trade management and multi-carrier shipping platform automating export documentation, denied-party screening, landed-cost estimation, and parcel/freight execution.

- **[Flexport](https://flexport.com)**  
  Technology-driven global freight forwarding, customs brokerage, and trade management platform providing SKU-level shipment visibility, tariff classification, and trade finance.

- **[project44](https://project44.com)**  
  Supply-chain visibility platform delivering real-time predictive tracking across ocean, air, rail, and over-the-road cross-border freight, port congestion, and customs milestones.

- **[Livingston International](https://livingstonintl.com)**  
  Customs brokerage and global trade consulting platform offering digital customs clearance, tariff classification, trade compliance audits, and international freight forwarding.

- **[Kuehne+Nagel (myKN) & Expeditors](https://kuehne-nagel.com)**  
  Global freight forwarding and customs management portals providing end-to-end ocean/air cargo tracking, electronic customs filing, and carbon-emissions reporting.

- **[Avalara Cross-Border (HS Classification & Landed Cost)](https://avalara.com)**  
  Cloud tax and cross-border compliance API automating real-time HS tariff code classification, customs duties, import VAT/GST, and landed-cost calculation at checkout.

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
