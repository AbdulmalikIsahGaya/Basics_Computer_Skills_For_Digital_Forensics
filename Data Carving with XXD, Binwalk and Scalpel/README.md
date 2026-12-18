
# CIP-B102 Lab 3 — Data Carving and File Recovery

**Analyst:** Abdulmalik Isah Gaya  
**Format:** Markdown report with preserved screenshot evidence  
**Status:** Practical demonstrated; some verification requirements outstanding

## Overview

This repository documents a junior forensic analyst's examination of JPEG signatures, raw DD image structures, file metadata, archive contents and Scalpel-carved JPEG candidates. It follows the instructor's Parts A–F and is based on screenshots supplied in `lab3F.docx` and the lecture `Ch10_Data_Carving_and_Recovery.pptx`.

## Files

- [`REPORT.md`](REPORT.md): Full professional report, methodology, findings, screenshot-by-screenshot analysis, reproducible commands and limitations.
- `lab3_screenshots/screenshot_01.png` through `screenshot_23.png`: Original extracted screenshot images used by the report.

**Download the complete ZIP**, not just `REPORT.md`, to ensure the relative screenshot links render in Markdown viewers such as GitHub and VS Code.

## Tools covered

`xxd`, `strings`, `file`, `md5sum`, `sha256sum`, `cmp`, `img_stat`, `mmls`, `fsstat`, `fls`, `istat`, `icat`, `blkcat`, `binwalk`, `7z`, `scalpel`.

## Key observations

- JPEG SOI/EOI markers found: `FF D8` / `FF D9`.
- Reconstructed JPEG reported byte-identical with `cmp` and matching MD5 values.
- Nikon D4 and Adobe-related text observed in the JPEG.
- FAT12 filesystem inspected in `Ch01InChap01.dd`.
- FAT16 USB image partition start verified as sector **128**.
- Scalpel 1.60 reported **17 candidate JPEG files**.

## Important limitations

- Screenshots do not show SHA-256 comparison for the reconstructed JPEG pair.
- Two recovered JPEGs and individual carved-file hashes were not fully documented.
- `File_carving.docx` was not provided for its separate embedded-file exercise.
- The source binary images and recovered files were not provided; findings have not been independently rerun.

## Evidence handling

Do not modify original evidence. Keep a copy of baseline hashes, tool logs, `audit.txt`, carved-file hashes and screenshots. Use a new output folder for each Scalpel run.

## Academic use

Prepared for the CIP-B102 forensic file-carving practical. The report describes **observed evidence** separately from recommended verification steps.
