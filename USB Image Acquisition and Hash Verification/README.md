
# CIP-B102 Lab 4: USB Forensic Acquisition

**Student:** Abdulmalik Isah Gaya  
**Registration:** C11FCDF2617171  
**Lab:** CIP-B102-Lab4

## Project overview

This repository documents a controlled forensic acquisition exercise using Kali Linux, a FAT-formatted virtual test image, `dcfldd`, MD5 and SHA-256 hashing, and read-only evidence validation. The report follows the instructor's Parts A-E and includes a professional analysis directly beneath each of the **10 original screenshots**.

> **Result: integrity verification FAILED.** The submitted screenshot shows different source and destination MD5 and SHA-256 hashes. Do not describe this acquisition as forensically verified. The screenshots also do not establish acquisition of a physical USB drive.

## Repository contents

```text
REPORT.md
README.md
evidence_screenshots/
  screenshot_01.png
  screenshot_02.png
  ...
  screenshot_10.png
```

Open `REPORT.md` in a Markdown viewer (GitHub, VS Code preview, or another CommonMark-compatible renderer). Keep `evidence_screenshots/` beside `REPORT.md` so its relative image links display correctly. The ZIP package contains everything needed.

## Report sections

1. Case metadata and executive summary
2. Purpose and methodology
3. Ten screenshots with figure-specific evidence summaries
4. Instructor requirement compliance assessment
5. Hash mismatch analysis and repeat-acquisition guidance
6. Risks, controls, conclusion and references

## Tools and methods evidenced

- Kali Linux terminal
- `mkfs.vfat` and loop mounting
- `fdisk`, `ls`, `cat`, `mount`, `umount`
- `dcfldd` with a file-backed image source
- `md5sum` and `sha256sum`
- Read-only mounting and file-content inspection

## Important limitations

- The `touch` command does not produce valid JPEG or PDF content.
- The source shown is `test_usb.img`, not a verified physical USB block device.
- A 64 MB image was acquired, but matching file size does not prove matching bytes.
- Source and destination hashes differ in the screenshot; repeat acquisition and verification are required.
- Device brand, serial, exact tool version, and full chain-of-custody details were not visible.

## Evidence preservation

The original `lab2F.docx` is not modified. Its screenshots are extracted as separate PNG files, with their displayed content preserved. The report is a new Markdown document and does not alter the submitted evidence.

## References

- Instructor-provided CIP-B102 Lab 4 practical instructions.
- `Ch8_USB_Image_Acquisition.pptx` instructor resource.
- `lab2F.docx` trainee evidence screenshots.

**Purpose:** Academic digital-forensics training and evidence documentation.
