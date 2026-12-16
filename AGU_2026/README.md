# From Documents to Scientific Data: Building an Integrated, AI-Enabled System for Environmental Reviews

## Talk Details

| Field | Details |
|-------|---------|
| **Conference** | [AGU Annual Meeting 2026 (AGU26)](https://studio.m-anage.com/agu/agu26/meetingapp.cgi/Paper/2091637) |
| **Session** | IN51A-04 |
| **Venue** | [Moscone Convention Center](https://maps.google.com/?q=Moscone+Convention+Center,+San+Francisco,+CA), San Francisco, CA |
| **Room** | 2020 - West (MC) |
| **Date** | Friday, December 11, 2026 |
| **Time** | 9:00 AM – 9:10 AM |
| **Speaker** | Kaustav Bhattacharjee |
| **Clearance** | PNNL-SA-230097 |
| **Session page** | [AGU26 Paper 2091637](https://studio.m-anage.com/agu/agu26/meetingapp.cgi/Paper/2091637) |

## Abstract

Environmental reviews are produced across agencies, document types, and formats, creating a challenging science data systems problem: raw inputs arrive through APIs, web scraping, bulk transfers, and repositories, while files may contain scanned pages, inconsistent layouts, fillable forms, embedded images, poor OCR, and incomplete metadata. Converting these heterogeneous records into reliable scientific data requires more than a single extraction model; it requires coordinated ingestion, preprocessing, enrichment, validation, storage, and dissemination workflows that operate consistently at scale.

This talk presents the National Environmental Policy Act Text and Image Corpus (NEPATEC) as an integrated, AI-enabled science data system. The system combines document intake, PDF and image parsing, OCR, layout-aware text extraction, large language model-based metadata enrichment, GeoAI processing, schema validation, and structured data delivery. Its text workflow generates page-level content and standardized metadata across projects, processes, documents, and files, while the geospatial workflow identifies maps, extracts cartographic elements, links records to project locations, and generates products such as GeoTIFFs. These components operate as connected production pipelines rather than independent model experiments, with quality checks and schema updates applied before release.

The open dataset includes more than 200,000 documents, 700,000 map images, 140,000 GeoTIFFs, and about 70,000 geolocated projects. Most classification and extraction tasks achieved greater than 90% accuracy, while lower-performing tasks such as automated georeferencing required conservative routing, human review, and explicit uncertainty handling. We will share the system architecture and lessons learned from operating multimodal AI workflows over heterogeneous historical records, including batch orchestration, failure handling, validation design, and consistency across linked text and geospatial products. The dataset is openly available, and the processing pipelines are planned for open-source release. Attendees will leave with a transferable design pattern for building reproducible science data systems that turn complex document collections into analysis-ready data products.

### Plain-language Summary

Environmental reviews contain valuable information, but it is often buried in long reports, scanned pages, and static maps. We developed an artificial intelligence pipeline that extracts text, identifies maps, organizes key details, and converts selected maps into usable geospatial data. We will demonstrate how these connected workflows create and validate an open scientific dataset that researchers and practitioners can search, analyze, and reuse.

## Authors

Kaustav Bhattacharjee, Sai Koneru, Anastasia Bernat, Matthew Raffel, Johnny Chen, Siddhartha Das, Sridevi Wagle, Heng Wan, Micah Taylor, Cleve Davis, Mridula Gupta, Frank Lopez, Di Pham, Hung Luu, Bibi Mathew, Kaden Morris, Andrea Harrison, Scott Spare, David Kocen, Aaron Moreno, Alex Buchko, Kathy Nwe, Derek Lilienthal, Reilly Raab, Sarthak Chaturvedi, Tim Vega, Mike Parker, Dan Nally, Leah Hare, Sai Munikoti, Sameera Horawalavithana

All authors are affiliated with Pacific Northwest National Laboratory.

## Talk Summary

The slides cover how NEPATEC 3.0 turns scattered environmental review PDFs into linked scientific data:

- **Why:** permitting records are scattered across sources, come as uneven PDFs (scans, forms, tables, embedded maps), and lack metadata linking files, review processes and projects.
- **What:** NEPATEC 3.0 spans six decades of NEPA projects from seven federal sources: 81,347 projects, 188,330 files, 637,477 map images and 137,120 GeoTIFFs.
- **How:** one pipeline (collect, parse, enrich, check and publish) extracts page text and maps, with source file and page identifiers linking both outputs. Parsing uses PyMuPDF, Unstructured.io and Docling.
- **Prompt refinement:** expert annotation plus DSPy to populate 42 metadata attributes across more than 10 million pages. EIS project-title extraction improved from 27% to 91% (111 of 122 titles matched).
- **Maps:** 97.01% map-detection accuracy (2,726 of 2,810 figures) and 93.00% legend-parsing accuracy (558 of 600 entries).
- **Lessons:** break extraction into tasks you can test, and keep each result linked to its source.

## Resources

- Dataset: [NEPATEC 3.0 on Hugging Face](https://huggingface.co/datasets/PNNL/NEPATEC3.0) (sign in and accept the dataset access conditions)
- PermitAI newsletter: [PNNL mailing list](https://www.pnnl.gov/projects/permitai/stay-engaged)

## Files

- [`AGU_2026_Bhattacharjee.pdf`](./AGU_2026_Bhattacharjee.pdf) — Presentation slides
