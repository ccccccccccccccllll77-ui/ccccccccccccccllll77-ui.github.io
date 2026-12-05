---
title: "用 Wireshark 拆解 QQ 流量：传输层判定、加密识别与明文文件恢复"
date: 2026-12-06T00:00:00+08:00
categories: ["流量分析"]
tags: ["Wireshark", "QQ", "协议分析", "文件雕刻", "抓包"]
slug: "qq-traffic-wireshark"
description: "用 Wireshark 抓取一次真实 QQ 会话流量，判定传输层协议与是否加密，并用文件特征码尝试恢复明文传输的文件"
---

本文用 Wireshark 抓取并分析一次真实的 QQ 会话流量，回答三个问题：

1. QQ 走的是 **UDP** 还是 **TCP**？
2. 内容是**加密传输**还是**明文传输**？
3. 能否用**文件特征码**把在线传输的文件恢复出来？

结论：

| 问题     | 结论                                                                                                                                                                |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 传输层   | **两者都用**。信令走 UDP（8829 / 41234），业务与文件走 TCP 443（TLS），头像 CDN 走 TCP 80（**明文 HTTP**）                                                          |
| 加密与否 | **分场景**。TCP 443 全程 TLS；UDP 8829 为自研二进制协议，头部字段明文、载荷熵 7.28–7.97 bit/byte；TCP 80 的头像是**完全明文**                                       |
| 文件恢复 | **QQ 的聊天记录与文件传输无法恢复**（全链路 TLS）；但 **QQ 头像 CDN（`qh.qlogo.cn`）走明文 HTTP，成功恢复出 100×100 JPEG 头像**，字节数与 `Content-Length` 完全一致 |

![Wireshark 中的 QQ UDP 报文列表](/img/qq-traffic-wireshark/image1.png)

_图 1：Wireshark 过滤 `udp.port==8829 || udp.port==41234` 后的 QQ 信令报文列表_

## 一、传输层：UDP 还是 TCP？

### 1.1 QQ 自己的 UDP 通道

| 端口      | 方向                                            | 角色              | 报文数     |
| --------- | ----------------------------------------------- | ----------------- | ---------- |
| **8829**  | 双向（`8658→8829` 227 包 / `8829→8658` 192 包） | 消息与信令通道    | 419        |
| **41234** | 双向（多个临时端口对）                          | 长连接心跳 / 保活 | 每对 10 包 |
| **6896**  | 双向                                            | 辅助通道          | 少量       |

`8829` 和 `41234` 都没有 Wireshark 内置解析器，在协议列里显示为 `Data`。显示过滤器：

```
udp.port == 8829 || udp.port == 41234
```

### 1.2 但 QQ 的重头戏在 TCP 443

TLS 的 ClientHello 里带 SNI（`server_name`），这是给 QQ 服务做归属的最快路径。整包抓下来统计 SNI：

```bash
tshark -r qq_real.pcapng -Y "tls.handshake.type==1" \
       -T fields -e tls.handshake.extensions_server_name | sort | uniq -c | sort -rn
```

属于腾讯/QQ 的部分：

```
     27 otheve.beacon.qq.com        QQ 埋点 / 遥测
     26 tpstelemetry.tencent.com    腾讯性能遥测
     17 galileotelemetry.tencent.com
     14 docs.qq.com                 QQ 文档（网页）
      4 dldir1v6.qq.com             QQ 下载分发
      3 report.idqqimg.com          QQ 图片 CDN
      3 wx.qlogo.cn                 头像 CDN
      2 rmonitor.qq.com              QQ 监控
      1 rdelivery.qq.com             **QQ 文件/资源分发**
```

`rdelivery.qq.com` 和 `report.idqqimg.com` 是这次分析的**关键**：QQ 的**文件收发**和**图片分发**分别由这两个域名承载。

![Wireshark 中的 TLS ClientHello](/img/qq-traffic-wireshark/image2.png)

_图 2：`Client Hello (SNI=...)` / `Server Hello, Change Cipher Spec` —— `rdelivery.qq.com` 的 TLSv1.2 握手_

### 1.3 还有一条明文 HTTP 通道

除了 TLS，QQ 还有走 **TCP 80 明文 HTTP** 的服务。本次抓包中出现的 HTTP Host：

```
132 updates.xp.cn                              （Windows Update，非 QQ）
113 1d.tlu.dl.delivery.mp.microsoft.com         （Windows Update，非 QQ）
 57 szextshort.weixin.qq.com                   （微信，非 QQ）
  3 wx.qlogo.cn                                （头像 CDN，QQ）
  1 qh.qlogo.cn                                （头像 CDN，QQ）← 第三节的主角
```

### 1.4 小结

**QQ 是 UDP + TCP 混合架构**：

- **UDP** 负责低延迟、可丢弃的信令（心跳、消息通知、在线状态）。信令丢包无所谓，业务数据不能丢，所以不用 UDP。
- **TCP 443 (TLS)** 负责真正的数据搬运：接口调用、文件收发、图片下载。
- **TCP 80 (明文 HTTP)** 是历史遗留的头像/静态资源分发通道。

这一点在安全分析中很关键：**只看 443 的 TLS 会漏掉整个 UDP 信令面，也会漏掉明文 HTTP 头像面**。

---

## 二、内容：加密传输还是明文传输？

### 2.1 TCP 443 侧：标准 TLS，无可争议

对 443 端口流量，Wireshark 直接识别为 TLSv1.2 / TLSv1.3：

```
Transport Layer Security
    TLSv1.2 Record Layer
        Handshake Protocol: Client Hello
            Extension: server_name = rdelivery.qq.com
```

应用层载荷被完整加密。**这是标准的加密传输，没有争议。**

### 2.2 UDP 8829 侧：明文头 + 加密体

QQNT 的 UDP 报文不是 TLS，但**也不是明文**。以 8829 报文为例：

```
偏移  内容              解读
0x00  eb af b7 ba       固定头 / 校验
0x04  49 96 02 d2      大端序整数 1234567890
0x08  00 10 40 06      类型 / 标志
0x10  00 14 f7 00
0x14  d2 02 96 49      同一个小端序副本
```

`0x04` 与 `0x14` 处是**同一个数字的大端与小端两种写法**——这正是用户的 **UIN（QQ 号）**，以明文形式出现在报文头部。（此处已脱敏为虚构号 `1234567890`。）

41234 心跳包的布局同理：

```
偏移  长度   内容                    说明
----  -----  ----------------------  --------------------------------------------
0x00  4      00 00 03 e8             长度字段，大端序 = 1000（= UDP 载荷长度）
0x04  12     4d 54 41 78 4c ...     base64(服务器 IP)，明文
0x10  12     00 00 00 ...           保留字段，零填充
0x1C  976    33 7e 01 a8 c6 44 ...   加密载荷（服务器 → 客户端方向）
```

**第 2 段是本次分析最有意思的发现。** 把那段 ASCII 当作 base64 解一下：

```
MTAxLjMyLjEw  --base64-->  101.32.10
```

也就是说，**腾讯把接入节点的 IP 地址以 base64 明文塞进了报文头部**。这不是疏忽，而是 QQNT 协议的固定布局：接收方需要这个字段来还原"这条包是哪个接入节点发来的"。

### 2.3 怎么定量证明"载荷是加密的"

单看"读不懂"不足以定性。用**信息熵**（Shannon entropy，每字节携带的最大信息量，理论上限 8 bit/byte）：

| 流向                       | 报文数 | 字节数  | 载荷熵    | 判定                 |
| -------------------------- | ------ | ------- | --------- | -------------------- |
| UDP 8829 客户端→服务器     | 227    | 58,112  | **7.284** | 加密                 |
| UDP 8829 服务器→客户端     | 192    | 24,192  | **7.657** | 加密                 |
| UDP 41234 心跳（各端口对） | 10/对  | ~12,000 | **7.97**  | 加密（接近理论上限） |

**7.97 接近理论上限 8**，意味着字节分布接近均匀随机——这是加密密文的典型特征。

> ⚠️ **一个必须避开的坑：高熵 ≠ 加密。**
> gzip 压缩后的数据熵同样接近 8。本机同期有大量 gzip 压缩的 HTTP 响应，它们的熵也在 7.8 以上。
> **区分方法**：看协议栈。TLS 记录层有明确的 `Content Type` 与握手明文（ClientHello / ServerHello）；gzip 则在 HTTP 头里明写 `Content-Encoding: gzip`。凡是能明确定位到 TLS/gzip 层的，都不算"未知加密"。

### 2.4 但也有一侧是完全明文的

TCP 80 上的 HTTP 响应体是**裸的字节**，Wireshark 甚至直接把它们识别成了图片类型。整份抓包里：

```
http.content_type == "image/png"    →  112 个响应
http.content_type == "image/jpeg"   →   1 个响应  ← 正是第三节那个 QQ 头像
```

> 注：前面协议统计里 `image-jfif` 那行的 560 字节，是 Wireshark 解析器**自己拆解出的子树**大小，与 HTTP 头里的 `Content-Length: 2898` 不是一回事——剩余字节落在解析器的 `data` 子树上。这类行只能说明"这里有个图片"，不能当作文件大小。

**这说明"QQ = 加密"是一个不成立的概括**。判定加密与否必须**按流量来源逐条看**，而不是给整个应用下一个结论。同一个 QQ 客户端：文件分发是 TLS 密文，头像下载是明文 HTTP。

---

## 三、文件恢复：原理、方法与 QQ 上的实测

### 3.1 原理

不同文件格式有**固定的文件头（magic number / 特征码）**：

| 格式 | 起始特征码                | 结束特征码                       |
| ---- | ------------------------- | -------------------------------- |
| PNG  | `89 50 4E 47 0D 0A 1A 0A` | `49 45 4E 44 AE 42 60 82` (IEND) |
| JPEG | `FF D8 FF E0/E1/DB`       | `FF D9`                          |
| GIF  | `47 49 46 38` (GIF8)      | `00 3B`                          |
| ZIP  | `50 4B 03 04`             | `50 4B 05 06` (EOCD)             |
| PDF  | `25 50 44 46` (%PDF)      | `%%EOF`                          |
| ELF  | `7F 45 4C 46`             | —                                |

把 TCP/UDP 流按字节顺序拼接，在里面搜索起始特征码，找到后再搜索结束特征码，两端之间的字节就是**一个完整的文件**。这就是"文件雕刻"（file carving）。

### 3.2 脚本

导出载荷（TCP 与 UDP 各一份，UDP 用端口对做流标识）：

```bash
tshark -r qq_real.pcapng -Y "tcp.len>0" \
       -T fields -e tcp.stream -e frame.number -e tcp.payload > tcp_full.tsv

tshark -r qq_real.pcapng -Y "udp.length>0" \
       -T fields -e udp.srcport -e udp.dstport -e frame.number -e udp.payload > udp_full.tsv
```

雕刻脚本：

```python
import os, binascii, math, collections

SIGS = [
    (b'\x89PNG\r\n\x1a\n', 'png', b'IEND\xaeB`\x82'),
    (b'\xff\xd8\xff\xe0',    'jpg', b'\xff\xd9'),
    (b'\xff\xd8\xff\xe1',    'jpg', b'\xff\xd9'),
    (b'\xff\xd8\xff\xdb',    'jpg', b'\xff\xd9'),
    (b'GIF89a',             'gif', b'\x00\x3b'),
    (b'\x50\x4b\x03\x04',    'zip', b'\x50\x4b\x05\x06'),
    (b'%PDF-',              'pdf', b'%%EOF'),
    (b'BM',                 'bmp', None),
    (b'\x1f\x8b\x08',        'gz',  None),
    (b'Rar!\x1a\x07',       'rar', None),
    (b'\x7fELF',            'elf', None),
    (b'\x00\x00\x01\x00',   'ico', None),
    (b'OggS',               'ogg', None),
    (b'\x1aE\xdf\xa3',      'mkv', None),
]

def entropy(b):
    if not b: return 0.0
    c = collections.Counter(b); n = len(b)
    return -sum(v/n*math.log2(v/n) for v in c.values())

def load_tcp(path, streams):
    for line in open(path, encoding='utf-8', errors='replace'):
        p = line.rstrip('\n').split('\t')
        if len(p) < 3: continue
        try:
            data = binascii.unhexlify(p[2].strip())
        except Exception:
            continue
        streams.setdefault('tcp' + p[0], bytearray()).extend(data)

def load_udp(path, streams):
    for line in open(path, encoding='utf-8', errors='replace'):
        p = line.rstrip('\n').split('\t')
        if len(p) < 4: continue
        try:
            data = binascii.unhexlify(p[3].strip())
        except Exception:
            continue
        streams.setdefault('udp_%s_%s' % (p[0], p[1]), bytearray()).extend(data)

streams = {}
load_tcp('tcp_full.tsv', streams)
load_udp('udp_full.tsv', streams)

os.makedirs('carved', exist_ok=True)
raw_hits = 0
for sid in sorted(streams):
    buf = bytes(streams[sid])
    for sig, ext, end in SIGS:
        start = 0
        while True:
            i = buf.find(sig, start)
            if i < 0: break
            start = i + 1
            raw_hits += 1
            if end is None: continue          # 无可靠结束标记，不产出候选
            j = buf.find(end, i)
            if j < 0: continue
            blob = buf[i:j+len(end)]
            if len(blob) < 256: continue       # 太短的多半是随机命中
            path = 'carved/%s_off%08d.%s' % (sid, i, ext)
            open(path, 'wb').write(blob)
            print('stream %-8s offset %-9d len %-8d entropy %.3f -> %s'
                  % (sid, i, len(blob), entropy(blob), path))
print('raw signature hits:', raw_hits)
```

**脚本只负责"切出候选"，判定真假靠下一步的结构校验**（PNG 逐块 CRC、JPEG 段链、ZIP 局部头、PDF 尾部 EOF）。这一步不是可选项——见 3.6。

### 3.3 在整份 QQ 抓包上实测

对 **全部 571 MB** 抓包导出载荷后运行雕刻，三层过滤的结果是：

| 过滤层                                                                        | 数量       | 说明                               |
| ----------------------------------------------------------------------------- | ---------- | ---------------------------------- |
| 特征码原始命中                                                                | **16,214** | 任何文件格式的魔数在密文里都能撞上 |
| 通过「结束标记 + 最小长度 256」                                               | **1,155**  | 要求同时找到结束标记               |
| 通过**结构校验**（PNG 逐块 CRC、JPEG 段链+SOF+EOI、ZIP 局部头、PDF 尾部 EOF） | **1,011**  | 这些是真能打开的文件               |
| └ 其中 Windows Update                                                         | 1,010      | **不是 QQ**                        |
| └ 其中 QQ（`qh.qlogo.cn`）                                                    | **1**      | **QQ 头像 CDN** ← 唯一的 QQ 文件   |
| 结构校验失败（密文噪声）                                                      | 144        | 假阳性                             |

然后按 HTTP Host 归因，结果非常有意思：

| Host                                  | 候选数 | 结构有效 | 归属                             |
| ------------------------------------- | ------ | -------- | -------------------------------- |
| `1d.tlu.dl.delivery.mp.microsoft.com` | 1,039  | 901      | Windows Update，**不是 QQ**      |
| `updates.xp.cn`                       | 115    | 109      | Windows Update，**不是 QQ**      |
| `qh.qlogo.cn`                         | 1      | **1**    | **QQ 头像 CDN** ← 唯一的 QQ 文件 |

**1,011 个"结构有效"的文件里，只有 1 个属于 QQ。** 其余全是抓包期间 Windows 在后台更新系统。

### 3.4 那个 QQ 文件：100×100 的头像 JPEG

`qh.qlogo.cn` 这条流的完整 HTTP 交互：

![Wireshark 中的明文 HTTP 头像下载](/img/qq-traffic-wireshark/image3.png)

_图 3：`GET /g?b=qq&ek=AQGjibeRms…&s=100 HTTP/1.1` → `HTTP/1.1 200 OK`，全程明文，端口 80_

请求头：

```
GET /g?b=qq&ek=AQGjibeRms…（已截断）&s=100 HTTP/1.1
Host: qh.qlogo.cn
User-Agent: Mozilla/5.0 (compatible; MSIE 10.0; Windows NT 6.2)
```

> `ek=` 是 QQ 头像服务里标识用户的一段密文参数，本节已截断；它本身不可解，但发布前仍建议连同截图一并裁剪。

响应头：

```
HTTP/1.1 200 OK
Content-Type: image/jpeg
Content-Length: 2898
```

雕刻结果：

```
stream tcp954   offset 699    len 2898   -> carved_full/tcp954_off00000699.jpg
```

**校验：**

| 校验项                       | 结果                                              |
| ---------------------------- | ------------------------------------------------- |
| 文件大小 vs `Content-Length` | 2,898 = 2,898 ✅ 完全一致                         |
| PIL 解码                     | ✅ `100×100`，RGB，JPEG                           |
| JFIF 头                      | `ff d8 ff e0 00 10 4a 46 49 46` ✅ 合法           |
| 段链                         | SOI → APP0 → DQT → SOF0 → DHT → SOS → EOI ✅ 完整 |

**这是一次教科书式的成功**：特征码 `ff d8 ff e0` 定位起始，`ff d9` 定位结束，中间 2,898 字节就是完整头像，字节数与 HTTP 头声明的分毫不差。

### 3.5 为什么聊天记录和文件传不回来

回到那 1,010 个文件——它们来自 Microsoft 的更新服务器，**不是 QQ 的聊天内容**。QQ 的聊天记录和文件传输走的是 `rdelivery.qq.com` / `report.idqqimg.com` 的 **TCP 443 TLS**，密文里根本不存在 JPEG/PNG 的字节序列，特征码必然落空。

这不是方法有误，而是**数据本身是密文**。

### 3.6 一个必须避开的坑：把密文噪声当成文件

单看第一层结果，很容易得出"QQ 流量里能恢复出 1,155 个文件，特征码雕刻大获全胜"的错误结论。事实是：

- 特征码在 1 GB 密文里随机命中是**必然**的（16,214 次）；
- 加上结束标记后仍有 1,155 次，**其中 1,010 个是 Windows Update 的真文件**（碰巧内容合法），1 个是 QQ 头像；
- 剩下 **144 个是"幽灵文件"**——魔数在密文里撞上了，但结构校验过不了：PNG 的**逐块 CRC** 对不上，JPEG 找不到合法的 SOF/EOI 段链。

顺带说一个反直觉的点：**熵值高不代表是密文噪声**。那 1,010 个 Windows Update 的 PNG 熵也有 7.86–7.96，因为 PNG 的 IDAT 本身就是 zlib 压缩数据。判断"是不是真文件"只能靠**结构校验**（CRC、段链、EOF），不能靠熵。

**结论：特征码只能定位明文流中的文件；必须加结构校验 + 按 Host 归因，否则会得出"能恢复文件"的错误结论。**

### 3.7 明文上传场景的正向验证（对照组）

为了证明方法本身有效，我在**实验室环境**（非 QQ）用同一套脚本跑了一遍明文 HTTP 上传：

![Wireshark 中的明文 multipart 上传](/img/qq-traffic-wireshark/image4.png)

_图 4：`POST /uploadfile.php HTTP/1.1`，`Content-Type: multipart/form-data`，全程明文_

```
POST /uploadfile.php HTTP/1.1
Content-Type: multipart/form-data; boundary=----WebKitFormBoundaryTDBjRRveTtNTGYZo

------WebKitFormBoundaryTDBjRRveTtNTGYZo
Content-Disposition: form-data; name="file"; filename="flag.zip"
Content-Type: application/x-zip-compressed

PK\x03\x04\x14\x00\t\x00\x08\x00...[flag.txt 的 deflate 数据]...PK\x05\x06
------WebKitFormBoundaryTDBjRRveTtNTGYZo--
```

特征码 `50 4B 03 04` 命中，雕刻出的 ZIP 可以正常打开。

**这段对照正是本节的价值：**

- 明文传输 → 特征码可以精确定位文件边界，文件**完整可恢复**（QQ 头像就是这一档）；
- 加密传输 → 线上不存在文件字节，特征码**必然落空**（QQ 聊天/文件就是这一档）。

---
