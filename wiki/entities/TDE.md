---
tags: [TDE, 加密, 安全, PolarDB]
created: 2026-04-08
updated: 2026-04-08
sources: [2026-04-08-PolarDB-自研功能总览]
---

# TDE

> Transparent Data Encryption，PolarDB 的透明数据加密功能，阻止绕过数据库直接从存储层读取敏感信息。

## 概述

TDE（透明数据加密）在数据库层执行透明的数据加密。经过身份验证的用户可以透明访问数据（无需更改应用代码），但直接读取表空间文件或磁盘/备份数据的攻击者无法获取明文。

## 支持的加密算法

- AES-128
- AES-256
- SM4（国密）

## 密钥架构

| 密钥 | 作用 |
|------|------|
| KEK | 密钥加密密钥，由 passphrase 经 SHA-512 生成 |
| MDEK | 随机生成的主数据加密密钥 |
| TDEK | 表数据加密密钥，由 MDEK 经 HKDF 生成 |
| WDEK | WAL 数据加密密钥，由 MDEK 经 HKDF 生成 |
| ENCMDEK | 用 KEK 加密 MDEK 的结果 |

## 使用方式

```bash
initdb --cluster-passphrase-command 'echo "abc123"' -e aes-256
```

## 合规标准

满足国家密码法、等保要求（GB/T 22239-2019），以及国际标准 PCI DSS、HIPAA、GDPR 等。

## 版本

V11 / v1.1.1-

## 相关页面

- [[PolarDB]]
