# 08 - Security Tools | 网络安全工具与开发框架

网络安全工具、开源项目、安全开发框架及自动化分析技术资料库。

本分类主要收集网络安全研究、渗透测试、逆向工程、代码审计、网络流量分析、漏洞检测及防御检测领域的工具和开发框架。

## Research Areas

### 1. Network Security Tools

- Network Discovery
- Network Scanning
- Port & Service Analysis
- Packet Capture
- Network Protocol Analysis
- DNS Analysis
- Traffic Monitoring

### 2. Web Security Tools

- HTTP Intercepting Proxy
- Web Application Testing
- API Security Testing
- Request & Response Analysis
- Web Vulnerability Assessment
- Browser Developer Tools

### 3. Reverse Engineering Tools

- Disassemblers
- Decompilers
- Debuggers
- Binary Analysis
- Dynamic Instrumentation
- Memory Analysis
- Executable File Analysis

### 4. Source Code Security Tools

- Static Application Security Testing (SAST)
- Software Composition Analysis (SCA)
- CodeQL
- Semgrep
- Dependency Analysis
- Secret Detection
- Secure Code Review

### 5. Malware Analysis Tools

- YARA
- PE Analysis
- File Analysis
- Behavioral Analysis
- String Extraction
- Malware Detection
- Sandbox Analysis

### 6. Defensive Security Tools

- Intrusion Detection System (IDS)
- Intrusion Prevention System (IPS)
- Security Information and Event Management (SIEM)
- Endpoint Detection and Response (EDR)
- Network Security Monitoring
- Threat Hunting
- Detection Engineering

### 7. Security Development Frameworks

- Python Security Development
- C / C++ Security Development
- Go Security Development
- Network Programming
- Packet Processing
- Automation Frameworks
- Security API Development

## Recommended Repositories

### Network Analysis

| Project | Description |
|---|---|
| [Nmap](https://github.com/nmap/nmap) | 网络发现与服务分析 |
| [Wireshark](https://github.com/wireshark/wireshark) | 网络协议抓包与分析 |
| [Scapy](https://github.com/secdev/scapy) | Python 网络数据包处理 |
| [mitmproxy](https://github.com/mitmproxy/mitmproxy) | HTTP / HTTPS 流量代理与分析 |

### Web Security

| Project | Description |
|---|---|
| [OWASP ZAP](https://github.com/zaproxy/zaproxy) | Web 应用安全测试 |
| [mitmproxy](https://github.com/mitmproxy/mitmproxy) | Web 流量分析 |
| [Nuclei](https://github.com/projectdiscovery/nuclei) | 基于模板的安全检测 |

### Reverse Engineering

| Project | Description |
|---|---|
| [Ghidra](https://github.com/NationalSecurityAgency/ghidra) | 反汇编与反编译 |
| [radare2](https://github.com/radareorg/radare2) | 二进制分析框架 |
| [Frida](https://github.com/frida/frida) | 动态插桩框架 |
| [angr](https://github.com/angr/angr) | 二进制程序分析与符号执行 |

### Source Code Security

| Project | Description |
|---|---|
| [Semgrep](https://github.com/semgrep/semgrep) | 静态代码安全分析 |
| [CodeQL](https://github.com/github/codeql) | 代码语义分析与漏洞检测 |
| [Gitleaks](https://github.com/gitleaks/gitleaks) | Git 仓库敏感信息检测 |
| [Trivy](https://github.com/aquasecurity/trivy) | 依赖、容器及配置安全检测 |

### Malware Detection & Threat Hunting

| Project | Description |
|---|---|
| [YARA](https://github.com/VirusTotal/yara) | 文件特征匹配与恶意软件识别 |
| [Sigma](https://github.com/SigmaHQ/sigma) | 通用安全检测规则 |
| [Suricata](https://github.com/OISF/suricata) | 网络 IDS / IPS |
| [Zeek](https://github.com/zeek/zeek) | 网络安全监控与流量分析 |
| [Wazuh](https://github.com/wazuh/wazuh) | 主机监控与安全事件分析 |

### Security Development

| Project | Description |
|---|---|
| [Impacket](https://github.com/fortra/impacket) | Python 网络协议与安全研究工具集 |
| [Pwntools](https://github.com/Gallopsled/pwntools) | Python 二进制安全研究框架 |
| [Scapy](https://github.com/secdev/scapy) | Python 数据包构造与分析 |
| [Frida](https://github.com/frida/frida) | 动态插桩与程序分析 |

## Recommended Tools by Operating System

### Linux

- Nmap
- Wireshark
- GDB
- Ghidra
- Scapy
- Zeek
- Suricata
- YARA
- Volatility 3

### Windows

- IDA Pro
- Ghidra
- x64dbg
- WinDbg
- Process Monitor
- Process Explorer
- Sysinternals Suite
- PE-bear
- Detect It Easy

### Cross-Platform

- Burp Suite Community
- OWASP ZAP
- mitmproxy
- Frida
- Wireshark
- Semgrep
- Nuclei
- YARA
- Docker

## Security Tool Development

### Python Development

- Network Security Tools
- HTTP Testing Tools
- Automation Scripts
- Packet Analysis
- Binary Analysis
- API Security Testing

### C / C++ Development

- Network Programming
- System Programming
- Memory Analysis
- Binary Analysis
- Debugging Tools
- Security Utilities

### Go Development

- Network Utilities
- HTTP Services
- Security Automation
- Concurrent Scanning Frameworks
- API Security Tools

## Learning Objectives

1. Understand the architecture of common security tools.
2. Learn network traffic capture and protocol analysis.
3. Master HTTP / HTTPS interception and analysis.
4. Understand static and dynamic code analysis.
5. Learn reverse engineering toolchains.
6. Understand security detection rules and signatures.
7. Learn Python, C++ and Go security tool development.
8. Understand automated security testing.
9. Learn how to integrate security tools into research workflows.
10. Develop independent security research utilities.

## Practical Research Projects

- Python 网络流量分析工具
- HTTP 请求分析工具
- TCP / UDP 协议分析实验
- 自定义 YARA 检测规则
- Semgrep 自定义代码审计规则
- C++ PE 文件信息分析工具
- Python 文件哈希与完整性检测工具
- Go 网络资产管理工具
- Docker 安全配置检测实验
- 自主开发安全研究工具

## Recommended Learning Roadmap

### Stage 1 - Tool Fundamentals

理解工具用途、基本原理、输入输出和运行机制。

### Stage 2 - Network Analysis

学习 Nmap、Wireshark、Scapy 和 mitmproxy。

### Stage 3 - Application Security

学习 Burp Suite、OWASP ZAP 和 API 安全测试。

### Stage 4 - Code & Binary Analysis

学习 Ghidra、IDA、Semgrep、CodeQL 和 Frida。

### Stage 5 - Detection Engineering

学习 YARA、Sigma、Suricata、Zeek 和 Wazuh。

### Stage 6 - Independent Development

使用 Python、C++ 和 Go 编写自己的安全研究工具。

## Security & Responsible Usage

- 所有主动扫描和安全检测仅限自有或明确授权的目标。
- 遵守工具项目的许可证和使用要求。
- 自动化测试前评估对服务稳定性的影响。
- 不在未经授权的网络中开展扫描。
- 研究工具应配合日志记录、结果验证和误报分析。
- 开发安全工具时遵循最小权限原则。

## Research Notes

在此记录：

- Security Tool Documentation
- Installation & Configuration
- Tool Architecture Analysis
- Security Automation Projects
- Custom Security Tool Development
- Network Analysis Reports
- Code Analysis Reports
- Detection Engineering Notes

---

**Category:** Security Tools  
**Organization:** K1KAO  
**Focus:** Security Engineering · Open Source Tools · Security Automation · Tool Development
