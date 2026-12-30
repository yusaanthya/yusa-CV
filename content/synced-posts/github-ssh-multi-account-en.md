---
slug: github-ssh-multi-account-en
title: Switching Between Multiple GitHub Accounts over SSH
description: >-
  Using multiple SSH keys, ssh-agent, and ~/.ssh/config to switch between GitHub
  and Azure DevOps accounts on one computer, plus debugging notes from an Azure
  DevOps connection failure.
date: '2026-12-30'
tags:
  - Git
  - SSH
  - GitHub
  - Azure DevOps
published: true
lang: en
translationKey: github-ssh-multi-account
---



> These notes come from a HackMD note I wrote around June 2024, de-identified and republished here.

## Reference

[一台電腦使用多個 Git 帳號 (SSH 金鑰)](https://hackmd.io/@horus882/HJ2_JgGNO)

[如何在一台電腦使用多個 git 帳號](https://medium.com/@hyWang/%E5%A6%82%E4%BD%95%E5%9C%A8%E4%B8%80%E5%8F%B0%E9%9B%BB%E8%85%A6%E4%BD%BF%E7%94%A8%E5%A4%9A%E5%80%8Bgit%E5%B8%B3%E8%99%9F-907c8eadbabf)

[Github 配置 ssh key 的步驟（大白話＋包含原理解釋）](https://blog.csdn.net/weixin_42310154/article/details/118340458)

[How to setup SSH config：使用 SSH 設定檔簡化指令與連線網址](https://medium.com/%E6%B5%A6%E5%B3%B6%E5%A4%AA%E9%83%8E%E7%9A%84%E6%B0%B4%E6%97%8F%E7%BC%B8/how-to-setup-ssh-config-%E4%BD%BF%E7%94%A8-ssh-%E8%A8%AD%E5%AE%9A%E6%AA%94-74ad46f99818)

### 1. First, check the current SSH setup on the machine

```bash
~ ls -al ~/.ssh
```

You should normally see a listing like this:

```bash
-rw-------   1 <user_name>  <user_group>  2635 11 22  2022 id_rsa
-rw-r--r--@  1 <user_name>  <user_group>   596 11 22  2022 id_rsa.pub
```

### 2. Generate an SSH key for the account you want to keep separate

```bash
ssh-keygen -t rsa -C "<user_email>"
# would receive this commands, please input the file path value
Enter file in which to save the key (/Users/<user_name>/.ssh/id_rsa): /Users/<user_name>/.ssh/<ssh_management_name>
```

> GitHub currently recommends `ssh-keygen -t ed25519`; Azure DevOps only supports RSA, so the key for Azure DevOps needs `-t rsa`.

In this example, I chose `id_rsa_personal` as the filename for managing this key.

So I enter:

```bash
Enter file in which to save the key (/Users/<user_name>/.ssh/id_rsa): /Users/<user_name>/.ssh/id_rsa_personal
```

Next, it asks whether to enter a passphrase; leaving it blank keeps it empty.

On success, you'll see a message like this:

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

### 3. After that, check whether the new identification was added

```bash
-rw-------@  1 <user_name>  <user_group>  2635 11 22  2022 id_rsa
-rw-r--r--@  1 <user_name>  <user_group>   596 11 22  2022 id_rsa.pub
-rw-------@  1 <user_name>  <user_group>  2635 11 22  2022 id_rsa_personal
-rw-r--r--@  1 <user_name>  <user_group>   596 11 22  2022 id_rsa_personal.pub
```

### 4. Paste the public key into the version control service (GitHub, Azure DevOps, etc.)

> You can view the public keys by opening `~/.ssh/id_rsa.pub` and `~/.ssh/id_rsa_personal.pub`.

### 5. Next, add both the original default SSH key and the new key to ssh-agent

```bash
~ ssh-add ~/.ssh/id_rsa
~ ssh-add ~/.ssh/id_rsa_personal
```

You can check the keys that are already set up with the following command:

```bash
~ ssh-add -l

# If it worked, the format looks like this:
~ <key_length> <hash_values>:<fingerprint_1> <user_email_1> (RSA)
# For example:
# 3072 SHA256:<some_fingerprint_value> <user_email> (RSA)
```

And add the config:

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
> The Azure setup above is actually a faulty version (`HostName` should be `ssh.dev.azure.com`); see section 7 for the correct version.

> [!NOTE]
> If the ssh-agent setup gets messed up and you want to reset it, run the following command to clear it, then repeat step 5:
>
> ```bash
> ~ ssh-add -D
> ```

### 6. Test the connection

```bash
~ ssh -T git@github-personal
~ ssh -v -T git@github-personal #a somewhat more detailed connecting log
~ ssh -vvv -T git@github-personal #an even more detailed connecting log
```

If there are no issues, you can develop as usual!

### 7. Setting up the Azure DevOps SSH key

> [!NOTE]
> Updated 2024.06.26

Recently, while updating my Azure DevOps SSH key, I ran into some issues. Since I had already managed my GitHub SSH keys through ssh-agent, I wanted to do the same for Azure DevOps—and walked right into a trap TT

#### What happened

The day before this happened, I noticed that my GitHub setup had stopped working, so I went through the process again to generate a new key.
At step 2, since I figured Azure DevOps was already being managed through `~/.ssh/config`, I just ran the following command at first and went through the default flow:

```bash
~ ssh-keygen
```

Right after running it, I found that none of the repos I had pulled from Azure DevOps were accessible anymore:

```bash
remote: Public key authentication failed.
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
```

#### Debugging

Running `ssh -vvv -T git@ssh.dev.azure.com` shows it gets stuck at the following step:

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

I first thought it was a host configuration issue, so I looked up Microsoft's [official documentation](https://learn.microsoft.com/zh-tw/azure/devops/repos/git/use-ssh-keys-to-authenticate?view=azure-devops), only to find that its setup also assumes the default port 22. I haven't looked into it in depth, but I ruled it out as the cause for the time being.

So I checked the remote setting in the repo and compared it with the one in the config:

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

After reading up on it ([this article](https://medium.com/%E6%B5%A6%E5%B3%B6%E5%A4%AA%E9%83%8E%E7%9A%84%E6%B0%B4%E6%97%8F%E7%BC%B8/how-to-setup-ssh-config-%E4%BD%BF%E7%94%A8-ssh-%E8%A8%AD%E5%AE%9A%E6%AA%94-74ad46f99818)), I realized that these two never matched in the first place...!

The SSH config rules that article lays out look like this (excerpt):

```bash
Host alias-name                      # the alias name used to connect
HostName server.name                 # host domain or ip
Port port-number                     # the host's SSH port
IdentitiesOnly yes                   # use only the specified key
IdentityFile ~/.ssh/private_ssh_file # path to the pem or pub key
User user-name                       # (optional) username for the SSH login,
                                     #  not needed if you only connect for git
ForwardX11 yes                       # (optional) enable GUI forwarding
```

And the usual way to use it with git looks like this:

```bash
~ git clone alias-name:project.git
~ git clone user-name@alias-name:project.git
```

In my setup, `alias-name` = `ssh.dev.azure.com:v3` and `user-name` = `git`.

But a git address like `git@ssh.dev.azure.com:v3/<org>/<project>/<repo>` is split into host and path at the first `:`: the host is `ssh.dev.azure.com`, and `v3/<org>/<project>/<repo>` is the repo's path. That means `:v3` was never part of the host, and `Host ssh.dev.azure.com:v3` in the config can never be matched by any remote.

So for the local remote repo setting, `alias-name` couldn't be matched (because of the extra `:v3`), and `HostName` in the config happened to be misconfigured as `dev.azure.com`. As a result, neither `alias-name` nor `server.name` could be picked up, and SSH fell back to the default `id_rsa` key I had fetched long ago (which happened to have been overwritten the day before when I reset the GitHub key).

I changed the config to this:

```bash
#Azure
Host azure-host
 HostName ssh.dev.azure.com
 User git
 IdentityFile ~/.ssh/id_rsa_azure
 IdentitiesOnly yes
```

and access worked.

(Note: if you use an alias, you'll also need to update the remote of existing repos to use the alias, e.g., `git remote set-url origin git@azure-host:v3/<org>/<project>/<repo>`. If you'd rather not change the remote, you can just set `Host` to `ssh.dev.azure.com` instead.)

Testing with `ssh -vvv -T git@azure-host` shows the following log:

```bash
debug1: Server accepts key: /Users/<user_name>/.ssh/id_rsa_azure RSA SHA256:<fingerprint> explicit agent
debug3: sign_and_send_pubkey: using publickey with RSA SHA256:<fingerprint>
debug3: sign_and_send_pubkey: signing using RSA SHA256:<fingerprint>
debug3: send packet: type 50
debug3: receive packet: type 52
Authenticated to ssh.dev.azure.com ([<server_ip>]:22) using "publickey".
```

This means the key was read successfully, signed with the private key, and verified against the public key configured on Azure DevOps.
