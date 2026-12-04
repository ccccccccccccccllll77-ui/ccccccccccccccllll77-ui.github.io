---
title: "curl 命令行工具实战记录"
date: 2026-11-20
categories: ["实验记录"]
tags: ["curl","命令行","网络工具"]
slug: "curl"
description: "curl 常用参数、请求头构造、认证与实战记录"
---

## 一、curl 简介与能力概览

curl（Client
URL）是一款功能强大的命令行工具，用于在客户端与服务器之间传输数据。它支持
HTTP、HTTPS、FTP、SFTP 等 20 多种协议，是开发者进行 API
调试、网络问题排查和自动化脚本编写的核心工具。

本机版本 curl 8.19.0，编译时支持 Schannel（Windows 原生
TLS）、zlib、brotli、zstd 解压，以及 http2、socks、wss
等特性；实测可用协议包括
dict、file、ftp、ftps、gopher、http、https、imap、ldap、mqtt、pop3、rtsp、scp、sftp、smb、smtp、telnet、tftp、ws、wss
等。

```bash
$ curl --version
curl 8.19.0 (x86_64-w64-mingw32) libcurl/8.19.0 Schannel zlib/1.3.2
brotli/1.2.0 zstd/1.5.7
Protocols: dict file ftp ftps gopher gophers http https imap imaps
ipfs ipns ldap ldaps mqtt
mtps pop3 pop3s rtsp scp sftp smb smtp smtps telnet tftp ws wss
```

### 1.1 curl 在实际工作中的应用场景

|            |                                               |                               |
|------------|-----------------------------------------------|-------------------------------|
| 场景       | 典型用法                                      | 价值                          |
| 接口调试   | curl -s -X POST -d 'a=1' https://api/x        | 不装 Postman 也能快速验证接口 |
| 排障抓包   | curl -sv https://host 观察 DNS/TCP/TLS/请求头 | 定位是解析失败还是握手失败    |
| 资产测绘   | curl 调用 crt.sh、DoH 等 JSON API 批量取数据  | 一条命令完成被动信息收集      |
| 下载与续传 | curl -O / -C - / -r 0-99                      | 断点续传、分段下载            |
| 自动化脚本 | curl + jq + while read 循环                   | 输出结构化结果便于二次处理    |

## 二、基础请求与响应控制

这一组用例覆盖最基本的 GET 请求、响应头与响应体的分离输出、-w
自定义指标输出、重定向跟随，以及 -o / -O 两种下载落盘方式。

![](/img/curl/image1.png)

### 2.1 要点说明

- -I 只发 HEAD 请求，用于快速探测响应头与存活状态，不下载响应体；
- -i 在响应体前插入响应头，适合同时看状态码与内容；
- -w 支持%{http_code}、%{time_total}、%{size_download}、%{remote_ip}等变量，curl 8.x 还新增了 %{json} 可一次导出全部变量；
- -L 自动跟随 302/301，实测跳转 2 次后落到 /get；
- -o 指定保存文件名，-O 则沿用 URL 最后一段（/image/png 会存成png，需留意覆盖风险）；

## 三、请求头、身份认证与 Cookie

这一组用例演示如何构造请求头：自定义业务头（-H）、伪造
User-Agent（-A）、伪造 Referer（-e）、Cookie 的携带与落地（-b /
-c），以及账号密码认证（-u）。

![](/img/curl/image2.png)

- -H 可重复使用，一次请求可加多个自定义头，本例 X-Api-Key 与X-Forwarded-For 均被服务端正确回显；
- -u user:pass 会自动转成 Authorization: Basic 头，httpbin 回显"authenticated": true；
- -c 把服务端下发的 Cookie 写入本地 jar，-b 读取时可直接指定字符串或jar 文件，是维持登录态的常用组合；

## 四、请求体与 HTTP 方法

这一组用例覆盖 POST 表单、GET 查询串、JSON 请求体、PUT/DELETE
方法、multipart 文件上传、-T 直接上传与 --data-binary 上传文件内容。

![](/img/curl/image3.png)

![](/img/curl/image4.png)

- -d 默认 Content-Type 为 application/x-www-form-urlencoded；
- --json 会自动设置 Content-Type: application/json 并把 JSON 原样作为body 发送，实测服务端解析出的 json 字段与发送内容一致；
- -F "file=@路径" 走 multipart/form-data 上传文件，可同时用多个 -F追加普通字段；
- -T 把本地文件作为 body 直接 PUT 到 URL；--data-binary上传文件内容且不做换行转换，适合二进制场景；
- 中文参数要注意编码：MSYS2/Git Bash 会把命令行里的非 ASCII 参数按ANSI(GBK) 转换，导致服务端收到乱码，本实验改用预编码的 UTF-8百分号形式 (--data-urlencode'q=%E5%8D%8E%E4%B8%BA')，服务端解码即为正确中文。

## 五、调试、可靠性与性能控制

这一组是排障最常用的部分：-v
观察连接全过程，超时与重试的组合，限速下载，证书校验开关，--resolve
固定解析地址，以及 Range 断点续传、并发请求、压缩协商与配置文件执行。

![](/img/curl/image5.png)

![](/img/curl/image6.png)

- -v 会完整打印 DNS 解析、TCP 连接、TLS 握手（含 ALPN协商）、请求头与响应头，是判断"到底卡在哪一步"的最直接手段；
- --connect-timeout 管连接建立，--max-time 管整个请求；实测访问/delay/10 触发 5 秒上限时退出码为 28；
- --retry 3 --retry-delay 1 --retry-all-errors 适合网络抖动场景，配合-w 打印最终状态码可验证重试是否生效；
- --limit-rate 50k 实测 2048 字节耗时 2.1 秒、约 973B/s，说明限速生效；
- -k 跳过证书校验（实测自签名站点返回200），但会引入中间人风险，正式排障建议改用 --cacert 指定自签 CA；
- --resolve 可绕过 DNS 把域名固定到指定 IP，实测 remote_ip精确为指定地址；
- -r 0-99 分段下载与 -C - 断点续传可配合使用；
- -Z 并发请求多个 URL（实测 4 个 URL 同时返回，输出顺序不保证）；
- -K 可把常用参数写进配置文件一次执行，便于沉淀个人配置模板；

## 六、实战场景：把 curl 用在安全工作中

前面是语法与选项，这一节是 curl
在真实任务中的用法，与前面的子域名收集主题衔接：用 curl 直接调用公开 API
完成证书透明日志检索、DNS 解析与批量子域探测。

![](/img/curl/image7.png)

### 6.1 调用 crt.sh 证书透明日志 API

```bash
curl -s 'https://crt.sh/?q=%25.huawei.com&output=json' | head -c 300
# 取出全部子域名并去重（配合 jq）
curl -s 'https://crt.sh/?q=%25.huawei.com&output=json' \\
| jq -r '.\[\].name_value' | tr '\\n' '\\n' | sort -u &gt;
subdomains.txt
```

这一条命令正是前面子域名收集流程的第一步：crt.sh 的 JSON
接口一次返回上千条证书记录，用管道接 jq
排序去重，即可得到域下全部可见子域名。

### 6.2 用 DoH 做 DNS 解析与批量子域探测

```bash
curl -s -H 'accept: application/dns-json' \\
'https://doh.pub/dns-query?name=www.huawei.com&type=A'
# 一条循环命令批量探测多个子域是否解析
for h in www mail dev test; do
printf '%-10s -&gt; ' $h
curl -s --max-time 8 -H 'accept: application/dns-json' \\
"https://doh.pub/dns-query?name=$h.huawei.com&type=A" | head -c 120;
echo
done
```

实测结果中 www、dev 有解析（Status:0），mail 返回 Status:3 即
NXDOMAIN，说明子域名是否存在可以直接用一条 curl
循环快速判断——这正是子域名收集"被动收集后做解析验证"的一环。

### 6.3 用 curl 做接口/资产的快速指纹

```bash
# 逐个请求候选子域，输出存活状态与标题，便于人工确认
cat subdomains.txt | while read h; do
code=$(curl -sk -o /dev/null -w '%{http_code}' --max-time 5
https://$h/)
title=$(curl -sk --max-time 5 https://$h/ | grep -oiP
'(?&lt;=&lt;title&gt;)\[^&lt;\]+' | head -1)
printf '%-45s %s %s\\n' "$h" "$code" "$title"
done
```

## 七、常见坑与经验总结

|                     |                                                  |                                                                            |
|---------------------|--------------------------------------------------|----------------------------------------------------------------------------|
| 坑                  | 现象                                             | 解决方案                                                                   |
| MSYS2 传参编码      | 命令行里的中文被按 GBK 转换，服务端收到乱码      | URL 用预编码 UTF-8 百分号形式；或改用原生 UTF-8 环境（PowerShell/WSL）     |
| Windows 下的空设备  | 官方 Windows 版 curl.exe 不识别 /dev/null        | MSYS2 版用 /dev/null，官方版改用 -o NUL                                    |
| -O 文件名不可控     | /image/png 被存成 png，易覆盖同名文件            | 优先用 -o 指定明确文件名                                                   |
| -w %{json} 输出过大 | 连证书全文一起导出，日志难以阅读                 | 生产用自定义 -w 模板，只输出需要的字段                                     |
| 超时不分层          | 连接慢和响应慢都靠 --max-time 兜底，定位不到瓶颈 | 连接用 --connect-timeout，整体用 --max-time，配合 -v 看卡在哪一步          |
| 脚本不判错          | 4xx/5xx 时 curl 仍返回 0，脚本误判为成功         | 加 -f/--fail，让 HTTP 错误返回非零退出码                                   |
| 重试滥用            | 对 5xx 无脑重试放大压力                          | 仅对幂等接口重试，POST 慎用；配合 --retry-max-time                         |
| 证书校验关闭        | -k 长期使用会掩盖真实证书问题                    | 排障时临时用，常规用 --cacert                                              |
| -Z 输出顺序         | 并发请求的输出顺序与输入顺序不一致               | 带 -w '%{url_effective}' 自行对应，或改用 --parallel-immediate 串行化写入 |

## 八、结论与收获

第一，curl 不是"只能下载网页"的工具，而是把 HTTP
的每一层（连接、握手、请求、响应）都暴露出来的命令行客户端。-v
看握手过程、-w 看量化指标、-o/-O 看落盘、-K
看配置化管理，掌握这几个开关，就掌握了 80% 的日常用法。

第二，curl 与安全测试结合得非常紧：一条 curl
就能完成证书透明日志检索、DoH
解析、子域存活探测和资产指纹提取，本次作业的子域名收集脚本中就有三处基于
curl 的调用。

第三，细节决定可用性。本实验在 Git Bash 下遇到的非 ASCII
参数编码问题、/dev/null 的平台差异、-w
输出过大等，都是只有真正动手跑一遍才会暴露的问题，这也是"截图记录"本身的价值：把可复现的执行过程固化成证据。
