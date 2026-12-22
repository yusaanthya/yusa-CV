---
slug: cloud-sql-auth-proxy-zh
title: Cloud SQL Auth Proxy 筆記
description: 記錄 GCP Cloud SQL Auth Proxy 的運作原理，以及它與 AWS RDS 連線方式和設計哲學的差異。
date: '2026-12-24'
tags:
  - GCP
  - Cloud SQL
  - AWS
  - RDS
  - Database
published: true
lang: zh
translationKey: cloud-sql-auth-proxy
---



> 本文整理自我約 2026 年 4 月寫在 HackMD 上的筆記，經去識別化後重新發布。
>
> 整理自學習對話，記錄 GCP Cloud SQL Proxy 的原理，以及與 AWS RDS 連線方式的差異。本篇有和 AI 協作。

---

## 一、Cloud SQL Auth Proxy 是什麼？

Cloud SQL Auth Proxy 是 GCP 官方提供的一個本機 sidecar 程式，讓你不需要直接暴露 Cloud SQL 的 endpoint，就能安全地連入 DB。

### 運作原理

啟動 Proxy 後，它會做兩件事：

1. **IAM 驗證**：用 IAM 身分（Service Account 或使用者帳號）向 Cloud SQL API 驗證身分，取得短效（ephemeral）TLS 憑證
2. **建立 mTLS tunnel**：用憑證與 Cloud SQL instance 建立雙向加密通道

你的 App 只需連 `127.0.0.1:<port>`，Proxy 會自動把流量加密後轉送過去。

### 啟動指令範例

```bash
cloud-sql-proxy <project_name>:<region>:<instance_name> --port 3333
```

這個指令的意思是：

> 把 `<project_name>:<region>:<instance_name>` 這個 Cloud SQL instance，對應到本機的 `3333` port

**Proxy 只負責建立通道，不負責登入 DB。** 之後還是要帶帳密連線：

```bash
# MySQL
mysql -h 127.0.0.1 -P 3333 -u your_user -p

# PostgreSQL
psql -h 127.0.0.1 -p 3333 -U your_user -d your_db
```

---

## 二、與 AWS RDS 的比較

### 連線方式對照

| 模式 | 連線目標 | 需要什麼 |
|---|---|---|
| AWS 直連 | RDS 的 public/private endpoint | Security Group 放行你的 IP |
| AWS SSH Tunnel | 先 SSH 到跳板機，再轉到 RDS | SSH key + 跳板機 |
| GCP Cloud SQL Proxy | local port（Proxy 幫你轉） | IAM 權限（Service Account 或使用者帳號） |

### AWS 直連範例

```bash
psql -h your-rds-endpoint.amazonaws.com -p 5432 -U your_user -d your_db
```

流量從你的機器直接打到 AWS 上的 RDS，不經過任何本機 port。Security Group 放行即可連線。

### AWS SSH Tunnel 範例

```bash
# 先建立 SSH tunnel，把遠端 RDS port 映射到本機 3333
ssh -L 3333:rds-host:5432 bastion-host

# 再用帳密連入
psql -h 127.0.0.1 -p 3333 -U your_user -d your_db
```

Cloud SQL Proxy 跟 SSH Tunnel 的**使用方式幾乎一模一樣**，差別在於：

- SSH Tunnel 需要一台跳板機 + SSH key
- Cloud SQL Proxy 用 IAM 取代跳板機，不需要額外的機器

---

## 三、設計哲學差異

### AWS：網路邊界即安全邊界（Perimeter Security）

- RDS 可以開放對外的 endpoint，Security Group 通了就能直連
- 安全性靠 VPC 網路隔離 + Security Group + DB 帳密
- 預設讓你用傳統方式（帳密直連）就能運作，**複雜度被延後了**

### GCP：身分即邊界（Zero Trust / Identity-based）

- Cloud SQL 預設雖有 public IP，但沒有授權任何網路，實際上只能透過 Proxy 或 Connector 連線
- 必須透過 IAM 身分驗證才能建立連線
- 安全防線多一層：VPC + IAM + mTLS + DB 帳密
- **複雜度前置**，一開始就強迫走比較現代的路

### 安全性

兩者都可以做到同等安全，差異在於**預設值**：

- AWS 需要你自己去**加**：強制 SSL、啟用 IAM auth for RDS
- GCP 需要你自己去**設定**：裝 Proxy、準備好 IAM 身分（Service Account 或使用者帳號）

---

## 四、快速心智模型

![AWS RDS 傳統直連模型與 GCP Cloud SQL IAM 疊加模型的安全防線比較：AWS 靠 VPC、Security Group、DB 帳密三層；GCP 多了 IAM 身分驗證與 mTLS，共四層](/images/synced-blog/cloud-sql-auth-proxy-zh/c92c7bd483db4c4a3c79498f85df4db9e7e8d613821293c57d1c77813772d59e.png)


```
AWS 直連：
  你的機器 ──── Security Group ────→ RDS endpoint（雲端）

AWS SSH Tunnel：
  你的機器 ──── SSH key ────→ 跳板機 ────→ RDS（雲端內網）
  本機 port 3333                           映射到這裡

GCP Cloud SQL Proxy：
  你的機器 ──── IAM 驗證 + mTLS ────→ Cloud SQL（雲端）
  本機 port 3333                          映射到這裡
  （不需要跳板機）
```
