# 07 - Memory Forensics | 内存取证与数字取证

内存取证、数字取证、计算机取证及事件响应研究资料库。

本分类主要研究操作系统运行时内存结构、内存镜像采集、进程分析、恶意代码检测、内核对象分析及数字证据提取。

## Research Areas

### 1. Memory Forensics Fundamentals

- RAM Architecture
- Physical Memory
- Virtual Memory
- Memory Paging
- Kernel Memory
- Process Memory
- Thread Analysis
- Memory Dump Analysis

### 2. Windows Memory Forensics

- Windows Process Analysis
- Thread Analysis
- DLL & Module Analysis
- Kernel Objects
- Handle Tables
- Windows Memory Management
- Registry Artifacts
- Network Connections
- Process Injection Detection

### 3. Linux Memory Forensics

- Linux Kernel Memory
- Process & Thread Analysis
- Kernel Modules
- Linux Memory Structures
- Virtual Memory Management
- Network Connection Analysis
- Linux Memory Acquisition

### 4. Malware Memory Analysis

- Fileless Malware
- Process Injection
- Memory-Resident Malware
- DLL Injection Detection
- Suspicious Process Analysis
- Rootkit Detection
- Memory Signature Analysis
- YARA Rules

### 5. Digital Forensics & Incident Response

- Digital Evidence Collection
- Incident Response
- Endpoint Forensics
- Timeline Analysis
- Artifact Analysis
- Evidence Preservation
- File System Forensics
- Network Forensics
- Forensic Reporting

## Recommended Repositories

| Project | Description |
|---|---|
| [Volatility 3](https://github.com/volatilityfoundation/volatility3) | 内存取证分析框架 |
| [MemProcFS](https://github.com/ufrisk/MemProcFS) | 将物理内存映射为文件系统进行分析 |
| [WinPmem](https://github.com/Velocidex/WinPmem) | Windows 内存采集工具 |
| [Linpmem](https://github.com/Velocidex/Linpmem) | Linux 内存采集工具 |
| [Velociraptor](https://github.com/Velocidex/velociraptor) | 数字取证与事件响应平台 |
| [Volatility 3 Test Data](https://github.com/volatilityfoundation/volatility3-test-data) | Volatility 测试数据 |

## Recommended Tools

### Memory Acquisition

- WinPmem
- Linpmem
- MemProcFS
- Authorized Memory Capture Tools

### Memory Analysis

- Volatility 3
- MemProcFS
- YARA
- Ghidra
- IDA Pro
- Strings
- Hex Editors

### Digital Forensics

- Velociraptor
- Autopsy
- The Sleuth Kit
- Wireshark
- Plaso
- Timesketch

## Learning Objectives

1. Understand computer memory architecture.
2. Understand virtual memory and physical memory.
3. Learn Windows and Linux memory structures.
4. Learn memory image acquisition.
5. Master Volatility 3 fundamentals.
6. Understand process, thread and module analysis.
7. Identify suspicious memory artifacts.
8. Learn malware memory analysis.
9. Understand digital evidence preservation.
10. Write professional forensic investigation reports.

## Practical Research Projects

- Windows RAM 镜像采集实验
- Linux 内存镜像采集实验
- Volatility 3 基础分析
- Windows 进程与线程分析
- DLL 和模块加载分析
- 内存网络连接分析
- 内核模块分析
- 可疑进程调查
- YARA 内存特征检测
- 恶意软件内存痕迹分析
- 数字取证报告编写

## Recommended Learning Roadmap

### Stage 1 - Computer Memory Fundamentals

理解 RAM、虚拟内存、物理内存、分页与进程内存空间。

### Stage 2 - Operating System Internals

学习 Windows 和 Linux 的进程、线程、内核及内存管理。

### Stage 3 - Memory Acquisition

学习 Windows 和 Linux 内存镜像采集、完整性校验与证据保存。

### Stage 4 - Memory Analysis

使用 Volatility 3 和 MemProcFS 分析内存镜像。

### Stage 5 - Malware Forensics

研究进程注入、异常模块、内存驻留代码及可疑行为。

### Stage 6 - Independent Research

独立完成内存取证实验、技术分析和数字取证报告。

## Evidence Handling & Lab Safety

- 仅分析自己拥有或获得明确授权的设备和内存镜像。
- 尽量记录内存采集时间、系统环境和采集工具版本。
- 对原始证据保留只读副本。
- 使用 SHA-256 记录采集文件的完整性。
- 对证据访问、复制和处理过程做好记录。
- 避免将包含密码、密钥和个人数据的内存镜像上传到公开平台。
- 在隔离实验环境中分析恶意软件相关内存样本。

## Research Notes

在此记录：

- Windows Memory Forensics
- Linux Memory Forensics
- Volatility 3 Analysis
- Memory Acquisition Reports
- Malware Memory Analysis
- Kernel Memory Research
- Incident Response Reports
- Digital Evidence Analysis

---

**Category:** Memory Forensics  
**Organization:** K1KAO  
**Focus:** Memory Analysis · Digital Forensics · Incident Response
