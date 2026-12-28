---
layout: post
title: "Notes on HTTPS and TLS Handshake"
date: 2026-12-28
lang: zh-CN
last_modified_at: 2026-12-28
categories: [Notes]
tags: [https, tls, security]
mermaid: true
---

假设我把一个网站的登录页原样复制下来，连它的 HTTPS 证书也一起复制了。证书是公开的，拿到一份并不难。那浏览器怎么知道，正在和它说话的是谁？

HTTPS 用 TLS（Transport Layer Security）保护 HTTP 通信。在一次典型的 TLS 1.3 完整握手中，浏览器要核对两类签名。

- **证书上的签名**由证书颁发机构（CA）在签发时生成。它把域名和网站公钥绑定在一起。
- **握手中的签名**由服务器在建立连接时生成。它让浏览器确认，对方此刻确实能使用与网站公钥配对的私钥。

两类签名遵循同一条规则，**签名者用自己的私钥签名，验证者用签名者的公钥验签**。最容易弄混的地方在于，每一步的签名者都可能换人。

## 浏览器先要知道自己在找谁

假设我在地址栏输入 `https://chat.example.com/login`。在 DNS 返回 IP 地址之前，浏览器就已经知道要验证的名字是 `chat.example.com`。这能解释两种外表很像、结果却不同的情况。

| 发生了什么 | 浏览器要验证的名字 | 结果 |
| --- | --- | --- |
| DNS 把我引到另一台服务器，对方只持有自己域名的证书 | `chat.example.com` | 名字不匹配，验证失败 |
| 我点了一个仿冒链接，对方持有该链接域名的有效证书和私钥 | `chat.example.com.login.example.net` | 验证可以通过，页面仍可能是钓鱼网站 |

第二个地址里，`chat.example.com` 只是开头的几个标签。这个域名归在 `example.net` 下面。**浏览器能核对地址栏里的名字，无法推断我原本想去哪个网站。** [RFC 9525 §6][identity] · [Chrome 团队对地址栏锁形图标的解释][chrome]

## CA 签发证书时，究竟签了什么？

以一张普通的域名验证证书为例。网站先生成一对密钥，保管好私钥，把公钥放进证书签名请求。CA 还需要验证申请者对域名的控制权。例如，Let's Encrypt 可以要求申请者在指定的 HTTP 路径提供一次性验证内容，或在 DNS 中添加指定的 TXT 记录。[Let's Encrypt 的验证方式][challenge]

验证通过后，CA 对证书里待签名的部分（`TBSCertificate`）做数字签名。下面只摘出几个字段。[RFC 5280 §4.1][certificate]

```text
网站证书
├── 待签名内容
│   ├── 适用的域名 (SAN)      chat.example.com
│   ├── 网站公钥              网站生成并提交
│   ├── 签发者                某个中间 CA
│   └── 有效期                生效时间和到期时间
├── 签名算法
└── 签名值                    中间 CA 用自己的私钥生成
```

假如有人把证书里的网站公钥换成自己的，待签名内容就变了。浏览器拿**中间 CA 的公钥**来验签，原来的签名就通不过。记住这个区别就容易读懂证书了。**证书里写的是谁的公钥，取决于证书发给谁。验签时用谁的公钥，取决于证书由谁签发。**

## 谁来保证中间 CA 的公钥可信？

中间 CA 也有自己的证书。假设这张证书由根 CA 签发，浏览器就可以用根 CA 的公钥来验证它。再往上追问一步，根 CA 的公钥又是谁确认的？

### 信任从客户端开始

浏览器或操作系统维护着一份受信任的根证书列表。从这份列表中选出的验证起点叫作**信任锚（trust anchor）**。服务器通常发来网站证书和所需的中间证书，浏览器尝试把它们连到本地已经信任的根。比如，查看用 Let's Encrypt 签发的网站证书时，你可能在链的顶端看到 `ISRG Root X1`。[RFC 5280 §6.1][validation] · [Let's Encrypt 的实际证书链][chains]

根证书通常是自签名的。任何人都能生成一对密钥，给自己签一张根证书，再用里面的公钥验证自己的签名。这个过程回答不了“我的浏览器为什么应该信任你”。**根的可信性来自客户端预先作出的信任决定。** 即使服务器把自己的根证书一起发过来，也无法让它自动进入本机的信任列表。

### 顺着公钥读一遍信任链（chain of trust）

下图从浏览器已经信任的公钥出发。每一步都用上一步确认的公钥验签。实线部分验证证书，虚线部分验证当前连接。

```mermaid
flowchart TD
    R["本机已信任的根 CA 公钥"]
    I["中间 CA 公钥"]
    S["chat.example.com 的网站公钥"]
    H["确认对方为本次握手签了名"]
    R -->|验证中间 CA 证书的签名| I
    I -->|验证网站证书的签名| S
    S -.->|验证本次握手的签名| H
```

| 签名覆盖什么 | 谁用私钥签名 | 浏览器用哪把公钥验签 |
| --- | --- | --- |
| 中间 CA 证书的待签名内容 | 根 CA | 本机信任的根 CA 公钥 |
| 网站证书的待签名内容 | 中间 CA | 中间 CA 证书里的公钥 |
| 本次 TLS 握手记录的摘要和规定的上下文 | 网站服务器 | 网站证书里的公钥 |

链上的签名都有效，还要检查证书是否在有效期内、中间 CA 是否有权签发下一级证书、网站证书是否适用于服务器认证等。浏览器还会核对证书的 **Subject Alternative Name（SAN）**。用域名访问时要匹配域名，用 IP 直接访问时要匹配证书里对应的 IP 地址。一个域名解析到了某个 IP，并不会让域名证书自动适用于这个 IP。[证书路径验证][validation] · [服务身份匹配][identity]

## 复制了真证书，为什么还是过不了握手？

回到开头的例子。如果仿冒者把真证书一字不改地发来，连域名和证书链的检查都可能通过。关键在接下来的 `CertificateVerify`。

下面是一次典型的 TLS 1.3 完整握手。这里使用临时密钥交换，只验证服务器身份，省略会话恢复和可选消息。[RFC 8446 §2，图 1][handshake]

```mermaid
sequenceDiagram
    participant C as 浏览器
    participant S as 服务器
    C->>S: ClientHello（随机数、临时公钥等）
    S->>C: ServerHello（随机数、临时公钥等）
    Note over C,S: 双方各自算出握手密钥，后续握手消息已加密
    S->>C: EncryptedExtensions（协商结果）
    S->>C: Certificate（网站证书和中间证书）
    S->>C: CertificateVerify（本次握手的签名）
    S->>C: Finished
    Note over C,S: 浏览器核对证书、域名、握手签名和 Finished
    C->>S: Finished
    C->>S: 加密的 HTTP 请求
    S->>C: 加密的 HTTP 响应
```

**为什么握手消息已经加密了，还要继续验证身份？** 浏览器和服务器交换临时公钥后，各自结合自己的临时私钥算出共享秘密，再从中派生握手密钥。仿冒网站同样能和浏览器协商出一套密钥。此时浏览器还得确认，刚才和它协商密钥的那一方确实有权代表 `chat.example.com`。

这时，证书里的那把网站公钥就派上了用场。服务器用与它配对的私钥给握手记录的摘要和规定的上下文签名，把签名放进 `CertificateVerify`。握手记录里包括双方刚交换的随机数、**临时公钥**和服务器发来的证书。浏览器根据自己看到的握手消息计算摘要，用**网站证书里的公钥**验签。这样，网站的身份就和本次密钥交换联系起来了。[RFC 8446 §4.4.3][verify]

- **只复制证书。** 仿冒者拿到了网站公钥，缺少对应的私钥，无法为自己的这次握手生成有效签名。
- **把上一次的签名也复制过来。** 新连接的随机数和临时密钥材料变了，浏览器算出的握手摘要也变了。旧签名无法通过这一次的验证。

最后，双方用各自派生的密钥生成和验证 `Finished` 消息，确认握手记录一致、密钥协商成功。随后的 HTTP 请求和响应由本次连接派生的对称密钥加密并校验完整性。网站证书对应的私钥负责签名，全程留在服务器一侧。[RFC 8446 §4.4.4][finished] · [§5 记录协议][records]

## 在浏览器里能看到哪些证据？

打开一个使用公共 CA 证书的网站，在浏览器的证书查看器里做一次对照。

1. 选中网站证书，先看 SAN 是否覆盖地址栏里的域名，再看签发者（Issuer）。
2. 沿证书层级往上选中这个签发者。它的公钥用来验证刚才那张网站证书上的签名。
3. 回到网站证书。这里的公钥用来验证 `CertificateVerify`。握手签名是在这次完整握手中才生成的，所以在证书详情里找不到它。

**如果是局域网的临时自签名证书呢？** 浏览器默认没有可信的验证起点。假设服务端把证书保存在 `server.crt`，管理员可以在服务器上计算整张证书的 SHA-256 指纹。[OpenSSL x509 文档][fingerprint]

```sh
openssl x509 -in server.crt -noout -sha256 -fingerprint
```

管理员可以当面把结果给访问者看，让对方与浏览器显示的完整指纹逐字核对。两者一致，就能确认浏览器收到的是管理员手里的那张证书。如果指纹只贴在待确认的网页上，仿冒者也能把网页上的指纹一起换掉。这里的信任起点，是双方能当面确认这串指纹。

回到最初的登录页。到这里，**浏览器验证了服务器**。提交登录凭据以后，才轮到**服务器验证用户**。例如，模型网关会检查用户提交的 API Key，再决定允许调用哪些模型。如果 Key 已失效，网关完全可以通过一条验证成功的 HTTPS 连接返回 [`401 Unauthorized`][unauthorized]。

[identity]: https://www.rfc-editor.org/rfc/rfc9525.html#section-6
[chrome]: https://blog.chromium.org/2023/05/an-update-on-lock-icon.html
[challenge]: https://letsencrypt.org/docs/challenge-types/
[certificate]: https://www.rfc-editor.org/rfc/rfc5280.html#section-4.1
[validation]: https://www.rfc-editor.org/rfc/rfc5280.html#section-6.1
[chains]: https://letsencrypt.org/certificates/
[handshake]: https://www.rfc-editor.org/rfc/rfc8446.html#section-2
[verify]: https://www.rfc-editor.org/rfc/rfc8446.html#section-4.4.3
[finished]: https://www.rfc-editor.org/rfc/rfc8446.html#section-4.4.4
[records]: https://www.rfc-editor.org/rfc/rfc8446.html#section-5
[fingerprint]: https://docs.openssl.org/3.5/man1/openssl-x509/
[unauthorized]: https://www.rfc-editor.org/rfc/rfc9110.html#section-15.5.2
