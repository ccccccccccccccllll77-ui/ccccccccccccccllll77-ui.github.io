---
title: "Easy File Sharing Web Server远程溢出漏洞"
date: 2026-12-06T00:00:00+08:00
categories: ["漏洞复现"]
tags: ["缓冲区溢出", "栈溢出", "SEH", "Easy File Sharing Web Server"]
slug: "efs-web-server-overflow"
description: "Easy File Sharing Web Server 远程栈溢出漏洞的原理分析，以及从版本识别、searchsploit 检索到 EXP 验证的完整复现过程"
---

## 漏洞原理

Easy File Sharing Web Server（如 6.9、7.2）在处理 HTTP 请求（HEAD、登录参数等）时，**没有校验传入数据长度**，超长输入把栈缓冲区撑爆，属于栈溢出；这类 EXP 大多是 **SEH（结构化异常处理链）覆盖溢出**，触发异常后劫持程序流程，最终执行恶意代码或让服务崩溃。

## 操作

1. 先在靶机上面安装有漏洞版本 Easy File Sharing Web Server 并启动服务

![](/img/efs-web-server-overflow/image1.png)

2. 然后Kali 使用 nmap -sV 扫描，识别出目标服务、版本与开放端口

![](/img/efs-web-server-overflow/image2.png)

3. 使用 searchsploit 在 exploit-db 漏洞库检索该程序对应的漏洞利用脚本

漏洞匹配阶段。searchsploit 是 Exploit-DB 的本地查询工具，根据前面得到的软件名称、版本查找公开可用的漏洞利用代码，确认有没有现成 EXP 可以用来验证漏洞。

![](/img/efs-web-server-overflow/image3.png)

4. 运行对应的 Python 漏洞脚本对靶机发起攻击

漏洞利用阶段。脚本内部封装好了构造好的恶意数据包（超长 HTTP 请求，用来触发栈溢出、篡改 SEH 链），发送给靶机服务。

![](/img/efs-web-server-overflow/image4.png)

5. **利用程序本身缓冲区溢出漏洞，软件自身无法防御该漏洞，完成漏洞验证** 结果验证阶段。漏洞根源是程序没有校验输入长度，恶意数据覆盖栈内存、劫持程序执行流；该缺陷属于程序底层代码问题，软件本身没有防护能力，攻击成功，证明漏洞真实存在。
