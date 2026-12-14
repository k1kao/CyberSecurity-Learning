# 10 - Labs & Projects | 安全实验环境与实战项目

网络安全实验环境、漏洞复现、技术验证及自主研发项目资料库。

本分类用于建设安全研究实验室，开展授权安全实验、漏洞复现、逆向工程、恶意软件分析、安全工具开发及技术研究。

## Research Areas

### 1. Laboratory Infrastructure

- Linux Security Lab
- Windows Security Lab
- Virtual Machines
- Docker & Docker Compose
- Network Isolation
- Virtual Networking
- Snapshot Management
- Laboratory Documentation

### 2. Web Security Labs

- OWASP Juice Shop
- OWASP WebGoat
- OWASP crAPI
- DVWA
- Java Web Security Labs
- API Security Labs
- Authentication Testing
- Authorization Testing
- Business Logic Security

### 3. Binary Security Labs

- C / C++ Memory Safety
- Stack Buffer Overflow
- Heap Memory Analysis
- ELF Analysis
- PE File Analysis
- GDB Debugging
- Windows Binary Debugging
- Fuzzing Experiments

### 4. Reverse Engineering Labs

- x86 / x64 Reverse Engineering
- ARM Reverse Engineering
- Windows PE Analysis
- Linux ELF Analysis
- Android APK Analysis
- Static Analysis
- Dynamic Analysis
- Anti-Debugging Research
- Program Behavior Analysis

### 5. Malware Analysis Labs

- FLARE-VM Environment
- REMnux Environment
- Static Malware Analysis
- Dynamic Malware Analysis
- Windows API Monitoring
- Memory Analysis
- Network Behavior Analysis
- YARA Detection Rules

### 6. Vulnerability Research Labs

- CVE Reproduction
- Vulnerability Root Cause Analysis
- Patch Comparison
- Proof of Concept Development
- Fuzzing
- Security Regression Testing
- Vulnerability Remediation
- Responsible Disclosure

### 7. Digital Forensics Labs

- Windows Memory Acquisition
- Linux Memory Acquisition
- Volatility 3
- File System Forensics
- Network Forensics
- Incident Response
- Digital Evidence Analysis

## Recommended Repositories

### Web Security Labs

| Project | Description |
|---|---|
| [OWASP Juice Shop](https://github.com/juice-shop/juice-shop) | 综合 Web 安全训练平台 |
| [OWASP WebGoat](https://github.com/WebGoat/WebGoat) | Web 安全教学实验 |
| [OWASP crAPI](https://github.com/OWASP/crAPI) | API 安全实验 |
| [DVWA](https://github.com/digininja/DVWA) | 故意存在漏洞的 Web 应用 |

### Infrastructure & Laboratory

| Project | Description |
|---|---|
| [Docker Compose](https://github.com/docker/compose) | 多容器实验环境管理 |
| [Vagrant](https://github.com/hashicorp/vagrant) | 虚拟机实验环境管理 |
| [Packer](https://github.com/hashicorp/packer) | 自动化镜像构建 |
| [Metasploitable3](https://github.com/rapid7/metasploitable3) | 易受攻击的实验虚拟机 |

### Reverse Engineering & Binary Labs

| Project | Description |
|---|---|
| [Nightmare](https://github.com/guyinatuxedo/nightmare) | 二进制安全学习 |
| [RPISEC/MBE](https://github.com/RPISEC/MBE) | 二进制漏洞利用课程 |
| [how2heap](https://github.com/shellphish/how2heap) | Linux 堆内存研究 |
| [pwn.college](https://pwn.college/) | 二进制安全实践学习平台 |

### Malware & Forensics Labs

| Project | Description |
|---|---|
| [FLARE-VM](https://github.com/mandiant/flare-vm) | Windows 恶意软件分析环境 |
| [REMnux](https://github.com/REMnux) | Linux 恶意软件分析环境 |
| [Volatility 3](https://github.com/volatilityfoundation/volatility3) | 内存取证分析 |
| [MemProcFS](https://github.com/ufrisk/MemProcFS) | 内存分析框架 |

## Recommended Laboratory Architecture

### 1. Host Environment

- Windows 11
- Ubuntu Linux
- VMware Workstation / VirtualBox
- Docker Engine
- Git

### 2. Attacker Environment

- Kali Linux
- Ubuntu Security Research Environment
- Burp Suite Community
- Ghidra
- IDA Pro
- x64dbg
- Wireshark

### 3. Target Environment

- Windows Test VM
- Ubuntu Vulnerable VM
- Android Emulator
- Docker Vulnerable Applications
- Custom C / C++ Test Programs
- Local Java Web Applications

### 4. Network Architecture

实验网络建议采用独立虚拟网络：

- NAT Network：根据需要提供受控网络访问。
- Host-only Network：隔离实验主机与其他设备。
- Internal Network：让实验虚拟机之间通信。
- Network Monitoring：记录实验流量。

不要将存在漏洞的实验服务直接暴露到公网。

## Recommended Project Structure

```text
10-Labs-and-Projects/
│
├── README.md
│
├── 01-Lab-Infrastructure/
│   ├── Linux-Lab/
│   ├── Windows-Lab/
│   ├── Docker-Lab/
│   └── Network-Architecture/
│
├── 02-Web-Security-Labs/
│   ├── Juice-Shop/
│   ├── WebGoat/
│   ├── DVWA/
│   └── crAPI/
│
├── 03-Reverse-Engineering-Labs/
│   ├── Windows-PE/
│   ├── Linux-ELF/
│   ├── Android-APK/
│   └── Assembly/
│
├── 04-Binary-Security-Labs/
│   ├── Stack/
│   ├── Heap/
│   ├── Fuzzing/
│   └── Memory-Safety/
│
├── 05-Malware-Analysis-Labs/
│   ├── Static-Analysis/
│   ├── Dynamic-Analysis/
│   └── Memory-Analysis/
│
├── 06-Vulnerability-Research/
│   ├── CVE-Reproduction/
│   ├── Root-Cause-Analysis/
│   └── Patch-Analysis/
│
├── 07-Digital-Forensics/
│   ├── Windows-Forensics/
│   ├── Linux-Forensics/
│   └── Memory-Forensics/
│
├── 08-Security-Tool-Development/
│   ├── Python/
│   ├── C-Cpp/
│   └── Go/
│
└── 09-Project-Reports/
    ├── Technical-Reports/
    ├── Lab-Documentation/
    └── Research-Results/
```

## Project Development Standards

每个独立项目建议包含：

1. README.md：项目介绍。
2. Objectives.md：项目目标。
3. Requirements.md：环境和依赖。
4. Architecture.md：系统架构。
5. Installation.md：安装说明。
6. Usage.md：使用方法。
7. Test-Results.md：实验结果。
8. Security.md：安全说明。
9. LICENSE：项目许可证。

## Suggested Independent Projects

### Project 01 - Network Analysis Tool

技术栈：Python / Scapy

- 网络流量分析
- TCP / UDP 数据包解析
- 协议统计
- 日志输出

### Project 02 - PE File Analyzer

技术栈：C++ / Python

- PE 文件结构解析
- DOS Header
- NT Headers
- Section Table
- Import / Export Analysis

### Project 03 - Memory Analysis Toolkit

技术栈：Python

- 内存数据分析
- 进程信息整理
- Volatility 3 插件研究
- 分析结果报告

### Project 04 - Java Web Security Lab

技术栈：Java / Spring Boot / MySQL / Docker

- 登录认证
- 权限管理
- Session / JWT
- SQL Injection 安全实验
- API 安全测试
- 安全修复验证

### Project 05 - Binary Vulnerability Research

技术栈：C / C++ / GDB / Ghidra

- 编写测试程序
- 分析内存布局
- 研究程序保护机制
- 定位漏洞根因
- 验证修复效果

### Project 06 - Security Tool Development

技术栈：C++ / Python / Go

- 网络分析工具
- 文件完整性检测工具
- PE 文件分析工具
- 安全日志分析工具
- 自动化检测框架

## Research Workflow

1. Define Project Objectives
2. Design the Laboratory
3. Prepare the Test Environment
4. Implement the Experiment
5. Collect Evidence
6. Analyze Technical Results
7. Verify the Findings
8. Implement Security Improvements
9. Write Technical Documentation
10. Publish Authorized Research Results

## Laboratory Safety

- 所有实验仅在自有设备、隔离环境或明确授权的目标中开展。
- 使用虚拟机快照保存实验前状态。
- 将未知恶意样本放在隔离环境中分析。
- 不将漏洞实验服务直接暴露到公网。
- 禁止使用真实个人账号和生产数据进行实验。
- 不上传密码、密钥、令牌和敏感实验数据。
- 记录漏洞复现过程、影响及修复措施。
- 遵守第三方项目许可证和实验平台规则。

## Research Documentation

每个项目应尽量留下：

- Project Introduction
- Laboratory Architecture
- Installation Guide
- Configuration Guide
- Experiment Records
- Technical Analysis
- Screenshots
- Test Results
- Security Findings
- Remediation
- References

---

**Category:** Labs & Projects  
**Organization:** K1KAO  
**Focus:** Security Laboratories · Vulnerability Research · Reverse Engineering · Security Engineering
