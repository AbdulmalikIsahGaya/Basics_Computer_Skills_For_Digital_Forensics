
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

<img width="728" height="151" alt="ls_sha256_1" src="https://github.com/user-attachments/assets/67732d93-668d-47a1-9bd9-8e4d08d5b2d2" />


**Observation:** Workspace CIP-B102-Lab4-Evidence is created. The original carrier tower_original_image_for_lab.bmp is preserved and SHA-256 calculated.

**Evidence status:** Student-provided screenshot; no independent command replay.

### Figure 02. Secret evidence creation and SHA-256

<img width="562" height="216" alt="secretfile_creation_2" src="https://github.com/user-attachments/assets/04386fad-c9ec-4eab-a08a-a950e346a443" />


**Observation:** secret.txt contains the student name and a controlled message. SHA-256 is recorded. The screenshot does not show the required explicit ICDFA lab confirmation.

**Evidence status:** Student-provided screenshot; no independent command replay.

### Figure 03. Steghide embedding and image hashes

<img width="785" height="141" alt="hidesecretfile_3" src="https://github.com/user-attachments/assets/8ff4b2fa-ddb1-4c5e-8d3d-011ede7b14e0" />


**Observation:** Steghide embeds secret.txt into tower_image_for_lab.bmp with password 1234. Original and stego SHA-256 values differ, supporting that file contents changed.

**Evidence status:** Student-provided screenshot; no independent command replay.

### Figure 04. Extraction, verification and matching hashes

<img width="751" height="316" alt="extracted_4" src="https://github.com/user-attachments/assets/e1ddc424-f9c6-4d38-9860-d266f8d24de4" />


**Observation:** An initial extraction attempt fails, then a corrected extraction succeeds. diff produces no differences and the two SHA-256 values match.

**Evidence status:** Student-provided screenshot; no independent command replay.

### Figure 05. Image sizes, hashes and initial byte comparison

<img width="712" height="291" alt="verifyLs_4_1" src="https://github.com/user-attachments/assets/3b936406-78e0-48ae-8643-2d16a443257d" />



**Observation:** Both BMPs are shown as approximately 8.9 MB; hashes differ. The initial hexadecimal header bytes are displayed for the original.

**Evidence status:** Student-provided screenshot; no independent command replay.

### Figure 06. Hexadecimal and readable strings inspection

<img width="793" height="273" alt="verifyLs_4_2" src="https://github.com/user-attachments/assets/37dd7c0f-6be6-4192-b2ca-df3b9b17f1fc" />



**Observation:** Hex and strings commands inspect the stego image and original image. Readable strings alone do not prove the absence or presence of hidden content.

**Evidence status:** Student-provided screenshot; no independent command replay.

### Figure 07. Stego image strings inspection

<img width="793" height="351" alt="verifyLs_4_3" src="https://github.com/user-attachments/assets/a32ee49a-54a9-4c43-8324-465d39bd162f" />



**Observation:** The stego image is inspected using strings; much output appears binary-like. This is not a reliable standalone detection method.

**Evidence status:** Student-provided screenshot; no independent command replay.

### Figure 08. Dictionary preparation and StegSeek availability

<img width="549" height="301" alt="stegseek_6" src="https://github.com/user-attachments/assets/4f5fc9ac-4adb-4b85-99de-202db9e720ff" />


**Observation:** A short wordlist includes 1234. StegSeek is initially unavailable, and the installation prompt is shown.

**Evidence status:** Student-provided screenshot; no independent command replay.

### Figure 09. Known-password recovery using StegSeek

<img width="441" height="203" alt="stegseekout_7" src="https://github.com/user-attachments/assets/ee7c5c74-101b-4e62-858c-97632b5e29f8" />


**Observation:** StegSeek 0.6 finds passphrase 1234 and extracts the original secret.txt into a .out file; recovered message is displayed.

**Evidence status:** Student-provided screenshot; no independent command replay.

### Figure 10. Independent hidden note and embedding

<img width="794" height="336" alt="task_1" src="https://github.com/user-attachments/assets/83ea29ab-066c-43b8-89f4-3a462b9db43b" />


**Observation:** Independent note explains steganography and forensic relevance. It is embedded into abdulmalik_stego.bmp with a separate password.

**Evidence status:** Student-provided screenshot; no independent command replay.

### Figure 11. Independent note integrity and password recovery

<img width="770" height="61" alt="task_2" src="https://github.com/user-attachments/assets/e71c7bbf-8f2b-400c-9dde-5a608a71856e" />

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
