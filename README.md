# 网络安全学习与研究 | CyberSecurity Learning & Research

一个面向网络安全学习者和研究人员的开源技术资料库。

本项目致力于收集、整理和维护网络安全领域的优质学习资源、开源工具、技术文档、实验环境及研究成果。

**Research Areas:** Reverse Engineering · Vulnerability Research · Malware Analysis · Binary Exploitation · Web Security · Mobile Security

---

## 目录 | Table of Contents

| 编号 | 研究方向 | 内容 |
|---|---|---|
| 01 | Reverse Engineering | 逆向工程、汇编、反编译、调试 |
| 02 | Windows Security | Windows 内部机制、内核、驱动 |
| 03 | Malware Analysis | 恶意软件分析、样本研究 |
| 04 | Binary Exploitation | 二进制安全、PWN、内存漏洞 |
| 05 | Android & Mobile Security | Android 逆向、移动端安全 |
| 06 | Web Security | Web 渗透测试、代码审计 |
| 07 | Memory Forensics | 内存取证、数字取证 |
| 08 | Security Tools | 安全工具与开发框架 |
| 09 | Research Notes | 技术笔记、研究报告 |
| 10 | Labs & Projects | 实验环境、漏洞复现项目 |

---

## 01. Reverse Engineering

**逆向工程**

研究软件内部结构、程序执行流程、汇编指令及二进制文件分析。

推荐项目：

- [mytechnotalent/Reverse-Engineering](https://github.com/mytechnotalent/Reverse-Engineering)
- [OpenSecurityTraining2](https://github.com/OpenSecurityTraining)
- [RE-for-beginners](https://github.com/dennis714/RE-for-beginners)
- [Nightmare](https://github.com/guyinatuxedo/nightmare)
- [angr](https://github.com/angr/angr)

主要技术：
- x86 / x64 / ARM / RISC-V
- Assembly
- IDA Pro / Ghidra
- x64dbg / GDB
- 静态分析与动态分析

## 02. Windows Security

**Windows 系统安全研究**

- [Windows Driver Samples](https://github.com/microsoft/Windows-driver-samples)
- [System Informer](https://github.com/winsiderss/systeminformer)
- [Windows Internals](https://github.com/zodiacon/WindowsInternals)

主要技术：
- Windows API
- PE 文件格式
- Windows 内核
- 驱动开发
- 进程、线程与内存管理

## 03. Malware Analysis

**恶意软件分析**

- [FLARE-VM](https://github.com/mandiant/flare-vm)
- [FLARE Learning Hub](https://github.com/mandiant/flare-learning-hub)
- [REMnux](https://github.com/REMnux)

主要技术：
- 恶意软件静态分析
- 动态行为分析
- 反调试与代码混淆
- 恶意代码检测
- Windows PE 分析

## 04. Binary Exploitation

**二进制漏洞研究**

- [RPISEC/MBE](https://github.com/RPISEC/MBE)
- [how2heap](https://github.com/shellphish/how2heap)
- [pwndbg](https://github.com/pwndbg/pwndbg)
- [CTF Wiki](https://github.com/ctf-wiki/ctf-wiki)

主要技术：
- Stack Overflow
- Heap Exploitation
- Buffer Overflow
- ROP
- ASLR / DEP / NX
- 二进制漏洞复现

## 05. Android & Mobile Security

**移动端安全研究**

- [JADX](https://github.com/skylot/jadx)
- [Smali](https://github.com/JesusFreke/smali)
- [OWASP MASTG](https://github.com/OWASP/owasp-mastg)

主要技术：
- Android APK 反编译
- Java / Kotlin 分析
- Smali
- JNI
- 移动应用安全测试

## 06. Web Security

**Web 安全研究**

主要技术：
- HTTP / HTTPS
- Java Web 安全
- SQL Injection
- XSS
- SSRF
- 文件上传安全
- 身份认证与权限控制
- 源代码审计
- 漏洞分析与复现

## 07. Memory Forensics

**内存取证与数字取证**

- [Volatility 3](https://github.com/volatilityfoundation/volatility3)

主要技术：
- 内存镜像分析
- 进程与线程取证
- 内核信息分析
- 恶意进程检测
- 数字证据分析

## 08. Security Tools

**安全工具与开发框架**

主要方向：
- Python 安全工具开发
- C / C++ 系统工具开发
- Go 安全工具开发
- 调试器与反汇编工具
- 自动化分析框架

## 09. Research Notes

**研究笔记与技术文档**

记录内容：
- 技术学习笔记
- 漏洞原理分析
- CVE 漏洞复现报告
- 软件逆向分析报告
- 安全研究论文
- 工具使用文档

## 10. Labs & Projects

**实验环境与个人项目**

记录内容：
- Linux 安全实验环境
- Windows 逆向实验环境
- Android 分析环境
- Docker 安全实验环境
- 授权漏洞复现实验
- 自主开发的安全研究工具

---

## Learning Roadmap

建议学习顺序：

1. Programming: C / C++ / Python / Assembly
2. Computer Systems: Operating Systems / Computer Architecture
3. Reverse Engineering: IDA / Ghidra / Debuggers
4. Security Research: Binary Analysis / Web Security
5. Advanced Research: Kernel / Malware / Vulnerability Research
6. Independent Projects: POCs / Tools / Technical Reports

---

## Research Ethics & Disclaimer

本项目仅用于网络安全教育、学术研究和经授权的安全测试。

所有实验和漏洞复现必须在自有设备、隔离实验环境或明确授权的目标上进行。

禁止将项目中的技术用于未授权访问、破坏系统、窃取数据或其他非法活动。

本项目收录的第三方项目归原作者所有。本仓库主要提供资源索引和学习整理，不代表拥有第三方项目的版权。

---

## Contribution

欢迎网络安全学习者和研究人员共同参与。

贡献方式：

1. 推荐优质开源项目。
2. 补充技术学习资料。
3. 提交漏洞研究笔记。
4. 完善实验环境文档。
5. 修正错误链接及过时信息。

---

**Organization:** K1KAO  
**Repository:** CyberSecurity Learning & Research  
**Focus:** Cybersecurity · Reverse Engineering · Vulnerability Research
