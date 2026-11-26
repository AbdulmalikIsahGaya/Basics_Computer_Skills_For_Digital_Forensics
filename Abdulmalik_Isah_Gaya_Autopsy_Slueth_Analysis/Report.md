# Advanced Web Application Security Labs
## CIP-B101 Basic Computer Skills For Digital Forensics
### Lab 1A: Digital Forensics Fundamentals

**Student:** Abdulmalik Isah Gaya  
**Matric No:** C11/26/FCDF/17171  
**VM Hostname:** Kali  
**Date:** November 26, 2026

---

# Digital Forensics Analysis Report

## Objective
Analyze the disk image `Ch01InChap01.dd` using Autopsy and The Sleuth Kit (TSK) to identify files, recover deleted data, verify integrity, and demonstrate forensic examination techniques.

## Evidence Acquisition and Initial Examination

### Autopsy Analysis
[Screenshot 1 - Autopsy Interface]

**Report:**
The forensic image `Ch01InChap01.dd` was successfully loaded into Autopsy. The image was recognized as a RAW disk image, confirming that it could be processed for forensic examination.

### Hash Verification
[Screenshot 2 - MD5 Verification]

**Report:**
A dedicated working directory named `usb` was created. The image file attributes were verified using Linux commands, and an MD5 hash was generated using `md5sum` to ensure integrity throughout the investigation process.

### Filesystem Analysis
[Screenshot 3 - img_stat and fsstat Output]

**Report:**
The examination revealed that the image uses the FAT12 file system with a sector size of 512 bytes. Filesystem metadata including volume label information and allocation structure was successfully identified.

### File Enumeration and Deleted File Discovery
[Screenshot 4 - fls Output]

**Report:**
The `fls` command was executed to enumerate files stored in the disk image. Both active and deleted files were identified. Deleted files were marked with an asterisk (*) indicating deleted status.

### Recovering Deleted File Content
[Screenshot 5 - icat Output]

**Report:**
The deleted file `letter1.txt` (inode 15) was recovered using the `icat` command. The recovered content contained communication details between George and Earl, demonstrating successful file recovery.

### Metadata Analysis
[Screenshot 6 - istat Output]

**Report:**
The `istat` command was used to obtain metadata associated with the deleted file. The output provided timestamps, file attributes, allocation status, and sector locations.

### Sector-Level Recovery
[Screenshot 7 - blkcat and blkls Output]

**Report:**
Data was recovered directly from allocated sectors using `blkcat` and validated with `blkls`. The recovered information matched the contents extracted earlier, confirming data consistency.

### Hexadecimal Examination
[Screenshot 8 - blkcat with xxd]

**Report:**
A hexadecimal analysis was performed using `xxd`. The output confirmed the presence of readable ASCII text within the allocated data sectors and validated the integrity of the recovered content.

### Analysis of INCOME.XLS
[Screenshot 9 - istat INCOME.XLS]

**Report:**
Metadata examination of `INCOME.XLS` identified sector allocation ranges and confirmed that the file remained recoverable from the image.

## Assignment Part 1

### Question 1: Number of Deleted Files

**Finding:**
There are **four (4) deleted files** present in the disk image:
- Billing Letter.doc
- confirmation.txt
- letter1.txt
- Regrets.doc

**Evidence:**
[Screenshot 10 - Deleted Files Evidence]

### Question 2: Recover INCOME.XLS

#### Using fls
[Screenshot 11 - fls Recovery Process]

**Report:**
The inode value associated with `INCOME.XLS` was identified using the `fls` command.

#### Using icat
[Screenshot 12 - icat Recovery Process]

**Report:**
The file was exported directly from the image using `icat Ch01InChap01.dd 13 > INCOME.xls`.

#### Using blkcat
[Screenshot 13 - blkcat Recovery]

**Report:**
Sector-based extraction techniques were used to validate file recovery and demonstrate alternate retrieval methods.

#### Verification of Recovered Files
[Screenshot 14 - MD5 Verification]

**Report:**
MD5 hashes were generated for all recovered copies. Matching hash values verified that the recovery methods produced identical file contents.

## Assignment Part 2

### New Command: sigfind

**Command:**
```bash
sigfind -b 512 ffd8ffe0 Ch01InChap01.dd
```

**Purpose:**
Searches a disk image for a specific file signature even when the original filename has been deleted.

**Inputs:**
- sigfind
- -b 512
- ffd8ffe0
- Ch01InChap01.dd

**Outputs:**
The command returns block locations where the specified file signature is detected.

### Command Explanation

| Component | Description |
|-----------|-------------|
| sigfind | Searches for file signatures in disk images |
| -b 512 | Specifies block size of 512 bytes |
| ffd8ffe0 | JPEG file header signature |
| Ch01InChap01.dd | Target disk image |

**Evidence:**
[Screenshot 15 - sigfind Output]

## Conclusion

The forensic investigation successfully demonstrated image verification, filesystem identification, deleted file discovery, metadata examination, file recovery, hash validation, sector analysis, and signature-based searching. Multiple TSK utilities including `fls`, `icat`, `istat`, `blkcat`, and `sigfind` were used to validate forensic findings and recover evidence from the disk image.

