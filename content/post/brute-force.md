---
title: "暴力破解"
date: 2026-12-04
categories: ["实验记录"]
tags: ["暴力破解", "验证码绕过", "Burp Suite", "Web 安全"]
slug: "brute-force"
description: "Burp Suite Intruder 爆破账号密码，以及服务端与客户端两种验证码绕过思路"
---

## 基于表单的暴力破解

![](/img/brute-force/image1.png)

输入错误的账号密码，抓取登录的包

![](/img/brute-force/image2.png)

发送到intruder

![](/img/brute-force/image3.png)

添加payload，爆破！！！！

账号密码字典选取的是：[https://www.cnblogs.com/mutudou/p/11770258.html](https://www.cnblogs.com/mutudou/p/11770258.html)

![](/img/brute-force/image4.png)

## 验证码绕过（on server，在服务端）

![](/img/brute-force/image5.png)

我们先随便填入一个验证码尝试一下，抓个包，看一眼他是怎么提交的

![](/img/brute-force/image6.png)

提交之后，验证码更新

### 前置知识

PHP 的 Session 机制 浏览器第一次访问网站，服务器分配唯一 `PHPSESSID`，通过 Set-Cookie 返回给浏览器；浏览器后续所有请求自动带上这个 Cookie。服务器根据 `PHPSESSID` 找到服务端对应的 Session 存储空间（文件 /redis），里面可以存键值，比如 `vcode`（验证码）。 **同一个 PHPSESSID = 同一份服务端会话存储**

1. 请求验证码图片

浏览器请求showvcode.php，服务器随机生成一串验证码字符串，把这个验证码存入当前会话Session：**$_SESSION['vcode'] = "8273"，**把字符串绘成图片，以图片二进制流返回浏览器

2. 用户填写表单，提交post请求

POST 数据包携带：`username=xxx&password=xxx&vcode=8273`，Cookie 带上 `PHPSESSID`

login.php 后端执行顺序：

1. 根据 Cookie 的 PHPSESSID 读取对应的 Session，取出 `$_SESSION['vcode']`（还是 8273）
2. 判断：`if($_POST['vcode'] === $_SESSION['vcode'])`

相等：验证码校验通过 → 进入账号密码判断逻辑；不相等：直接返回「验证码错误」

【漏洞核心】**校验完成之后，不管账号密码对错，代码没有销毁 / 清空 / 重新生成 Session 里的 vcode！**

**所以不是一次性的验证码**

bp只是重复发送login.php的POST包，不会去访问**showvcode.php**，所以不会刷新验证码，还是之前的验证码，所以可以直接填写验证码，然后爆破账号和密码

![](/img/brute-force/image7.png)

## 验证码绕过（on client，在客户端）

流程：

打开登录页面，浏览器加载页面之后，JS在前端本地随机生成验证码字符串，这个验证码不会发送到后端，也不会存入session

你在输入框填写验证码，点击登录： 先跑前端 `validate()` JS 函数：拿你输入的值 和 JS 内存里的 `code` 对比，错了：JS 直接弹框提示【验证码错误】，**根本不会发包到服务器；**对了：JS 放行，才会把 `username&password&vcode` 打包 POST 发给后端

后端收到包之后：**代码直接忽略 vcode 这个参数，完全不去校验验证码**，只管判断账号密码对不对

所以校验逻辑只放在前端

试一下，我们打开了代理，填写错误的验证码

![](/img/brute-force/image8.png)

bp没有抓到包，试着填写正确的验证码，bp抓取到包了

![](/img/brute-force/image9.png)

这个时候就可以账号密码爆破了

![](/img/brute-force/image10.png)

## token 防爆破

**知识点：**

**每次加载登录页面，后端生成一个全新随机 Token 绑定当前 Session；提交登录时必须带上这个 Token，提交一次直接作废，下一次登录尝试必须重新拿新 Token。**

所以就有Recursive grep（递归提取）

![](/img/brute-force/image11.png)

![](/img/brute-force/image12.png)

![](/img/brute-force/image13.png)

![](/img/brute-force/image14.png)

最后得到 admin 123456

---
