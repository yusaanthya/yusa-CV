---
slug: cloud-sql-auth-proxy-en
title: Cloud SQL Auth Proxy Notes
description: >-
  Notes on how the GCP Cloud SQL Auth Proxy works, and how it differs from AWS
  RDS in connection methods and design philosophy.
date: '2026-12-23'
tags:
  - GCP
  - Cloud SQL
  - AWS
  - RDS
  - Database
published: true
lang: en
translationKey: cloud-sql-auth-proxy
---



> These notes come from a HackMD note I wrote around April 2026, de-identified and republished here.
>
> Compiled from learning conversations, documenting how the GCP Cloud SQL Proxy works and how it differs from connecting to AWS RDS. I worked with an AI on this one.

---

## 1. What is the Cloud SQL Auth Proxy?

The Cloud SQL Auth Proxy is a local sidecar process officially provided by GCP. It lets you connect to the DB securely without exposing the Cloud SQL endpoint directly.

### How it works

Once the Proxy starts, it does two things:

1. **IAM authentication**: authenticates to the Cloud SQL API using an IAM identity (a Service Account or user account) and obtains a short-lived (ephemeral) TLS certificate
2. **Establishing an mTLS tunnel**: uses the certificate to set up a mutually encrypted channel with the Cloud SQL instance

Your app only needs to connect to `127.0.0.1:<port>`, and the Proxy encrypts the traffic and forwards it for you.

### Example start command

```bash
cloud-sql-proxy <project_name>:<region>:<instance_name> --port 3333
```

This command means:

> Map the Cloud SQL instance `<project_name>:<region>:<instance_name>` to local port `3333`

**The Proxy only sets up the tunnel; it does not log in to the DB for you.** You still need to connect with a username and password afterward:

```bash
# MySQL
mysql -h 127.0.0.1 -P 3333 -u your_user -p

# PostgreSQL
psql -h 127.0.0.1 -p 3333 -U your_user -d your_db
```

---

## 2. Comparison with AWS RDS

### Connection methods compared

| Mode | Connection target | What you need |
|---|---|---|
| AWS direct connection | RDS public/private endpoint | A Security Group that allows your IP |
| AWS SSH Tunnel | SSH to a bastion first, then forward to RDS | SSH key + bastion |
| GCP Cloud SQL Proxy | A local port (the Proxy forwards traffic for you) | IAM permissions (Service Account or user account) |

### AWS direct connection example

```bash
psql -h your-rds-endpoint.amazonaws.com -p 5432 -U your_user -d your_db
```

Traffic goes straight from your machine to RDS on AWS, without passing through any local port. As long as the Security Group allows it, you can connect.

### AWS SSH Tunnel example

```bash
# First set up the SSH tunnel, mapping the remote RDS port to local 3333
ssh -L 3333:rds-host:5432 bastion-host

# Then connect with a username and password
psql -h 127.0.0.1 -p 3333 -U your_user -d your_db
```

The Cloud SQL Proxy and an SSH Tunnel are used **in almost exactly the same way**. The differences are:

- An SSH Tunnel needs a bastion + an SSH key
- The Cloud SQL Proxy uses IAM in place of the bastion, so no extra machine is needed

---

## 3. Differences in design philosophy

### AWS: the network perimeter is the security boundary (Perimeter Security)

- RDS can expose a public endpoint, and once the Security Group lets you through, you can connect directly
- Security relies on VPC network isolation + Security Groups + DB credentials
- By default, the traditional approach (connecting directly with a username and password) just works, so **complexity is deferred**

### GCP: identity is the boundary (Zero Trust / Identity-based)

- Cloud SQL has a public IP by default, but it doesn't authorize any networks, so in practice you can only connect through the Proxy or a Connector
- You must authenticate with an IAM identity to establish a connection
- One more layer of defense: VPC + IAM + mTLS + DB credentials
- **Complexity comes up front**, pushing you onto the more modern path from the start

### Security

Both can be made equally secure; the difference is in the **defaults**:

- On AWS, you have to **add** things yourself: enforce SSL, enable IAM auth for RDS
- On GCP, you have to **set things up** yourself: install the Proxy, prepare an IAM identity (a Service Account or user account)

---

## 4. A quick mental model

![Comparison of security layers between AWS RDS's traditional direct-connection model and GCP Cloud SQL's IAM-layered model: AWS relies on three layers (VPC, Security Group, DB credentials); GCP adds IAM authentication and mTLS, for four layers in total](/images/synced-blog/cloud-sql-auth-proxy-en/c92c7bd483db4c4a3c79498f85df4db9e7e8d613821293c57d1c77813772d59e.png)


```
AWS direct connection:
  Your machine ──── Security Group ────→ RDS endpoint (cloud)

AWS SSH Tunnel:
  Your machine ──── SSH key ────→ bastion ────→ RDS (cloud internal network)
  Local port 3333                               mapped to here

GCP Cloud SQL Proxy:
  Your machine ──── IAM auth + mTLS ────→ Cloud SQL (cloud)
  Local port 3333                          mapped to here
  (no bastion needed)
```
