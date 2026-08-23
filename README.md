# Media2Excel Releases

Official Windows releases and update files for **Media2Excel**, developed by **SoftCodeX LTD**.

Media2Excel is a Windows desktop application for converting tables from PDFs, scanned documents, and supported image files into editable Excel workbooks.

> **Current release:** Media2Excel 0.4.1 Beta  
> **Platform:** Windows 10 / 11, 64-bit  
> **Price:** Free during Beta  
> **Processing:** Local on the user's computer

---

## Download Media2Excel

Download the latest public Beta installer:

**[Download Media2Excel for Windows](https://github.com/Haseeb00Khawaja/media2excel-releases/releases/download/v0.4.1-beta/Media2Excel-Setup.exe)**

Official product page:

**https://softcodex.co.uk/pdf-to-excel/**

---

## What Media2Excel Does

Media2Excel is designed to reduce the manual work involved in moving structured information from documents into spreadsheets.

It can process supported:

- PDF documents
- scanned PDFs
- PNG images
- JPG / JPEG images
- TIFF images
- BMP images

Detected tables are exported into Excel workbooks that can be reviewed, edited, analysed, and used in existing spreadsheet workflows.

---

## OCR Engines

Media2Excel currently includes two local OCR engines.

### Tesseract

A mature and widely used OCR engine included directly with Media2Excel.

It is a strong general-purpose choice and remains the default OCR engine.

### PP-OCRv6 Small

Media2Excel also includes **PP-OCRv6 Small**, running locally through RapidOCR and ONNX Runtime.

It provides an alternative recognition engine that can perform differently on difficult scans, symbols, and document layouts.

Users can switch between both engines directly from the conversion screen.

---

## PDF Text Handling

Media2Excel provides two PDF text-processing modes.

### Auto — Recommended

Uses the PDF's embedded text when usable.

This is normally the fastest option for digitally generated PDFs.

### Force OCR

Ignores the PDF's embedded text and visually reads the rendered page using the selected OCR engine.

This can be useful for:

- scanned documents
- broken or inaccurate embedded PDF text
- image-based documents
- documents where Auto produces incorrect results

---

## Local Document Processing

Media2Excel performs document conversion **locally on the Windows computer running the application**.

Source documents do not need to be uploaded to an online document-conversion server.

This makes Media2Excel suitable for workflows involving:

- financial statements
- business reports
- administrative records
- archived documents
- scanned tables
- internal business documents

Internet connectivity may still be used for software update checks and other online application services.

---

## Excel Output

Media2Excel creates `.xlsx` workbooks from detected tables.

The generated workbook can then be opened in Microsoft Excel or other compatible spreadsheet software.

Automated table extraction and OCR are not guaranteed to be perfect.

Users should always review important:

- financial figures
- decimal values
- currency symbols
- negative numbers
- table columns
- worksheet structure
- OCR-derived text

before relying on the result for critical work.

---

## Application Updates

Starting with **Media2Excel 0.4.1**, the application includes a cryptographically signed update system.

Update information is published through this repository and verified by Media2Excel before it is trusted.

The update system supports:

- newer-version notifications
- optional update periods
- release deadlines
- required updates for future releases
- signed update manifests
- strict approved download locations

A mandatory update is only enforced when Media2Excel receives a valid update manifest signed by SoftCodeX.

Invalid signatures, malformed update information, or ordinary network failures do not cause a mandatory-update lockout.

The current signed Beta update manifest is located at:

`beta/latest.json`

---

## Release Files

Public releases use the permanent installer filename:

`Media2Excel-Setup.exe`

This allows the Media2Excel website and application update system to use consistent download behaviour between releases.

Release tags follow a format such as:

`v0.4.1-beta`

---

## Windows Security Notice

Media2Excel is currently distributed as an **unsigned Beta Windows application**.

Because the executable does not yet have a trusted Windows code-signing certificate, Microsoft Defender SmartScreen or Windows Smart App Control may warn about or block the application on some systems.

SoftCodeX does not recommend disabling or bypassing Windows security controls.

If the current Beta is blocked by your device's security policy, wait for a future digitally signed release or use Media2Excel only on a system whose existing security policy permits it.

---

## Current Beta Features

Media2Excel 0.4.1 Beta includes:

- PDF table extraction
- scanned-document OCR
- image-to-Excel conversion
- Tesseract OCR
- PP-OCRv6 Small OCR
- Auto PDF text extraction
- Force OCR mode
- selectable OCR engine
- local document processing
- editable Excel workbook output
- signed software-update infrastructure
- Windows installer
- Windows 10 / 11 support

---

## Repository Purpose

This repository is intentionally separate from the private Media2Excel source-code repository.

It is used only for public distribution-related files such as:

- Windows installers
- release notes
- signed update manifests
- public release metadata

The application's private source code and private signing keys are **not stored here**.

---

## Security

Update manifests are cryptographically signed.

The private update-signing key is stored separately from both the Media2Excel source repository and this public releases repository.

Only the public verification key is embedded inside the application.

Never download Media2Excel installers from unofficial mirrors when an official SoftCodeX or GitHub release is available.

---

## About SoftCodeX

**Media2Excel** is developed by **SoftCodeX LTD**.

SoftCodeX builds desktop software, automation tools, data-processing systems, and custom software solutions.

Website:

**https://softcodex.co.uk/**

Support:

**info@softcodex.co.uk**

---

## Feedback

Media2Excel is currently in Beta.

Bug reports, conversion-quality feedback, and real-world document testing help improve future releases.

For support or enquiries:

**info@softcodex.co.uk**

---

Copyright © 2026 SoftCodeX LTD. All rights reserved.
