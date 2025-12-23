# Storage IC / ROM Programming – Comprehensive Notes

> Practical reference notes for **eMMC, UFS, EasyJTAG Plus, UFI, MIPI Tester, and F64 Programmer**  
> Intended for **mobile repair technicians, trainers, and advanced learners**

---

## 1. Storage IC Basics

### 1.1 Terminology
- **eMMC** – Embedded MultiMedia Card (Only Memory)
- **eMCP** – Embedded Multi Chip Package (Memory + RAM)
- **UFS** – Universal Flash Storage (High-speed memory)
- **uMCP** – Universal Multi Chip Package (High-speed memory + RAM)

---

## 2. eMMC Architecture and Fundamentals

### 2.1 eMMC Firmware
eMMC firmware contains internal configuration details such as:
- eMMC Name
- CID
- CSD Revision
- eMMC Version
- SLC / MLC Registers
- Health information
- Partition details

### 2.2 RPMB (Replay Protected Memory Block)
- CPU communicates with eMMC using **RPMB key**
- RPMB mismatch can cause **Qualcomm-based devices to become dead**
- RPMB pairing is unique between CPU and Storage IC

---

## 3. eMMC Parameters

When an eMMC is detected, the following information is read:
- eMMC Name
- CID Number
- eMMC Version
- CSD Revision
- ROM1 / ROM2 / ROM3 sizes
- Firmware Version

**CID contains:**
1. Manufacturer
2. Chip name
3. Manufacturing month & year
4. Serial number

---

## 4. Dump Files

### 4.1 Dump / Raw Dump
- **Dump File**: Minimum files required to power on an eMMC
- **Raw Dump**: Full firmware + partitions (large size)

Includes:
- ROM1 (User Area)
- ROM2 (Boot1)
- ROM3 (Boot2)
- RPMB
- EXTCSD

---

## 5. Partitions

- Partitions are storage spaces inside eMMC
- Partition sizes are stored inside **EXTCSD**
- EXTCSD is automatically backed up during raw dump

---

## 6. Security & Critical Partitions

### 6.1 Security Files
- Network-related files
- Must be written from old eMMC or downloaded if missing
- Critical security files must be taken from a working set

### 6.2 Critical Partitions
- Mandatory partitions during eMMC replacement
- Especially important in OPPO devices

### 6.3 Very Critical Partitions
- Must be backed up from the original IC
- Example: Motorola CID-related partitions

---

## 7. eMMC Programming

### 7.1 Programming Methods
- **Socket Method** (Remove IC)
- **ISP Method** (Without removing IC)

### 7.2 Required Connections
- DATA
- CLK
- CMD
- VCCQ = 1.8V
- VCC = 2.8V
- GND

---

## 8. UFS Programming Connections

- REF_CLK
- RST_N
- TX0P / TX0N
- RX0P / RX0N
- VCC = 3.3V
- VCCQ = 1.2V
- VCCQ2 = 1.8V
- GND

---

## 9. When eMMC / UFS Programming is Required

1. OS corruption
2. IC replacement
3. Bad health fixing
4. RPMB cleaning
5. Re-partitioning
6. Lock reset
7. Software-level repair

---

## 10. eMMC Partitions Overview

| ROM | Description | Purpose |
|----|------------|--------|
| ROM1 | User Area | Main firmware |
| ROM2 | Boot1 | Bootloader |
| ROM3 | Boot2 | Secondary boot |
| RPMB | Secure Area | CPU pairing |

---

## 11. eMMC Bus Protocols

- **SDR**: 1 bit per clock
- **DDR**: 2 bits per clock
- Higher clock → higher speed
- CPU can disable clock during busy state

### Bus Resistance Values
- CMD: 10KΩ – 15KΩ
- CLK: 20Ω – 27Ω
- DAT0: 51KΩ

---

## 12. Faulty eMMC Identification

### 12.1 Fully Dead
- CMD Timeout Error
- OCR Ready Timeout
- Password Locked

### 12.2 Half Dead Indicators
- Invalid serial numbers
- Extremely small ROM1 size
- FF / 00 values in CID

**Samsung Recovery Option Available (No Guarantee)**

---

## 13. ISP Default Settings

| Mode | Voltage | Frequency |
|----|-------|---------|
| ISP | 1.8V | 18 MHz |
| Socket | 2.8V | 21 MHz |

---

## 14. Tools & Hardware

- EasyJTAG Plus
- EasyJTAG Plus 2
- EasyJTAG Classic
- UFI
- MIPI Tester
- F64 Programmer
- ISP Jigs (eMMC / UFS)

---

## 15. EasyJTAG Plus – Overview

**Software Suite:**
1. EasyJTAG Plus – eMMC
2. EasyJTAG Plus 2 – UFS
3. EasyJTAG Classic – JTAG
4. Z3X eMMC Manager
5. SPI Flasher

---

## 16. eMMC Health & SMART Report

### SMART Report
- Indicates device lifetime usage

**PRE EOL Values**
- `0x01` – Normal
- `0x02` – Warning
- `0x03` – Urgent (Not recommended)
- `0x04+` – Replace IC

---

## 17. Samsung eMMC Health Fixing

### Easy Mode
- Restore default firmware
- RPMB counter resets

### Advanced Mode
- Read original firmware
- Write back same firmware

---

## 18. Non-Samsung eMMC Health Fixing

- OTP based (one-time only)
- Re-partition using GP areas
- RPMB mapped to GP1

---

## 19. RPMB Cleaning Rules

- Mandatory for **Qualcomm, Xiaomi, Exynos**
- Optional for **MediaTek**
- Only **Samsung eMMC** supports RPMB cleaning

---

## 20. eMMC Replacement Workflow

1. Backup dump + critical
2. Clean RPMB (if required)
3. Write dump
4. Write critical & security
5. Full flash
6. IMEI / QCN restore

---

## 21. UFS Fundamentals

### UFS Configuration File
Equivalent of eMMC EXTCSD

Contains:
- Descriptors
- Attributes
- Flags
- LUN structure

### OTP vs NON-OTP
- OTP → Requires unlock
- NON-OTP → Direct write supported

---

## 22. UFS LUN Structure

| LUN | Description |
|----|-----------|
| LUN0 | User Area |
| LUN1 | Boot A |
| LUN2 | Boot B |
| LUN3 | Extra |
| LUN4 | RPMB |

---

## 23. KG Lock / Unlock (UFS)

**General Procedure**
1. Unlock chip config
2. Backup config
3. Erase
4. Write KG OFF config
5. Full flash

---

## 24. UFS Error Codes (Common)

| Code | Meaning |
|----|--------|
| -51 | Wrong IC / socket |
| -54 | Wrong adaptor |
| -56 / -58 | RX/TX issue |
| -60 | IC not responding |
| -108 | Bad connection |
| -112 | Dead UFS |

---

## 25. MIPI Tester

- High-speed read/write (up to 160 MB/s)
- Best for large dumps
- Supports factory flashing (XML, TAR, SCATTER, OFP)

---

## 26. UFI – Universal Flashing Interface

- Dump backup
- Firmware update
- RPMB cleaning
- Lock reset
- Partition repair

---

## 27. F64 Programmer (UFS)

- Auto backup of:
  - Security
  - Provision XML
  - Chip config
- Supports provisioning using:
  - PIT
  - XML
  - CSC
  - Scatter

---

## 28. Final Notes

- Always backup **dump + security + critical** before any erase
- RPMB cleaning = full erase
- Health fixing ≠ permanent repair
- Samsung ICs offer maximum recovery options

---

**Author:**  
Anees Kokadan  
(Storage IC Trainer & Embedded Systems Specialist)
