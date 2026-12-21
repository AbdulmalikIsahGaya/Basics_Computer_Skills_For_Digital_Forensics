
# ICDFA Lab 4 | Evidence Package

**Student:** Abdulmalik Isah Gaya  
**Module:** 8, Steganography and Hidden Data Analysis

## Contents

- `report.md`: complete forensic report with 11 embedded screenshot references and individual analyses.
- `lab4_screenshot_01.png` through `lab4_screenshot_11.png`: screenshots extracted from the supplied DOCX.
- `Lab4_Steganography_Forensic_Report.pdf`: formatted report, one screenshot and its analysis per page.
- `Abdulmalik_Isah_Gaya_Lab4_B102.docx`: original student evidence document (supplied separately).

## How to view

Open `report.md` in a Markdown viewer with the PNG files in the same directory. The PDF is self-contained.

## Workflow summary

1. Preserve and hash the original BMP carrier.
2. Create and hash `secret.txt`.
3. Embed using Steghide with authorized lab password `1234`.
4. Extract and compare SHA-256 and `diff`.
5. Compare BMP sizes, hashes, headers and strings.
6. Test controlled password recovery with StegSeek and a short wordlist.
7. Repeat independently with a named hidden note and a chosen password.

## Evidence limitations

This package documents screenshot observations, not independently verified filesystem artifacts. The original carrier URL was not provided. The initial secret screenshot does not show the required explicit ICDFA lab confirmation. Do not interpret visually similar BMPs as byte-identical.

## Attribution

All screenshots originate from the user-supplied Word document.
