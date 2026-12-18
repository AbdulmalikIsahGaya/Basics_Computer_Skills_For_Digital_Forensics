
# CIP-B102 Lab 3: Data Carving and File Recovery

**Professional digital forensic practical report**  
**Analyst:** Abdulmalik Isah Gaya  
**Case ID:** CIP-B102-Lab3  
**Environment:** Kali Linux  
**Evidence source:** `lab3F.docx` screenshots and instructor `Ch10_Data_Carving_and_Recovery.pptx`

## Executive summary

This examination covers JPEG signature inspection and reconstruction, metadata-like string analysis, FAT12 examination with The Sleuth Kit (TSK), Binwalk signature scanning, FAT16 partition identification, and JPEG carving with Scalpel. The supplied screenshots demonstrate a byte-identical reconstructed JPEG, a FAT16 USB-image partition beginning at sector 128, and **17 candidate JPEG files carved by Scalpel 1.60**. They do not show all requested cryptographic checks on individual recovered files or the instructor's separate `File_carving.docx` exercise. Results below distinguish confirmed observations from incomplete verification.

## Scope, preservation and evidence register

- **`J_ub_law.jpg`:** JPEG sample used for hex, metadata-string and reconstruction work.
- **`Ch01InChap01.dd`:** raw 1,474,560-byte forensic image examined with TSK and Binwalk.
- **`120M.7z`:** training archive; successfully extracted to a `120M` folder.
- **`120M/usb_fat_carving.001`:** extracted USB forensic image used for `mmls` and Scalpel.
- **`File_carving.docx`:** not supplied as an executable evidence resource; manual/automatic embedded-document extraction is not demonstrated.

Original evidence should remain unchanged. Work from forensic copies and retain original hashes, command logs, and the Scalpel audit file. The source binary evidence files were **not uploaded** with this request, so results are reported from the provided screenshots rather than independently reproduced.

## Why carving is necessary

Normal filesystem access depends on directory entries, allocation records and other metadata. When those records are deleted, damaged or unreliable, content may still be recoverable by locating file-format signatures and interpreting raw sectors. JPEG carving commonly looks for `FF D8` (SOI) and `FF D9` (EOI), but signature matches can produce false positives, partial files or ambiguous boundaries. Recovery is therefore distinct from proof of authenticity.

## Screenshot-by-screenshot forensic observations

### Figure 01 — Scalpel audit: carved file inventory

<img width="792" height="290" alt="scalpel18" src="https://github.com/user-attachments/assets/7f04ff8f-d2a5-4a01-9067-5617bc8e49e6" />


**Analysis:** The Scalpel audit lists JPEG-named recovered artifacts with start positions, lengths and source `usb_fat_carving.001`. The screenshot supports an inventory of 17 entries, not confirmation that every recovered image is intact.

### Figure 02 — 7z archive identification and initial hashes

<img width="543" height="295" alt="120md5andshasum16" src="https://github.com/user-attachments/assets/92db1028-e4fc-477f-b78c-d7f292335574" />


**Analysis:** `file 120M*` identifies `120M.7z` as a 7-Zip archive. MD5 and SHA-256 were calculated for the archive; attempting `sha256` first failed because the correct standard command is `sha256sum`. Hashing the `120M` directory itself produced an expected directory error.

### Figure 03 — Binwalk scan of DD evidence

<img width="463" height="85" alt="binwalk14" src="https://github.com/user-attachments/assets/0a84c01c-9005-49df-b0ec-9424ce68a62e" />


**Analysis:** `binwalk Ch01InChap01.dd` produced column headings without reported signature hits. This is a negative scan result for that file under the shown settings, not proof that no embedded content exists.

### Figure 04 — Carved JPEG preview and opening error

<img width="787" height="343" alt="display21" src="https://github.com/user-attachments/assets/4b63ba1f-7542-4a60-9987-1cde5739fe24" />


**Analysis:** A carved JPEG is displayed with an ImageMagick viewer. A subsequent `display` command reports a missing file, indicating a path or filename issue. The successful preview establishes that at least one carved image was viewable; the error should be retained in the audit trail.

### Figure 05 — JPEG metadata-related strings

<img width="785" height="239" alt="findings_2_6" src="https://github.com/user-attachments/assets/46c775be-4653-490b-b54b-9231a174da88" />


**Analysis:** `strings` filtered `J_ub_law.jpg` for camera, software and date-like terms. The resulting `findings.txt` shows `NIKON CORPORATION`, `NIKON D4`, Adobe/Photoshop references and timestamp-like strings. These are file-embedded strings, not independent proof of capture date or authorship.

### Figure 06 — Additional Adobe strings

<img width="467" height="86" alt="findings_3_6" src="https://github.com/user-attachments/assets/77f29871-e935-429f-9860-a0822113ba5b" />


**Analysis:** Additional JPEG strings include `Copyright 1999 Adobe Systems Incorporated`, `Adobe RGB (1998)` and `Adobe`. These indicate software/color-profile-related text; they do not establish the identity of a photographer.

### Figure 07 — TSK directory enumeration

<img width="382" height="184" alt="fls9" src="https://github.com/user-attachments/assets/255a3e6c-6c1a-4fbf-89a6-e9cc9ce7e796" />


**Analysis:** `fls Ch01InChap01.dd` enumerates FAT directory entries. Deleted entries include `Billing Letter.doc` (8), `confirmation.txt` (11), `letter1.txt` (15), and `Regrets.doc` (17). `Income.xls` is shown at entry 13.

### Figure 08 — FAT12 filesystem statistics

<img width="308" height="334" alt="fsstat_1_8" src="https://github.com/user-attachments/assets/d7fb8fd0-c8e3-4418-8cd5-4042feed04d9" />


**Analysis:** `fsstat` identifies FAT12 and shows the image filesystem layout: boot sector 0, FAT copies at sectors 1–9 and 10–18, root directory 19–32 and cluster area 33–2879.

### Figure 09 — TSK allocation and sector information

<img width="375" height="227" alt="fsstat_2_8" src="https://github.com/user-attachments/assets/f083bfb1-5baa-492d-86a2-c642b1b9c4c2" />


**Analysis:** The continued `fsstat` output records 512-byte sectors and 512-byte clusters, plus FAT chain examples. These values are specific to `Ch01InChap01.dd` and must not be reused as USB partition offsets.

### Figure 10 — JPEG SOI and EOI inspection

<img width="527" height="218" alt="headAndTail3" src="https://github.com/user-attachments/assets/87a2fa94-729c-47cc-ac65-87dfe33d8a17" />


**Analysis:** `xxd J_ub_law.jpg | head -5` begins with `FF D8 FF E1` and an Exif marker; the tail ends in `FF D9`. These are the JPEG start-of-image and end-of-image markers, respectively.

### Figure 11 — Raw DD image characteristics

<img width="362" height="136" alt="imgsta7" src="https://github.com/user-attachments/assets/eb906de0-e9c6-42d0-9dd2-dce74c3b15ce" />


**Analysis:** `img_stat Ch01InChap01.dd` identifies a raw image of 1,474,560 bytes with 512-byte sectors. This characterizes the DD evidence independently of the 120 MB USB carving image.

### Figure 12 — Deleted-file inode metadata

<img width="394" height="228" alt="istat13" src="https://github.com/user-attachments/assets/89f55d40-2723-4324-94fc-c2b273a517ae" />


**Analysis:** `istat Ch01InChap01.dd 11` shows an unallocated directory entry for `confirmation.txt`, size 227 bytes, with data at sector 284 and recorded timestamps. Deleted metadata can be stale and should be interpreted cautiously.

### Figure 13 — Baseline hashes of supplied evidence

<img width="602" height="265" alt="mdAndshasum" src="https://github.com/user-attachments/assets/ca258c87-dd40-46ee-9b4e-59e01127281a" />


**Analysis:** The working directory listing and `md5sum`/`sha256sum` commands demonstrate baseline hashing of `Ch01InChap01.dd`, `J_ub_law.jpg`, and `120M.7z`. The screenshot preserves the digest outputs; their values should be transcribed directly rather than guessed.

### Figure 14 — TSK file content recovery

<img width="461" height="156" alt="recoveredFile12" src="https://github.com/user-attachments/assets/630cb35e-86c2-4994-b12c-9a52bd1d1c50" />


**Analysis:** `icat` accesses file content using the inode/directory-entry number identified by TSK. This demonstrates logical recovery where a usable metadata reference remains, complementing signature-based carving.

### Figure 15 — JPEG reconstruction hash comparison

<img width="793" height="226" alt="reverse4" src="https://github.com/user-attachments/assets/706a6e9a-ae06-4afb-8c49-8be3bfb42cc7" />


**Analysis:** The original `J_ub_law.jpg` and reconstructed `J_ub_law_reverse.jpg` have matching MD5 values in the screenshot (`83a360ac7f7e0ca318e5bfe39f95f137`). The screenshot does not visibly demonstrate a SHA-256 comparison of this pair; that requirement remains to be documented.

### Figure 16 — Scalpel carving execution

<img width="792" height="290" alt="scalpel18" src="https://github.com/user-attachments/assets/624dbca7-4040-4e9a-8f0e-1e07fc040d64" />


**Analysis:** `scalpel 120M/usb_fat_carving.001 -o output` processes the approximately 119 MB image and reports 17 carved files, including two JPEG signature classes (8 and 9 matches). This confirms execution and candidate recovery, not full integrity validation of each artifact.

### Figure 17 — Carved directory and audit log

<img width="643" height="343" alt="scalpelOUTPUT19" src="https://github.com/user-attachments/assets/11278ab5-f3b8-41bc-9391-c29c15bc727c" />


**Analysis:** The output directory contains `audit.txt` and two JPEG subdirectories. The audit records Scalpel 1.60, the input image, command, output path and recovered filenames. This is the primary reproducibility record for the carving run.

### Figure 18 — Consolidated TSK output

<img width="348" height="247" alt="TSK" src="https://github.com/user-attachments/assets/d4b10265-08e9-4b82-a119-b01c72060157" />


**Analysis:** A saved `TSK.txt` report shows image and filesystem examination outputs. Retaining command outputs in a text log supports independent review beyond screenshots.

### Figure 19 — Detailed FAT layout evidence

<img width="348" height="325" alt="TSK_2_11" src="https://github.com/user-attachments/assets/cbada8ef-d4f1-4e4c-aec6-f5cf029686a3" />


**Analysis:** The continued filesystem report documents FAT sectors, cluster area and metadata ranges. The layout helps locate file data units and interpret `blkcat` results without relying on assumed block addresses.

### Figure 20 — Binary reconstruction byte comparison

<img width="523" height="57" alt="verify5" src="https://github.com/user-attachments/assets/a99c2cfa-d85f-4a23-8ed9-91a1160f5100" />


**Analysis:** `cmp J_ub_law.jpg J_ub_law_reverse.jpg && echo "FILES ARE IDENTICAL"` returns `FILES ARE IDENTICAL`. This is strong evidence of byte-for-byte equivalence between the original and reconstructed JPEG, assuming both named files are the intended artifacts.

### Figure 21 — USB image hash and partition table

<img width="722" height="271" alt="verifySHAMMD5_17" src="https://github.com/user-attachments/assets/8acab20c-fe15-4e86-adce-11ecfb9961bf" />


**Analysis:** `md5sum` and `sha256sum` were run on `120M/usb_fat_carving.001`. `mmls` identifies a DOS partition table with a FAT16 partition beginning at sector **128** (512-byte sectors). This confirms the offset for this image; it is not an assumption copied from the lecture.

### Figure 22 — JPEG file identification

![Figure 22: JPEG file identification](lab3_screenshots/screenshot_22.png)

**Analysis:** `file J_ub_law.jpg` identifies JPEG/Exif data and reports `NIKON CORPORATION` and `NIKON D4`; the filesystem listing shows an approximately 1.7 MB JPEG. Exif dimensions and displayed JPEG dimensions may differ; preserve the original tool output.

### Figure 23 — 7z archive extraction

<img width="529" height="354" alt="xtraction15" src="https://github.com/user-attachments/assets/23b0c45b-f469-4abf-a6d3-c1d587f04ba9" />



**Analysis:** `7z x 120M.7z` completed with `Everything is Ok`, extracting two files under one folder. This demonstrates successful archive unpacking before TSK and Scalpel analysis.

## Instructor requirements assessment

| Part | Requirement | Evidence-based status |
|---|---|---|
| A | JPEG SOI/EOI with `xxd` | Demonstrated (Figure 10) |
| A | Hex dump and reverse reconstruction | Reconstruction verified with `cmp` and MD5 (Figures 15, 20); SHA-256 pair comparison not shown |
| B | Camera/software/name/date strings | Demonstrated for strings actually returned (Figures 5, 6, 22); other requested fields must be marked **not found** unless independently observed |
| C | `img_stat`, `fsstat`, `fls`, `icat` and data units | Substantially demonstrated (Figures 7–12, 14, 18–19); specific `blkcat` output is not clearly evidenced |
| D | Binwalk discovery | Scan shown with no hits for `Ch01InChap01.dd` (Figure 3); `File_carving.docx` workflow not demonstrated |
| E | Extract archive and hash USB image | Demonstrated (Figures 2, 21, 23) |
| E | Verify partition offset with `mmls` | **Confirmed: 128 sectors** for `usb_fat_carving.001` (Figure 21) |
| F | Run Scalpel and inspect audit | Demonstrated; **17 candidate JPEGs** (Figures 1, 16, 17) |
| F | Inspect two JPEGs and hash recovered artifacts | One viewable image is evidenced (Figure 4); two-image inspection and per-file hashes not fully evidenced |

## Key technical findings

1. **JPEG markers:** `J_ub_law.jpg` starts with `FF D8 FF E1` and ends with `FF D9`, consistent with an Exif JPEG.
2. **Reconstruction:** The screenshot shows identical MD5 values for the original and reconstructed JPEG, and `cmp` reports byte-for-byte equality. SHA-256 comparison for the reconstructed pair remains undocumented.
3. **Metadata-like content:** Nikon D4 and Adobe-related strings are visible. Do not infer photographer identity or a reliable capture date from strings alone.
4. **TSK filesystem:** `Ch01InChap01.dd` is a raw FAT12 image with 512-byte sectors. The deleted `confirmation.txt` directory entry 11 references sector 284.
5. **USB partition:** `mmls` confirms FAT16 begins at sector 128, equivalent to **65,536 bytes** at 512 bytes per sector. For partition-aware TSK commands, use `-o 128` only against that USB image.
6. **Carving:** Scalpel reports **17 candidate JPEG files** and creates `audit.txt`. File count is not equivalent to validated recovery count.

## Reproducible commands and verification checklist

These commands document the intended workflow. They are **not claims that all commands were executed in the screenshots**. Run only on authorized training copies, keeping outputs outside the evidence directory.

```bash
mkdir -p ~/CIP-B102-Lab3-Evidence/{logs,analysis}
cd ~/CIP-B102-Lab3-Evidence

# Baseline evidence hashes
md5sum Ch01InChap01.dd J_ub_law.jpg 120M.7z | tee logs/baseline_md5.txt
sha256sum Ch01InChap01.dd J_ub_law.jpg 120M.7z | tee logs/baseline_sha256.txt

# JPEG signature inspection and lossless reverse dump
xxd J_ub_law.jpg | head -5
xxd J_ub_law.jpg | tail -5
xxd -p J_ub_law.jpg > analysis/J_ub_law.hex
xxd -r -p analysis/J_ub_law.hex analysis/J_ub_law_reverse.jpg
md5sum J_ub_law.jpg analysis/J_ub_law_reverse.jpg
sha256sum J_ub_law.jpg analysis/J_ub_law_reverse.jpg
cmp J_ub_law.jpg analysis/J_ub_law_reverse.jpg
strings J_ub_law.jpg | grep -Ei 'nikon|adobe|photoshop|software|artist|copyright|date' || true

# TSK examination: confirm metadata IDs and sector references from outputs
img_stat Ch01InChap01.dd
mmls Ch01InChap01.dd
fsstat Ch01InChap01.dd
fls Ch01InChap01.dd
istat Ch01InChap01.dd 11
icat Ch01InChap01.dd 11 > analysis/confirmation_recovered.txt
blkcat Ch01InChap01.dd 284 > analysis/sector_284.bin

# Embedded signature scan (no-hit results are valid observations)
binwalk Ch01InChap01.dd

# Archive and USB partition inspection
7z l 120M.7z
7z x 120M.7z
md5sum 120M/usb_fat_carving.001
sha256sum 120M/usb_fat_carving.001
mmls 120M/usb_fat_carving.001
fls -o 128 120M/usb_fat_carving.001

# Scalpel: enable JPEG rules in a COPY of the config, not the system config.
# Edit analysis/scalpel.conf to enable the needed JPG/JPEG signatures.
cp /etc/scalpel/scalpel.conf analysis/scalpel.conf
# nano analysis/scalpel.conf
scalpel -c analysis/scalpel.conf 120M/usb_fat_carving.001 -o analysis/scalpel_output
find analysis/scalpel_output -type f -name '*.jpg' -print
cat analysis/scalpel_output/audit.txt
find analysis/scalpel_output -type f -name '*.jpg' -exec sha256sum {} + > logs/carved_sha256.txt
find analysis/scalpel_output -type f -name '*.jpg' -exec md5sum {} + > logs/carved_md5.txt
```

**Operational cautions:** `icat` relies on filesystem metadata and is not the same as carving. `blkcat` sector 284 refers to the FAT12 DD image only. A separate partitioned image requires offset-aware interpretation. Review `scalpel.conf` before running and use a fresh output directory, since Scalpel may refuse to overwrite an existing directory.

## Errors, limitations and remaining evidence

- `sha256` was not recognized; the valid command used later was `sha256sum`.
- Hashing the `120M` directory directly caused an expected “Is a directory” error.
- Binwalk returned no detected structures for the shown DD scan.
- A `display` attempt failed because the named image path did not exist, despite a separate successful JPEG preview.
- The separate `File_carving.docx` binary was not supplied, so its manual and Binwalk extraction demonstration cannot be verified.
- A verified SHA-256 comparison of the reconstructed JPEG and individual hashes of all carved JPEGs are not visible.
- At least two recovered JPEGs should be opened and recorded with filenames, dimensions, file type, hashes and any decoding errors. Only one preview is clearly shown.
- The underlying evidence images and carved files were not attached, so no independent rehash or content validation was possible.

## Conclusion

The submitted work demonstrates the essential data-carving workflow: JPEG signature analysis, binary reconstruction, TSK filesystem examination, archive extraction, partition-offset confirmation and Scalpel recovery. The strongest results are byte-level equality of the reconstructed JPEG, the confirmed FAT16 start offset of 128 sectors and 17 carved JPEG candidates. The report remains **partially verified** until SHA-256 reconstruction checks, recovered-file hashes, two-image validation and any required embedded-document exercise are documented.

## References

- Instructor's CIP-B102 Lab 3 practical briefing (Parts A–F).
- `Ch10_Data_Carving_and_Recovery.pptx`, supplied lecture resource.
- `lab3F.docx`, original screenshot evidence, preserved without modification.
