---
title: "搜索引擎与子域名收集"
date: 2026-11-28
categories: ["实验记录"]
tags: ["信息收集","网络空间测绘","资产测绘","被动扫描"]
slug: "search-engine"
description: "主流资产测绘平台、证书透明日志与子域名收集实测"
---

### 1.1 资产测绘类

|            |                    |                                                 |                                    |
|------------|--------------------|-------------------------------------------------|------------------------------------|
| **平台**   | **访问地址**       | **功能特点**                                    | **说明**                           |
| FOFA       | fofa.info          | 全量资产测绘、指纹检索、语法化查询、开放 API    | 国内使用最广，语法规格接近 ZoomEye |
| Hunter     | hunter.qianxin.com | 资产测绘 + 漏洞情报联动，支持企业资产检索       | 奇安信出品，情报闭环是其差异点     |
| Quake      | quake.360.net      | 360 网络空间，探针节点覆盖广，支持端口/协议检索 | 探针数据规模大                     |
| Shodan     | www.shodan.io      | 主机与服务指纹索引，API 成熟，支持漏洞利用关联  | 最早被广泛使用的同类引擎           |
| Censys     | search.censys.io   | 证书 + 主机指纹双索引，Search 2.0 查询语法      | 学术研究与合规评估常用             |
| Netlas     | app.netlas.io      | 全端口扫描结果 + 域名解析历史快照               | 适合资产历史变化回溯               |
| BinaryEdge | binaryedge.io      | 互联网扫描数据集，API 稳定免费额度可用          | 海外同类平台                       |
| LeakIX     | leakix.net         | 开放服务、已知漏洞暴露面索引                    | 偏向"暴露面"视角                   |

### 1.2 子域收集类

|             |                         |                            |                                        |
|-------------|-------------------------|----------------------------|----------------------------------------|
| **平台**    | **访问地址**            | **数据来源**               | **典型用途**                           |
| crt.sh      | crt.sh                  | 证书透明日志（CT log）     | 按域名查历史签发证书中的域名，效率最高 |
| CertSpotter | api.certspotter.com     | 证书透明日志               | CT 查询 API，返回 DNS 名称列表         |
| RapidDNS    | rapiddns.io             | 被动 DNS + 证书 + 爆破数据 | 子域列表 + IP 反查                     |
| Netcraft    | sitereport.netcraft.com | 站点索引                   | 一次性看子域、技术栈、历史快照         |
| urlscan     | urlscan.io              | 页面访问记录与请求链       | 从页面请求中发现子域与第三方服务       |

### 1.3 威胁情报与代码检索类

|                |                    |                                          |
|----------------|--------------------|------------------------------------------|
| **平台**       | **访问地址**       | **功能特点**                             |
| VirusTotal     | www.virustotal.com | 样本、域名、IP、URL 的聚合情报与关系图谱 |
| AlienVault OTX | otx.alienvault.com | 开放威胁交换，脉冲（Pulse）关联 IOC      |
| Searchcode     | searchcode.com     | 源码泄露检索，可挖出内部子域与接口信息   |
| Hunter.io      | hunter.io          | 企业邮箱域名与命名规律枚举               |

截图

![](/img/search-engine/image1.png)

![](/img/search-engine/image2.png)

![](/img/search-engine/image3.png)

FOFA 首页：支持语法化查询与指纹检索的资产测绘引擎

![](/img/search-engine/image4.png)

Hunter（奇安信）首页：资产测绘与漏洞情报联动

![](/img/search-engine/image5.png)

Shodan 首页：主机与服务指纹索引

![](/img/search-engine/image6.png)

Netlas 首页：全端口扫描结果与域名解析历史

### 2.1 用 crt.sh 做关键字检索（证书维度）

crt.sh 是证书透明日志的公开检索界面，可用 "%域名"
直接列出该域下所有被签发证书中出现过的名称，是判断"某域名到底暴露了多少子域"最直接的证据。下图为对
huawei.com
的真实检索结果，页面会提示大结果集被截断，需要换用更精确的关键字重查。

![](/img/search-engine/image7.png)

crt.sh 上 %.huawei.com 的证书记录检索结果

## 三、如何进行子域名收集

子域名收集分"被动"与"主动"两条路线。被动路线只读取公开数据源（证书透明日志、被动
DNS、Web
归档、测绘引擎的公开索引），不向目标发送任何探测流量，适合作业演示与授权前的摸底；主动路线需要授权，通过
DNS 解析、字典爆破和端口探测补全并验证存活。

### 3.1 整体流程

![](/img/search-engine/image8.png)

图 10 子域名收集流程：被动收集 → 解析验证 → 去重与差异补充（自制流程图）

### 3.2 被动收集的数据源与命令

|                         |                                                                                         |                                      |
|-------------------------|-----------------------------------------------------------------------------------------|--------------------------------------|
| **数据源**              | **获取方式**                                                                            | **覆盖特点**                         |
| crt.sh                  | https://crt.sh/?q=%25.&lt;domain&gt;&output=json                                        | 证书签发记录，量最大，含历史废弃子域 |
| CertSpotter             | https://api.certspotter.com/v1/issuances?domain=&lt;domain&gt;&include_subdomains=true | CT 日志，结构化 JSON                 |
| RapidDNS                | https://rapiddns.io/subdomain/&lt;domain&gt;?full=1                                     | 被动 DNS + 证书，含 IP 绑定          |
| hackertarget            | https://api.hackertarget.com/hostsearch/?q=&lt;domain&gt;                               | 主机搜索，快速出量                   |
| urlscan                 | https://urlscan.io/api/v1/search/?q=domain:&lt;domain&gt;                               | 从真实页面请求中发现子域             |
| ZoomEye / FOFA / Hunter | domain:"&lt;domain&gt;" 或 site:"&lt;domain&gt;"                                        | 测绘引擎补充，含端口与服务指纹       |
| Wayback Machine         | gau / waybackurls                                                                       | 历史 URL 中的主机名                  |
| 子域名工具              | subfinder / assetfinder / amass enum -passive                                           | 一次调用聚合数十个被动源             |

### 3.3 主动验证（需获得授权）

```bash
# 1) 被动收集并合并去重
subfinder -d example.com -all -silent -o subfinder.txt
assetfinder --subs-only example.com &gt; assetfinder.txt
amass enum -passive -d example.com -o amass.txt
cat subfinder.txt assetfinder.txt amass.txt | sort -u &gt; all.txt
# 2) 批量 DNS 解析，过滤解析失败与泛解析
dnsx -l all.txt -silent -a -aaaa -cname -resp -o dnsx.txt
# 3) HTTP 存活探测，补充标题/状态码/技术栈
httpx -l dnsx.txt -title -tech-detect -status-code -follow-redirects
-o web.txt
# 4) 端口探测（仅限授权目标，限速）
naabu -l dnsx.txt -top-ports 1000 -rate 1000 -o ports.txt
# 5) 结果落库与增量比对
sort -u web.txt &gt; final_subdomains.txt
comm -13 previous_subdomains.txt final_subdomains.txt &gt;
new_added.txt
```

### 3.4 本次实测（huawei.com，纯被动）

![](/img/search-engine/image9.png)

|                          |                  |
|--------------------------|------------------|
| **数据源**               | **本次获取条数** |
| crt.sh（证书透明日志）   | 1191             |
| CertSpotter（CT 日志）   | 123              |
| RapidDNS（被动 DNS）     | 84               |
| hackertarget（主机搜索） | 51               |
| urlscan（页面访问记录）  | 19               |
| 合并去重后合计           | 1354             |

其中二级子域（与主域同级）4 条，其余 1350 条为三级及更深（如
3cloud.huawei.com、a.edoc-ae.huawei.com、12345-cbg-dg.his.huawei.com）。需要说明的是，证书透明日志中包含大量已下线或仅内部使用的历史名称，属于"噪声"，实际使用时需结合
DNS 解析结果与 HTTP 存活探测二次筛选。

各数据源的原始检索界面截图如下，可直接佐证上表的条数来源。

![](/img/search-engine/image10.png)

RapidDNS 对 huawei.com 的子域检索结果

![](/img/search-engine/image11.png)

hackertarget hostsearch 接口返回的主机与 IP 列表
