
# ICDFA Module 8 | Steganography and Hidden Data Analysis

**Student:** Abdulmalik Isah Gaya  
**Cohort:** 11 | Cybersecurity and Digital Forensics  
**Evidence source:** Abdulmalik_Isah_Gaya_Lab4_B102.docx  
**Scope:** Parts A–G, screenshots supplied by student  

## Executive summary

The supplied screenshots document carrier preservation, secret creation, Steghide embedding and extraction, integrity checks, image comparison, controlled dictionary recovery, and an independent exercise. Observations below are based on screenshot evidence rather than independent execution.

## Technical background

**Encryption** transforms plaintext into ciphertext to protect meaning; **steganography** conceals the existence of a message within a carrier. **Insertion** adds data into a file or unused region; **substitution** replaces carrier bits or values. **Least significant bit (LSB)** substitution changes low-order sample bits, often with small visual impact. Steghide is a steganography utility, but the screenshots alone do not establish which internal bit-placement algorithm was used.

## Evidence handling and integrity

The carrier is preserved as `tower_original_image_for_lab.bmp`; the stego output is `tower_image_for_lab.bmp`. SHA-256 values are shown in the screenshots but not independently recomputed from the actual BMP or text files. A SHA-256 difference proves byte-level differences, not by itself hidden data. Matching original/extracted text hashes and an empty `diff` support successful recovery.

## Method and observed results

**Part A:** Working directory and original carrier hash documented. **Part B:** `secret.txt` created and hashed. **Part C:** Steghide embed with lab password `1234` succeeds. **Part D:** Extraction succeeds after an initial failed attempt; hashes match. **Part E:** BMP size, hash, hex and strings comparisons documented. **Part F:** StegSeek initially absent, then version 0.6 recovers `1234` from the controlled wordlist. **Part G:** Independent note embedded, extracted, hash-verified, and password recovered using a small wordlist.

## Limitations and corrective actions

The carrier download URL in the assignment is blank, so the original authorized download cannot be independently verified. The underlying carrier and extracted evidence files were not supplied, only screenshots. The screenshot of `secret.txt` does not show the requested ICDFA lab confirmation line. The screenshot sequence does not establish a complete chain of custody or exact timestamps for every action. For submission, retain the actual carrier, stego files, notes, wordlists and SHA-256 manifest alongside this report.

## Conclusion

The screenshot record supports successful Steghide embedding/extraction and both controlled dictionary tests. The strongest integrity evidence is the matching SHA-256 values for each original/extracted secret. The report distinguishes demonstrated actions from items that could not be independently validated.

## Screenshot-by-screenshot forensic observations

### Figure 01. Evidence workspace and original BMP hash

![Screenshot 01](lab4_screenshot_01.png)

**Observation:** Workspace CIP-B102-Lab4-Evidence is created. The original carrier tower_original_image_for_lab.bmp is preserved and SHA-256 calculated.

**Evidence status:** Student-provided screenshot; no independent command replay.

### Figure 02. Secret evidence creation and SHA-256

![Screenshot 02](lab4_screenshot_02.png)

**Observation:** secret.txt contains the student name and a controlled message. SHA-256 is recorded. The screenshot does not show the required explicit ICDFA lab confirmation.

**Evidence status:** Student-provided screenshot; no independent command replay.

### Figure 03. Steghide embedding and image hashes

![Screenshot 03](lab4_screenshot_03.png)

**Observation:** Steghide embeds secret.txt into tower_image_for_lab.bmp with password 1234. Original and stego SHA-256 values differ, supporting that file contents changed.

**Evidence status:** Student-provided screenshot; no independent command replay.

### Figure 04. Extraction, verification and matching hashes

![Screenshot 04](lab4_screenshot_04.png)

**Observation:** An initial extraction attempt fails, then a corrected extraction succeeds. diff produces no differences and the two SHA-256 values match.

**Evidence status:** Student-provided screenshot; no independent command replay.

### Figure 05. Image sizes, hashes and initial byte comparison

![Screenshot 05](lab4_screenshot_05.png)

**Observation:** Both BMPs are shown as approximately 8.9 MB; hashes differ. The initial hexadecimal header bytes are displayed for the original.

**Evidence status:** Student-provided screenshot; no independent command replay.

### Figure 06. Hexadecimal and readable strings inspection

![Screenshot 06](lab4_screenshot_06.png)

**Observation:** Hex and strings commands inspect the stego image and original image. Readable strings alone do not prove the absence or presence of hidden content.

**Evidence status:** Student-provided screenshot; no independent command replay.

### Figure 07. Stego image strings inspection

![Screenshot 07](lab4_screenshot_07.png)

**Observation:** The stego image is inspected using strings; much output appears binary-like. This is not a reliable standalone detection method.

**Evidence status:** Student-provided screenshot; no independent command replay.

### Figure 08. Dictionary preparation and StegSeek availability

![Screenshot 08](lab4_screenshot_08.png)

**Observation:** A short wordlist includes 1234. StegSeek is initially unavailable, and the installation prompt is shown.

**Evidence status:** Student-provided screenshot; no independent command replay.

### Figure 09. Known-password recovery using StegSeek

![Screenshot 09](lab4_screenshot_09.png)

**Observation:** StegSeek 0.6 finds passphrase 1234 and extracts the original secret.txt into a .out file; recovered message is displayed.

**Evidence status:** Student-provided screenshot; no independent command replay.

### Figure 10. Independent hidden note and embedding

![Screenshot 10](lab4_screenshot_10.png)

**Observation:** Independent note explains steganography and forensic relevance. It is embedded into abdulmalik_stego.bmp with a separate password.

**Evidence status:** Student-provided screenshot; no independent command replay.

### Figure 11. Independent note integrity and password recovery

![Screenshot 11](lab4_screenshot_11.png)

**Observation:** Original and extracted independent note SHA-256 values match. StegSeek 0.6 identifies the chosen passphrase gaya2026 and reports extraction.

**Evidence status:** Student-provided screenshot; no independent command replay.

## Reproducibility reference

```bash
sha256sum tower_original_image_for_lab.bmp secret.txt
steghide embed -ef secret.txt -cf tower_original_image_for_lab.bmp -sf tower_image_for_lab.bmp -p 1234
steghide extract -sf tower_image_for_lab.bmp -xf extracted/extracted_secret.txt -p 1234
diff secret.txt extracted/extracted_secret.txt
sha256sum secret.txt extracted/extracted_secret.txt
ls -lh tower_original_image_for_lab.bmp tower_image_for_lab.bmp
xxd -l 48 tower_original_image_for_lab.bmp
xxd -l 48 tower_image_for_lab.bmp
stegseek tower_image_for_lab.bmp lab4_wordlists.txt
```

*Run only on authorized lab material. The independent task uses `abdulmalik_stego.bmp` and `abdulmalik_isah_gaya_hidden_note.txt`.*

## Source and image attribution

All screenshots are extracted unchanged from the student-supplied DOCX. No AI-generated visual assets are used.
