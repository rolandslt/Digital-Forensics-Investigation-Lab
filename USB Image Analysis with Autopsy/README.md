<img src="https://github.com/rolandslt/logo/raw/refs/heads/main/logo.png"
     width="100"
     height="100"
     style="border-radius: 50%; object-fit: cover;"
     alt="SLtsec Logo">

# 🧪 USB Image Analysis with Autopsy

*Digital Forensics and Incident Response (DFIR) Lab*

---

## 📖 Overview

This lab introduces the practical process of conducting a basic digital forensic investigation using `Autopsy`. The investigation focuses on examining a supplied USB forensic image, identifying potentially relevant files, examining deleted content, preserving evidence integrity, and generating a forensic report.

The exercise follows a structured forensic workflow, beginning with the preparation and verification of the forensic image and ending with the documentation of findings.

This lab focuses on **digital forensics**, particularly the examination of removable storage devices.

The main technologies and concepts include:

- **Autopsy:** An open-source digital forensics platform used to examine forensic disk images and investigate digital evidence.
- **Forensic disk imaging:** Creating and examining a bit-for-bit copy of a storage device rather than directly investigating the original device.
- **Hash verification:** Using cryptographic hash functions to check whether evidence has changed.
- **File-system analysis:** Examining files, folders, file-system structures, and metadata.
- **Deleted-file analysis:** Identifying deleted files and determining whether their contents can be recovered.
- **Evidence tagging and reporting:** Marking relevant artifacts and documenting findings in a forensic report.

---

## 🎯 Learning Objectives

1. Create and configure a forensic investigation case in Autopsy.
2. Prepare a supplied USB forensic image and calculate its MD5 and SHA-256 hashes.
3. Add a forensic disk image as a data source in Autopsy.
4. Navigate the file-system view and examine available files.
5. Identify deleted files and understand the limitations of file recovery.
6. Tag relevant artifacts and extract copies for further examination.
7. Generate an HTML forensic report containing investigation details and selected evidence.
8. Relate the examination results to an investigative question while distinguishing observations from inferences.

---

## 🖥️ Relevance & Context

Digital forensics is an important area of cybersecurity and incident response. It provides a structured way to collect, preserve, examine, and report digital evidence.

USB devices can contain important evidence, including documents, deleted files, file-system metadata, and other information that may help explain an incident.

This lab introduces the practical responsibilities involved in examining such evidence while maintaining its integrity.

### Why is it important to Digital Forensics Investigators and Security Analysts?

1. **Evidence preservation:** Investigators must protect digital evidence from accidental modification and maintain its integrity throughout an investigation.
2. **Incident investigation:** Examining removable storage devices can help identify files and artifacts relevant to security incidents.
3. **Evidence analysis:** Investigators need to understand file systems, deleted files, metadata, and the limitations of recovery.
4. **Professional reporting:** Findings must be documented clearly so that another investigator can understand and review the examination.

---

## Prerequisites

Before starting this lab, the learner should have a basic understanding of:

1. Windows operating system navigation and file management.
2. Basic command-line operations using Windows Command Prompt or PowerShell.
3. File systems, files, folders, and removable storage devices.
4. Basic digital forensic concepts, including evidence preservation and forensic imaging.
5. Cryptographic hashes and their purpose in verifying file integrity.

---

## Key Terms and Definitions

**Digital Forensics** : The process of identifying, preserving, examining, analyzing, and reporting digital evidence.

**Forensic Image** : A bit-for-bit copy of a storage device or digital media used for forensic examination.

**Autopsy** : An open-source digital forensics platform used to examine disk images and investigate digital evidence.

**MD5** : A cryptographic hash function that produces a 128-bit hash value. It can be used to compare files, although it is no longer considered collision-resistant.

**SHA-256** : A cryptographic hash function that produces a 256-bit hash value. It is commonly used to verify the integrity of digital evidence.

**Hash Verification** : The process of calculating and comparing hash values to determine whether data has changed.

**Deleted File** : A file that has been marked as deleted by the file system. Its contents may remain recoverable if the underlying data has not been overwritten.

**File-System Analysis** : The examination of the structure and contents of a file system, including files, directories, metadata, and deleted entries.

**Evidence Tagging** : The process of marking files or artifacts of interest during an investigation so they can be reviewed and included in a report.

**Chain of Custody** : A documented record of who handled evidence, when it was handled, and what actions were performed on it.

**Observation** : A fact directly identified during an examination, such as the presence of a particular file in a forensic image.

**Inference** : An interpretation or conclusion drawn from observations. An inference should not be presented as a directly observed fact.

---

## Unit Lab: USB Image Analysis with Autopsy

### Required Materials (Tools and Resources)

| Material | Purpose |
|---|---|
| Windows computer | Host operating system for the investigation |
| Autopsy | Forensic examination and analysis |
| USB forensic image (`usb_fat_carving.001`) | Evidence source to examine |
| `120M.7z` archive | Archive containing the supplied forensic image |
| Windows Command Prompt | Calculating MD5 and SHA-256 hashes |
| Sufficient storage space | Storing the forensic image, case files, and exported reports |

---

## Pre-Lab Warm-Up (Preparing the Tools and Evidence)

## Obtain the forensic image

The investigation used the [`120M.7z`](/Digital-Forensics-Investigation-Lab/USB%20Image%20Analysis%20with%20Autopsy/files) archive provided through the chapter's companion repository. After extraction, the archive contained the USB forensic image named 
```usb_fat_carving.001.```

The extracted image was identified as the actual evidence source for the investigation. This distinction is important because the archive is only the compressed package used to distribute the image, whereas usb_fat_carving.001 contains the disk data that was examined in Autopsy.

**Technical Observation**

The preparation process established the forensic image as a separate evidence file before analysis. Working with the extracted image allowed the examination to focus on the contents of the USB storage image rather than the compressed archive.

📸 **Screenshot**

![``](./screenshots/120M_1.png) 

![``](./screenshots/hash_value_original.png)


## Calculate the forensic image hashes

Before examining the image, calculate its MD5 and SHA-256 hash values.

Open Command Prompt in the directory containing the forensic image.

Calculate the MD5 hash:

```cmd
certutil -hashfile usb_fat_carving.001 MD5
```

Calculate the SHA-256 hash:

```cmd
certutil -hashfile usb_fat_carving.001 SHA256
```

Record both hash values in the investigation notes.

These values provide a baseline that can be used to verify the integrity of the forensic image. They should be retained alongside the case information.

**Important:** Hash verification helps identify changes to the image. It does not, by itself, prove where the image came from or establish its authenticity.

**Technical Observation**

Hash calculation provides a digital fingerprint of the forensic image. The resulting values can be compared with subsequently calculated hashes to identify whether the image has changed.

MD5 produces a 128-bit hash, while SHA-256 produces a 256-bit hash. SHA-256 provides stronger collision resistance and is more suitable for modern integrity verification. Recording both values also follows the verification procedure specified in the chapter.

📸 **Screenshot**

![``](./screenshots/hash_value.png)

---

## Lab 🧪

## Step 1: Create a new Autopsy case

Launch Autopsy and create a new case.

Provide the required case information, including:

- Case name
- Case number, if required
- Examiner name
- Base directory for storing case files

A new forensic investigation case was created in Autopsy for the USB image examination. The case configuration included the investigation information and the location used to store the case data.

The newly created case provided the workspace in which the forensic image, examination results, and generated reports are organized.

**Technical Observation**

Autopsy uses cases to maintain the organization of forensic investigations. Case information provides context for the examination, while the case directory stores associated investigation data. This separates the examination environment from the original evidence source and helps maintain an organized record of the work performed.

📸 **Screenshot**
![``](./screenshots/01.png)

![``](./screenshots/02.png)

## Add the USB forensic image as a data source

The extracted usb_fat_carving.001 file was successfully loaded into the Autopsy case as a data source using the Disk Image or VM File option.

The image was selected from its extracted location and added to the investigation. The data-source configuration included the image path and the relevant examination settings, such as the time zone and sector size where applicable.

**Technical Observation**

The USB image was recognized and used as the data source for the forensic examination. In digital forensics, a data source represents the storage image or other digital evidence from which Autopsy obtains information for analysis.

Adding the image allowed Autopsy to examine its underlying file-system structures and make the available files and artifacts accessible through the case interface. The forensic image therefore served as the basis for the subsequent investigation.

📸 **Screenshot**
![``](./screenshots/03.png)

![``](./screenshots/04.png)


## Examine the file system

The examination involved reviewing the USB image's file system in Autopsy to locate one allocated artifact and one deleted or unallocated artifact. Image files in JPG format were considered for examination and documentation.
These entries were distinguishable from other file entries through the `red X` indicator displayed in the interface.

**Technical Observation**

During the examination, Autopsy displayed different allocation statuses through the Flag Dir (directory entry) and Flag Meta (metadata) indicators.

Three combinations were observed:
1. Allocated / Allocated: Both the directory entry and metadata were marked as allocated, indicating that the file system currently records both structures as allocated.
2. Unallocated / Unallocated: Both the directory entry and metadata were marked as unallocated, indicating that both structures are available for reuse. This is consistent with a deleted-file entry.
3. Unallocated / Allocated: The directory entry was marked as unallocated, while its metadata remained allocated. This indicates that the directory entry and metadata have different allocation statuses. The metadata may have been retained or reused, so the original file association must be verified.
Limitation

Allocation flags alone do not establish whether a file's original content is intact or recoverable. In particular, an unallocated directory entry with allocated metadata does not automatically prove that the original file has been deleted and recovered. Further examination of the file information and content is necessary before drawing that conclusion.

📸 **Screenshot**
![``](./screenshots/05.png)

![``](./screenshots/04.0.png)


## Evidence Identification  

 Two JPG images were selected for further examination and extraction from the forensic image. The selected artifacts included `f0070732.jpg` and `image1.jpg`, identified as unallocated in both its directory entry and metadata, and image1.JPG, identified as allocated in both.

**Technical Observation**

The examination confirmed that Autopsy could display the contents of both selected images within its interface. This allowed their contents to be inspected before extraction.

The two images were selected for extraction as working copies, while the original forensic image remained the evidence source.

Autopsy's image viewer made it possible to preview JPG image contents directly within the application. This demonstrated that file contents could remain accessible for examination even when a file was marked as unallocated. However, viewing an image within Autopsy does not, by itself, establish that the file has been recovered or extracted from the forensic image.

📸 **Screenshot 6: Identifying deleted files**
![``](./screenshots/06.png)

![``](./screenshots/07.png)

![``](./screenshots/08.png)

![``](./screenshots/09.png)

## Tagging  and Extraction of Relevant Evidence

After identifying the two selected JPG images, a tag named `Recovery img` was created in Autopsy and applied to both artifacts. The tag provided a way to organize and identify the selected images within the forensic case.

Both images were then exported from the forensic image. Following extraction, the exported files were visible and their contents could be viewed outside the original examination interface.

Technical Observation

The extraction process successfully produced two accessible image files:
- Allocated image: `90-image1` — exported and available for viewing.This image originated from the allocated  artifact identified as image1.jpeg
- Deleted image: `503-F0070732`— exported and available for viewing. This image originated from the deleted artifact identified as F0070732.JPG.
An important observation was that the exported filename of the deleted image differed from its original filename in the forensic image. The extracted file was therefore identified by its exported name, while its original name was retained in the examination notes for traceability.

The successful extraction demonstrated that the contents of both selected images remained accessible for recovery and further examination. The exported images were treated as working copies, separate from the original forensic image.

**Evidence distinction:** After extraction, the filenames of the two images changed, but their visual contents remained unchanged. The exported images displayed the same content as the original images viewed in Autopsy, confirming that the filename change did not affect the image content.

📸 **Screenshot**

![``](./screenshots/10.png)

![``](./screenshots/11.png)

![``](./screenshots/12.png)

![``](./screenshots/13.png)

![``](./screenshots/14.png)

![``](./screenshots/15.png)

![``](./screenshots/16.png)


## Forensic Report Generation
An HTML forensic report was generated directly in Autopsy after completing the examination, tagging, and extraction activities. The report included investigation information, a summary of the forensic image used as the data source, and the selected tagged artifacts.

The generated report was opened in a web browser and reviewed. It displayed the two selected JPG images, including their names and visual contents, providing supporting evidence of the examination and recovery activities.

**Technical Observation**

The generated HTML report consolidated the examination results into a structured document. It included the source information of the forensic image and displayed the two selected image artifacts as part of the investigation results.

Both recovered images were visible in the report, providing evidence that their contents were accessible after extraction.

An additional observation was that the filenames displayed in the HTML report remained consistent with the names recorded for the artifacts in Autopsy. These differed from the original filenames initially identified in the file system and from the names assigned to the exported copies.

The visual contents of the images remained unchanged despite the filename differences.

The HTML report therefore provided a consolidated record of the investigation, including the data source, selected artifacts, and visual evidence of the recovered images.

📸 **Screenshot**
![``](./screenshots/17.png)

![``](./screenshots/18.png)

![``](./screenshots/19.png)

![``](./screenshots/20.png)

![``](./screenshots/21.png)

![``](./screenshots/22.png)

![``](./screenshots/24.png)

![``](./screenshots/23.png)

## Review the investigation results

The completed investigation demonstrated how Autopsy can be used to examine a forensic image, identify files with different allocation statuses, and recover selected image files for further examination.

During the exercise, two JPG images were selected: one allocated image and one deleted image. Their allocation statuses were examined through the directory entry and metadata flags. Both images were tagged, extracted, and included in an HTML forensic report generated by Autopsy.

**Technical Observation and Conclusion**

The examination demonstrated that deleting a file does not necessarily mean that its underlying data has been permanently erased. Even when a file is no longer visible through normal browsing of the original storage device, some of its data may remain available within a forensic image and can potentially be recovered using forensic tools such as Autopsy.

In this exercise, the deleted JPG image was successfully extracted and viewed alongside the allocated image. Although the exported filename changed, the visual content remained the same as the original image examined in Autopsy.

However, recovering a deleted file does not automatically reveal who deleted it or why the deletion occurred. Such conclusions require additional supporting evidence.

The possibility of recovery also depends on the condition of the storage space. If the original file data has been overwritten, recovery may become difficult or impossible, depending on how much data remains.

Overall, this exercise provided practical experience in distinguishing allocated and unallocated artifacts, examining file-system allocation indicators, tagging relevant evidence, extracting selected images, and generating an HTML forensic report. It demonstrated the importance of forensic imaging in recovering and examining data that may no longer be accessible through normal file-system browsing.

---

## Investigation Documentation

The investigation should retain the following information:

| Information | Description |
|---|---|
| Evidence source | `usb_fat_carving.001` |
| MD5 hash | ba4a1d0ba49f4a6667b00a3b3e85e604|
| SHA-256 hash | 9bfe4b5634ade30764f0e581a4686930f7fab0472378595b789b0cdb248c91d9 |
| Forensic tool | Autopsy |
| Case information | Case name: `Pratical Book Case 1` ; Case number:`120M__1`; Examiner: `Roland lulando` |
| Relevant artifacts | `image1.JPEG` (allocated) and `F0070732.JPG` (unallocated/deleted) |
| Extracted evidence | [`Screenshots`](./screenshots/) |
| Investigation report | HTML forensic report generated directly in Autopsy |


---

## Resources / Important Links

- [Autopsy Digital Forensics Platform](https://www.autopsy.com/)
- [Autopsy User Documentation](https://sleuthkit.org/autopsy/docs/user-docs/)
- [The Sleuth Kit](https://www.sleuthkit.org/)

## Dataset attribution

Dataset source: Frank Xu, Digital Forensics Lab.
Repository: https://github.com/frankwxu/digital-forensics-lab
Licence: Apache License 2.0.


---
