
# CIP-B102 Lab 4: Controlled USB Forensic Image Acquisition

**Professional Practical Report | Evidence-based review**

| Field | Recorded information |
|---|---|
| Case / Lab ID | CIP-B102-Lab4 |
| Student | Abdulmalik Isah Gaya |
| Registration number | C11FCDF2617171 (visible in evidence text) |
| Evidence preparation date | 16 December 2026 (visible in evidence text) |
| Environment | Kali Linux running in a VMware virtual environment |
| Acquisition approach shown | `dcfldd` copying a FAT-formatted, file-backed test image |
| Source | `test_usb.img` |
| Acquired image | `CIPB102_Lab4_Abdulmalik_Isah_Gaya_USB.dd` |
| Approximate image size | 64 MB |
| Verification algorithms | MD5 and SHA-256 |
| Physical USB brand, capacity, serial | Not evidenced in supplied screenshots |
| `dcfldd` version / exact acquisition time | Not evidenced in supplied screenshots |
| Image storage location | Working directory `~/CIP-B102-Lab4-Evidence` shown; absolute path not independently verified |
| Integrity result | **FAIL: source and image MD5/SHA-256 hashes differ** |

> **Scope and evidence limitation:** This report is based on ten screenshots extracted from the submitted `lab2F.docx` and the supplied instructor briefing. It does not assert steps, hash matches, device identities, or tool versions that are not visible. The original Word document has not been changed.

## 1. Executive summary

The trainee prepared a controlled FAT-formatted test image, added the required identification text file, copied the image using `dcfldd`, calculated MD5 and SHA-256 hashes, and confirmed the expected text file could be read from the resulting `.dd` image. The screenshots support a **virtual-image acquisition workflow**, not direct acquisition of a physical USB flash drive. Critically, both source-versus-destination hash comparisons differ. Therefore, **the acquired image cannot currently be certified as an exact forensic copy of the source**. Investigation and repeat acquisition are required before a passing submission.

## 2. Purpose and methodology

Forensic disk imaging preserves a bit-for-bit representation of the examined medium so that subsequent analysis can be performed on a copy while minimizing changes to the source. This lab uses a controlled evidence file, a FAT-formatted test image, `dcfldd` acquisition, MD5 and SHA-256 comparison, and read-only mounting to validate the copied contents. A source-to-image hash match is the central integrity criterion; file presence alone is not sufficient.

## 3. Screenshot-by-screenshot examination

### Figure 01. Evidence preparation and file creation

<img width="268" height="140" alt="Capture" src="https://github.com/user-attachments/assets/8dbda68c-0299-4da8-8743-af198549736f" />


**Evidence summary:** The trainee created the working folder and opened `Abdulmalik_Isah_Gaya.txt` for editing. The `touch` commands also created `test_image.jpg` and `test_document.pdf`; these commands alone create empty files, not valid image or PDF content. The screenshot does not establish that these files were copied into the forensic image.

### Figure 02. Evidence text file listing

<img width="513" height="73" alt="Capture1" src="https://github.com/user-attachments/assets/2319cac0-73e9-40d3-9853-0d9d862fe862" />


**Evidence summary:** The listing confirms `Abdulmalik_Isah_Gaya.txt` exists inside `/tmp/myusb/CIP-B102-Lab4-Evidence/` and is 169 bytes. This supports preparation of the required named evidence file, although it does not by itself prove a physical USB was used.

### Figure 03. FAT filesystem preparation and loop mounting

<img width="382" height="216" alt="Capture2" src="https://github.com/user-attachments/assets/c9dd62fb-b315-4c82-97de-f8d7515abe7b" />


**Evidence summary:** `mkfs.vfat test_usb.img` formatted a disk-image file as FAT; the image was then loop-mounted at `/tmp/myusb`, and the required evidence directory was created. The visible commands indicate a **file-backed virtual test medium**, not direct preparation of an attached physical USB.

### Figure 04. Disk identification with fdisk

<img width="379" height="215" alt="fdisk_show" src="https://github.com/user-attachments/assets/c7a6fa67-b391-40db-a0de-11b4657eafe0" />


**Evidence summary:** An unprivileged `fdisk -l` returned a permission error. `sudo fdisk -l` subsequently listed `/dev/sda` as an approximately 80.09 GiB VMware virtual disk. This screenshot does **not** identify a USB drive; `/dev/sda` must not be assumed to be the USB acquisition source.

### Figure 05. Working directory and acquisition artifacts

<img width="616" height="163" alt="ls-lh" src="https://github.com/user-attachments/assets/a0623f60-f9b0-4fe4-bb63-19c69df37cf8" />


**Evidence summary:** The directory listing shows `test_usb.img` (64 MB) and `CIPB102_Lab4_Abdulmalik_Isah_Gaya_USB.dd` (64 MB), alongside the evidence text file and other artifacts. Equal file sizes are consistent with a full-size copy but do not prove identical bytes.

### Figure 06. dcfldd acquisition and MD5 logging

<img width="791" height="228" alt="md5sum" src="https://github.com/user-attachments/assets/336b4bc1-8257-4f9b-8581-7fab371abc39" />


**Evidence summary:** The command `sudo dcfldd if=test_usb.img of=CIPB102_Lab4_Abdulmalik_Isah_Gaya_USB.dd bs=512 md5log=md5.txt conv=noerror,sync status=progress` is shown. The output reports 131,072 blocks written and an MD5 log; this demonstrates an imaging attempt from a **source image file** to a destination `.dd` file.

### Figure 07. MD5 and SHA-256 comparison

<img width="773" height="215" alt="mdandshasum" src="https://github.com/user-attachments/assets/181d3c43-05f0-4c90-9533-2e97ae877900" />


**Evidence summary:** The screenshot shows **different MD5 values** for `test_usb.img` and the acquired `.dd` file, and **different SHA-256 values** as well. Consequently, the acquisition **fails the required source-versus-image hash integrity test**. The logged MD5 matching the destination MD5 does not resolve the source mismatch. Exact hash strings should be copied directly from the terminal output before final submission.

### Figure 08. Acquisition output and file inventory

<img width="794" height="281" alt="partc" src="https://github.com/user-attachments/assets/af57385e-e011-4edc-b1b2-493d7b9c3c0a" />


**Evidence summary:** The acquisition output again shows `dcfldd` writing 131,072 blocks (64 MB) and lists the resulting `.dd` file. This corroborates the output artifact but does not establish source integrity, physical USB identity, or a successful source/image hash match.

### Figure 09. Read-only image validation and evidence contents

<img width="670" height="308" alt="parte" src="https://github.com/user-attachments/assets/d7847cc0-6f06-4895-9fa2-9bc114015acb" />


**Evidence summary:** The acquired `.dd` image was mounted with `sudo mount -o ro,loop ... /tmp/check`. Recursive listing shows `CIP-B102-Lab4-Evidence/Abdulmalik_Isah_Gaya.txt`. The file content visibly includes the student name, registration number `C11FCDF2617171`, date `16 December 2026`, and the controlled-acquisition statement. This satisfies the expected-file presence check for the **image examined**.

### Figure 10. Evidence directory listing and unmounting

<img width="477" height="116" alt="umount" src="https://github.com/user-attachments/assets/1676561f-8e3f-4faa-9cc8-c7ed1ac8f74d" />


**Evidence summary:** The evidence directory was listed and the source loop mount `/tmp/myusb` was unmounted. This is a useful cleanup step; the screenshot does not show a separate unmount of `/tmp/check`.

## 4. Assessment against the instructor's requirements

| Requirement | Status | Evidence or gap |
|---|---|---|
| Controlled evidence folder and named text file | **Demonstrated in virtual medium** | Figures 1-3 and 9 |
| Full name, registration, date and statement | **Demonstrated** | Figure 9 |
| Physical approved USB and its identification | **Not demonstrated** | Figure 4 shows VMware `/dev/sda`, not an identified USB |
| Case metadata, tool/version, device brand/capacity, time | **Partial** | Some metadata appears, but several fields are absent |
| Raw acquisition using `dd`/`dcfldd` | **Demonstrated for image-file source** | Figures 6 and 8 |
| MD5 and SHA-256 of source and acquired image | **Demonstrated** | Figure 7 |
| Matching source/image hashes | **Failed** | Figure 7 shows mismatches |
| Expected text file in acquired image | **Demonstrated** | Figure 9 |
| Additional JPG/PDF validity in acquired image | **Not demonstrated** | `touch` creates empty placeholders; image listing does not confirm these files |
| Repeatable evidence notes and screenshots | **Partial** | Ten screenshots provided; acquisition log and complete device details still needed |

## 5. Integrity discrepancy and corrective action

**Observed result:** The MD5 values for the source `test_usb.img` and destination `.dd` differ; their SHA-256 values also differ (Figure 7). This is an integrity failure, not a successful verification.

**Potential causes to investigate:** the source image may have remained mounted and writable while acquisition or hashing occurred; source content may have changed between operations; or the commands may have referenced different versions of the file. These are hypotheses, not proven causes.

**Safe repeat procedure for the file-backed test image** (only after confirming all mount points and paths):

```bash
# Inspect mounts and source/destination metadata first
findmnt | grep -E 'myusb|test_usb|/tmp/check' || true
ls -lh -- test_usb.img CIPB102_Lab4_Abdulmalik_Isah_Gaya_USB.dd

# Unmount any mounted source/destination image BEFORE hashing or copying.
# Example only if /tmp/myusb is confirmed to be the relevant mount:
sudo umount /tmp/myusb

# Hash the stable source image
md5sum test_usb.img
sha256sum test_usb.img

# Acquire a new copy; use a NEW filename to preserve prior evidence
sudo dcfldd if=test_usb.img of=CIPB102_Lab4_Abdulmalik_Isah_Gaya_USB_RETAKE.dd bs=512 conv=noerror,sync status=progress
sync

# Verify the new copy against the stable source
md5sum test_usb.img CIPB102_Lab4_Abdulmalik_Isah_Gaya_USB_RETAKE.dd
sha256sum test_usb.img CIPB102_Lab4_Abdulmalik_Isah_Gaya_USB_RETAKE.dd
```

For a **real USB** acquisition, first identify the approved removable device with `lsblk -o NAME,SIZE,MODEL,SERIAL,TRAN,MOUNTPOINTS`, record the exact device path, and confirm the source is unmounted. Never use `/dev/sda` or `/dev/sdX` without independent device identification. Save the destination on a separate disk with sufficient free space. Prefer a hardware write blocker where available. Avoid writing to or formatting the evidence device during acquisition.

## 6. Risks and controls

- **Wrong-device selection:** `dd` and `dcfldd` can overwrite a disk if `of=` points to the wrong device. Verify `if=` and `of=` independently before execution.
- **Source modification:** writable mounts or automatic system access can alter source bytes and invalidate hash comparisons. Unmount and stabilize the source before acquisition.
- **Read errors and padding:** `conv=noerror,sync` can continue after read failures and insert padding; log all errors and do not represent a damaged acquisition as an exact copy.
- **Hash interpretation:** MD5 is useful for lab comparisons, but SHA-256 provides stronger collision resistance. Both must match source-to-image for this assignment.
- **File presence versus fidelity:** finding the expected text file in an image confirms accessibility, not bit-for-bit equality.

## 7. Final conclusion

The screenshots demonstrate a meaningful practical workflow: evidence-file preparation, FAT image setup, `dcfldd` copying, dual-algorithm hashing, and read-only examination of the acquired image. However, the **source and destination hashes do not match**, and the acquisition was performed from a virtual image rather than a verified physical USB. Accordingly, the work is **partially complete** against the instructor's USB acquisition objectives. A controlled repeat acquisition with matching hashes and documented USB identification is necessary to claim full compliance.

## 8. References

1. Instructor-provided CIP-B102 Lab 4 practical briefing (Parts A-E).
2. `Ch8_USB_Image_Acquisition.pptx`, supplied instructional slides covering disk imaging, FTK Imager, Linux `dd` and hash comparison.
3. `lab2F.docx`, submitted screenshots, reproduced unchanged as image assets in this report.
