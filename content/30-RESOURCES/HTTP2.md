---
uid: 202506020001
title: HTTP2
aliases:
  - C-HTTP/2
  - HTTP/2
description: HTTP/2 是 HTTP 协议的第三个主要版本，通过多路复用、头部压缩等特性大幅提升 Web 性能
tags:
  - 前端开发/网络协议
date-created: 2025-06-02
date-modified: 2026-10-27
content-type: concept
up: "[[HTTP]]"
---

> HTTP/2 (Hypertext Transfer Protocol 2) 是 HTTP 协议的第三个主要版本，在 HTTP/1.1 基础上引入了[[多路复用]]、[[头部压缩]]、[[服务器推送]]等特性，旨在提高 Web 应用的性能和效率。

**解决的核心痛点**：如何解决 HTTP/1.1 的队头阻塞问题，提升并发传输效率？

本条只写这一版引入了什么。与前后版本的逐项对照见 [[HTTP版本演进]]——那是全库唯一一份版本矩阵，各版本笔记不再各写一张。

---

## 核心命题

- [[HTTP2 的多路复用省的是连接数，不是带宽]]
- [[HTTP2 通过 HPACK 压缩头部减少传输开销]]
- [[HTTP2在极端丢包环境下会导致传输层队头阻塞]]
- [[域名分片在HTTP2下从优化变成反模式]]

> HTTP/2 解决了 HTTP/1.1 的什么问题？通过什么手段？ #card
> 应用层队头阻塞（响应需有序返回）。手段：二进制帧 + 多路复用（同一连接并行多个请求-响应）+ HPACK 头部压缩。

---

## 运行机制

```mermaid
sequenceDiagram
    participant C as 客户端
    participant S as 服务器

    Note over C,S: TLS 握手完成，建立 HTTP/2 连接
    Note over C,S: 二进制帧交错传输

    par 并发请求
        C->>S: HEADERS (index.html)
        C->>S: DATA (index.html)
    and 并发请求
        C->>S: HEADERS (style.css)
        C->>S: HEADERS (script.js)
    end

    par 并发响应
        S-->>C: HEADERS + DATA (index.html)
        S-->>C: HEADERS + DATA (style.css)
    end

    Note over C,S: 流 1 关闭
```

---

## 应用场景

- ✅ **适用场景**
	- **高并发页面**：多资源并行加载，减少页面加载时间
	- **资源密集型**：大量图片、CSS、JS 的页面
	- **API 聚合**：一次请求获取多个相关资源
- ⛔ **误用**
	- **低延迟场景**：高丢包率网络下性能可能不如 HTTP/1.1（TCP 队头阻塞）
	- **无 TLS 环境**：主流浏览器仅支持 HTTP/2 over TLS

---

## 知识图谱

- **上位**：[[HTTP]] — HTTP/2 是 HTTP 协议的一个版本
- **下位**：
	- [[多路复用]] — HTTP/2 的核心特性
	- [[HPACK]] — HTTP/2 的头部压缩算法
	- [[服务器推送]] — HTTP/2 的资源推送机制
- **并列**：
	- [[HTTP版本演进]] — 同一版本序列的演进线
	- [[HTTP1.1]] — HTTP/2 的前一个版本
	- [[HTTP3]] — HTTP/2 的后续版本
- **相关**：
	- [[TCP]] — HTTP/2 的传输层协议
	- [[TLS]] — HTTP/2 主流实现所需的加密层
	- [[队头阻塞]] — HTTP/2 仍存在的性能瓶颈

---

## 参考延伸

- [MDN HTTP/2](https://developer.mozilla.org/en-US/docs/Web/HTTP/2)
- [RFC 7540 - HTTP/2](https://httpwg.org/specs/rfc7540/)
