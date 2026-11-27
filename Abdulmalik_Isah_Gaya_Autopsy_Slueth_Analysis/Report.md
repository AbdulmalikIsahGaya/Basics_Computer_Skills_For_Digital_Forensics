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
<img width="463" height="178" alt="Capture" src="https://github.com/user-attachments/assets/70af535f-a98c-4177-a15a-f8629eaa5e34" />


**Report:**
The forensic image `Ch01InChap01.dd` was successfully loaded into Autopsy. The image was recognized as a RAW disk image, confirming that it could be processed for forensic examination.

### Hash Verification
<img width="402" height="154" alt="confirmation_of_3" src="https://github.com/user-attachments/assets/8211de97-5693-41b8-9dbd-a1c9e522da2a" />


**Report:**
A dedicated working directory named `usb` was created. The image file attributes were verified using Linux commands, and an MD5 hash was generated using `md5sum` to ensure integrity throughout the investigation process.

### Filesystem Analysis
<img width="365" height="371" alt="file_status" src="https://github.com/user-attachments/assets/a188135f-70d3-4409-a962-233d058fd2e0" />


**Report:**
The examination revealed that the image uses the FAT12 file system with a sector size of 512 bytes. Filesystem metadata including volume label information and allocation structure was successfully identified.

### File Enumeration and Deleted File Discovery
<img width="264" height="245" alt="allocated_and_deleted _iles" src="https://github.com/user-attachments/assets/0db4ff1b-3837-4d27-b496-99ab416db52d" />


**Report:**
The `fls` command was executed to enumerate files stored in the disk image. Both active and deleted files were identified. Deleted files were marked with an asterisk (*) indicating deleted status.

### Recovering Deleted File Content
<img width="266" height="162" alt="fls" src="https://github.com/user-attachments/assets/348b0b8e-abb2-4455-a153-9f3a6e023e4a" />


**Report:**
The deleted file `letter1.txt` (inode 15) was recovered using the `icat` command. The recovered content contained communication details between George and Earl, demonstrating successful file recovery.

### Metadata Analysis
<img width="299" height="234" alt="file_with_multiple_sec" src="https://github.com/user-attachments/assets/f4796b04-6ba5-4cbc-b52f-831bf66a0b89" />


**Report:**
The `istat` command was used to obtain metadata associated with the deleted file. The output provided timestamps, file attributes, allocation status, and sector locations.

### Sector-Level Recovery
<img width="437" height="196" alt="extract_allocated_space" src="https://github.com/user-attachments/assets/fa049a83-ae1a-48fc-81df-c30934896241" />


**Report:**
Data was recovered directly from allocated sectors using `blkcat` and validated with `blkls`. The recovered information matched the contents extracted earlier, confirming data consistency.

### Hexadecimal Examination
<img width="494" height="347" alt="xtract_con_in_hex" src="https://github.com/user-attachments/assets/ed598768-c7a4-4aa0-b6ed-f44cbf687b76" />


**Report:**
A hexadecimal analysis was performed using `xxd`. The output confirmed the presence of readable ASCII text within the allocated data sectors and validated the integrity of the recovered content.

### Analysis of INCOME.XLS
<img width="299" height="234" alt="file_with_multiple_sec" src="https://github.com/user-attachments/assets/f8daee24-818d-446b-97f7-bfadc0b5663e" />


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
<img width="267" height="77" alt="del_file" src="https://github.com/user-attachments/assets/9d1668d3-a35e-486a-86a4-7fc93b3e2604" />


### Question 2: Recover INCOME.XLS

#### Using fls
<img width="266" height="162" alt="fls" src="https://github.com/user-attachments/assets/307d7bed-95ea-47c6-baa7-674cda160db5" />


**Report:**
The inode value associated with `INCOME.XLS` was identified using the `fls` command.

#### Using icat
<img width="357" height="93" alt="icat" src="https://github.com/user-attachments/assets/50bd9223-d0cb-4cf6-9793-e7d8f94fb29f" />


**Report:**
The file was exported directly from the image using `icat Ch01InChap01.dd 13 > INCOME.xls`.

#### Using blkcat
<img width="444" height="99" alt="blkcat" src="https://github.com/user-attachments/assets/47f6c944-96d4-4f85-b7e6-cbd3fb301be1" />
]

**Report:**
Sector-based extraction techniques were used to validate file recovery and demonstrate alternate retrieval methods.

#### Verification of Recovered Files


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

