---
slug: github-ssh-multi-account-zh
title: GitHub SSH 多帳號切換
description: >-
  用多把 SSH key、ssh-agent 與 ~/.ssh/config 在同一台電腦切換 GitHub 與 Azure DevOps 帳號，以及一次
  Azure DevOps 連線失敗的除錯紀錄。
date: '2026-12-30'
tags:
  - Git
  - SSH
  - GitHub
  - Azure DevOps
published: true
lang: zh
translationKey: github-ssh-multi-account
---



> 本文整理自我約 2024 年 6 月寫在 HackMD 上的筆記，經去識別化後重新發布。

## Reference

[一台電腦使用多個 Git 帳號 (SSH 金鑰)](https://hackmd.io/@horus882/HJ2_JgGNO)

[如何在一台電腦使用多個 git 帳號](https://medium.com/@hyWang/%E5%A6%82%E4%BD%95%E5%9C%A8%E4%B8%80%E5%8F%B0%E9%9B%BB%E8%85%A6%E4%BD%BF%E7%94%A8%E5%A4%9A%E5%80%8Bgit%E5%B8%B3%E8%99%9F-907c8eadbabf)

[Github 配置 ssh key 的步驟（大白話＋包含原理解釋）](https://blog.csdn.net/weixin_42310154/article/details/118340458)

[How to setup SSH config：使用 SSH 設定檔簡化指令與連線網址](https://medium.com/%E6%B5%A6%E5%B3%B6%E5%A4%AA%E9%83%8E%E7%9A%84%E6%B0%B4%E6%97%8F%E7%BC%B8/how-to-setup-ssh-config-%E4%BD%BF%E7%94%A8-ssh-%E8%A8%AD%E5%AE%9A%E6%AA%94-74ad46f99818)

### 1. 首先確認目前機器上的 SSH 設定

```bash
~ ls -al ~/.ssh
```

一般來說應該能看到類似這樣的列表：

```bash
-rw-------   1 <user_name>  <user_group>  2635 11 22  2022 id_rsa
-rw-r--r--@  1 <user_name>  <user_group>   596 11 22  2022 id_rsa.pub
```

### 2. 產生一把用來區分帳號的 SSH key

```bash
ssh-keygen -t rsa -C "<user_email>"
# would receive this commands, please input the file path value
Enter file in which to save the key (/Users/<user_name>/.ssh/id_rsa): /Users/<user_name>/.ssh/<ssh_management_name>
```

> GitHub 目前建議使用 `ssh-keygen -t ed25519`；Azure DevOps 只支援 RSA，給 Azure DevOps 的 key 要用 `-t rsa`。

以這個例子來說，我選擇用 `id_rsa_personal` 作為管理這把 key 的檔案名稱。

所以我就會這麼輸入：

```bash
Enter file in which to save the key (/Users/<user_name>/.ssh/id_rsa): /Users/<user_name>/.ssh/id_rsa_personal
```

接下來會詢問是否輸入 passphrase，直接留空就會是空的。

產生成功後可以看到類似這樣的訊息：

```bash
Your identification has been saved in /Users/<user_name>/.ssh/id_rsa_personal
Your public key has been saved in /Users/<user_name>/.ssh/id_rsa_personal.pub
The key fingerprint is:
SHA256:someKeyFingerPrint <user_email>
The key's randomart image is:
+---[RSA 3072]----+
|Some Random img  |
+----[SHA256]-----+
```

### 3. 設定完成後，確認是否成功新增 identification

```bash
-rw-------@  1 <user_name>  <user_group>  2635 11 22  2022 id_rsa
-rw-r--r--@  1 <user_name>  <user_group>   596 11 22  2022 id_rsa.pub
-rw-------@  1 <user_name>  <user_group>  2635 11 22  2022 id_rsa_personal
-rw-r--r--@  1 <user_name>  <user_group>   596 11 22  2022 id_rsa_personal.pub
```

### 4. 把 public key 貼到版控服務中（GitHub、Azure DevOps 等）

> public key 可以打開 `~/.ssh/id_rsa.pub`、`~/.ssh/id_rsa_personal.pub` 查看。

### 5. 接著把原本預設的第一組 SSH key 跟新增的這組 key 一起加入 ssh-agent 中

```bash
~ ssh-add ~/.ssh/id_rsa
~ ssh-add ~/.ssh/id_rsa_personal
```

已經設定過的 SSH key 可以透過以下指令來確認：

```bash
~ ssh-add -l

# 如果有設置成功，格式會像以下這樣：
~ <key_length> <hash_values>:<fingerprint_1> <user_email_1> (RSA)
# 例如：
# 3072 SHA256:<some_fingerprint_value> <user_email> (RSA)
```

並且新增 config：

```bash
~ vi ~/.ssh/config

#Personal GitHub
Host github-personal
 HostName github.com
 User git
 IdentityFile ~/.ssh/id_rsa_personal
 IdentitiesOnly yes

#Azure
Host ssh.dev.azure.com
 HostName dev.azure.com
 User git
 IdentityFile ~/.ssh/id_rsa
```

> [!NOTE]
> 上面的 Azure 設定其實是有問題的版本（`HostName` 應為 `ssh.dev.azure.com`），正確的寫法請見第 7 節。

> [!NOTE]
> 如果遇到 ssh-agent 內的設定亂掉、想要重置的情況，可以跑以下指令清空設定，再重新執行一次步驟 5：
>
> ```bash
> ~ ssh-add -D
> ```

### 6. 測試連線

```bash
~ ssh -T git@github-personal
~ ssh -v -T git@github-personal #稍微詳細點的 connecting log
~ ssh -vvv -T git@github-personal #稍微再更詳細點的 connecting log
```

沒問題的話就可以正常進行開發囉！

### 7. 關於 Azure DevOps SSH key 設定

> [!NOTE]
> 2024.06.26 更新

最近在更新 Azure DevOps SSH key 的時候遇到了一些問題。因為之前已經處理過用 ssh-agent 管理 GitHub 的 SSH key，這次就想對 Azure DevOps 也照同樣的方式管理，沒想到就踩到了坑 TT

#### 起因

事情發生的前一天，我剛好發現原本設好的 GitHub 設定跑掉了，於是重新照流程產生了新的 key。
在步驟 2 時，因為心想原本已經把 Azure DevOps 改成用 `~/.ssh/config` 管理，於是一開始嘗試時只下了以下指令，並且全部走預設流程：

```bash
~ ssh-keygen
```

沒想到下完指令後，就發現所有從 Azure DevOps 拉下來的 repo 都無法 access 了：

```bash
remote: Public key authentication failed.
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
```

#### 除錯過程

用 `ssh -vvv -T git@ssh.dev.azure.com` 查詢，會發現卡在以下步驟：

```bash
OpenSSH_9.0p1, LibreSSL 3.3.6
debug1: Reading configuration data /Users/<user_name>/.ssh/config
debug1: /Users/<user_name>/.ssh/config line 8: Applying options for ssh.dev.azure.com
debug1: Reading configuration data /etc/ssh/ssh_config
debug1: /etc/ssh/ssh_config line 21: include /etc/ssh/ssh_config.d/* matched no files
debug1: /etc/ssh/ssh_config line 54: Applying options for *
debug3: expanded UserKnownHostsFile '~/.ssh/known_hosts' -> '/Users/<user_name>/.ssh/known_hosts'
debug3: expanded UserKnownHostsFile '~/.ssh/known_hosts2' -> '/Users/<user_name>/.ssh/known_hosts2'
debug1: Authenticator provider $SSH_SK_PROVIDER did not resolve; disabling
debug1: Connecting to dev.azure.com port 22.
ssh: connect to host dev.azure.com port 22: Connection refused
```

原本以為是 host 設定的問題，去查了一下微軟的[官方文件](https://learn.microsoft.com/zh-tw/azure/devops/repos/git/use-ssh-keys-to-authenticate?view=azure-devops)，卻發現那邊的設定也都是以預設的 port 22 為前提來處理。雖然還沒有深入研究，但暫時先排除是這裡的問題。

於是又檢查了 repo 內的 remote 設定，跟 config 裡的設定比對一下：

```bash
# settings in projects
origin  git@ssh.dev.azure.com:<remote_url> (fetch)
origin  git@ssh.dev.azure.com:<remote_url> (push)


# settings in ~/.ssh/config
#Azure
Host ssh.dev.azure.com:v3
 HostName dev.azure.com
 User git
 IdentityFile ~/.ssh/id_rsa_azure
```

查了一下[資料](https://medium.com/%E6%B5%A6%E5%B3%B6%E5%A4%AA%E9%83%8E%E7%9A%84%E6%B0%B4%E6%97%8F%E7%BC%B8/how-to-setup-ssh-config-%E4%BD%BF%E7%94%A8-ssh-%E8%A8%AD%E5%AE%9A%E6%AA%94-74ad46f99818)，才發現原來這裡的設定從一開始就沒有對應到……！

這篇文章整理的 SSH config 設定規則是這樣（節錄）：

```bash
Host alias-name                      # 用來連線的 alias 名稱
HostName server.name                 # host domain 或 ip
Port port-number                     # host 的 SSH port
IdentitiesOnly yes                   # 使用指定的 key
IdentityFile ~/.ssh/private_ssh_file # 指定 pem 或 pub 的 key 路徑
User user-name                       # (選填) 登入 SSH 的 username，
                                     #  只連 git 的話，可以不必要
ForwardX11 yes                       # (選填) 啟用回傳 GUI
```

而在 git 中使用時，常用的寫法會像這樣：

```bash
~ git clone alias-name:project.git
~ git clone user-name@alias-name:project.git
```

以我這個設定來說，`alias-name` = `ssh.dev.azure.com:v3`，`user-name` = `git`。

但 git 的 `git@ssh.dev.azure.com:v3/<org>/<project>/<repo>` 這種寫法，是用第一個 `:` 把 host 跟路徑切開的：host 是 `ssh.dev.azure.com`，`v3/<org>/<project>/<repo>` 則是 repo 的路徑。也就是說 `:v3` 根本不屬於 host，config 裡的 `Host ssh.dev.azure.com:v3` 永遠不會被任何 remote 對應到。

然而對 local 端的 remote repo 設定來說，這裡因為無法對應到 `alias-name`（多了 `:v3`），剛好 config 裡的 `HostName` 又誤設為 `dev.azure.com`，於是無論 `alias-name` 還是 `server.name` 都無法抓到，轉而改用久遠以前抓過的預設 `id_rsa` 這把 key（正好是前一天重設 GitHub key 時被覆蓋掉的內容）。

這裡把設定改成這樣：

```bash
#Azure
Host azure-host
 HostName ssh.dev.azure.com
 User git
 IdentityFile ~/.ssh/id_rsa_azure
 IdentitiesOnly yes
```

就能成功 access 了。

（注意：使用 alias 的話，既有 repo 的 remote 也要改成 alias，例如 `git remote set-url origin git@azure-host:v3/<org>/<project>/<repo>`；如果不想改 remote，也可以直接把 `Host` 設成 `ssh.dev.azure.com`。）

以 `ssh -vvv -T git@azure-host` 測試，可以看到以下 log：

```bash
debug1: Server accepts key: /Users/<user_name>/.ssh/id_rsa_azure RSA SHA256:<fingerprint> explicit agent
debug3: sign_and_send_pubkey: using publickey with RSA SHA256:<fingerprint>
debug3: sign_and_send_pubkey: signing using RSA SHA256:<fingerprint>
debug3: send packet: type 50
debug3: receive packet: type 52
Authenticated to ssh.dev.azure.com ([<server_ip>]:22) using "publickey".
```

表示有成功讀取 key、用 private key 簽章，並由設定在 Azure DevOps 上的 public key 驗證通過。
