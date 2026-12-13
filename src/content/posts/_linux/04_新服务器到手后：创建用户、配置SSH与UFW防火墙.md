---
id: 01NHWJADQE54
title: 新服务器到手后：创建用户、配置SSH与UFW防火墙
description: 以Debian和Ubuntu为例，记录新VPS的普通用户与sudo配置、SSH密钥认证、禁用root远程登录、UFW防火墙及SSH端口调整流程
author: Daguo
pubDatetime: 2026-12-13T15:29:17+08:00
series: Linux
draft: false
tags:
  - Linux
  - VPS
  - SSH
  - UFW
---

新服务器到手，通常会拿到一个IP地址，以及root密码或初始SSH密钥。在安装网站、面板等应用之前，可以先把日常登录账号、SSH认证和防火墙配置好。

这篇文章把这些初始化操作整理到一起，以Debian/Ubuntu为例：先创建普通用户并配置sudo，再设置SSH密钥登录、关闭root远程登录和密码认证，最后通过UFW管理开放端口。

## 1. 连接服务器，更新系统

在本地终端通过SSH连接服务器：

```bash
ssh root@203.0.113.10
```

这里的`203.0.113.10`替换为服务器的实际IP。SSH默认连接22端口，如果服务商提供了其他端口，可以通过`-p`指定，例如`ssh -p 2222 root@服务器IP`。

> 也可以使用图形化SSH客户端连接。开始前先确认能通过服务商网页控制台进入系统，以便SSH配置失误时恢复访问。

首次连接时，SSH会显示服务器的主机密钥指纹。与服务商控制台提供的指纹核对后，输入`yes`保存，再输入root密码即可登录。终端输入密码时不会显示字符，正常输入后按回车即可。

![首次SSH连接时核对主机指纹并使用root密码登录](https://dg-typora.oss-cn-chengdu.aliyuncs.com/image-20261213143501408.png)

连接成功后，在服务器上更新软件并安装后面需要的工具：

```bash
apt update
apt full-upgrade
apt install sudo vim ufw
```

`apt update`更新软件包索引，`apt full-upgrade`升级系统并可能安装或移除依赖包，确认变更列表后再继续；升级内核后可能需要重启，建议先完成重启并重新登录，再进行后续配置。`vim`用于编辑配置文件。如果服务商提供的是`ubuntu`或`debian`这样的普通账号，使用该账号登录，并在上述管理命令前加上`sudo`。`ufw`为防火墙工具。

后面修改SSH和防火墙时，保留当前连接，另外打开一个终端测试新配置，确认可以登录后再关闭旧连接。

## 2. 创建普通用户，配置sudo

### 2.1 使用adduser创建用户

平时使用普通用户登录，需要管理权限时再执行sudo，不必一直停留在root账号下。

在服务器的root终端创建用户`daguo`，并加入sudo组：

```bash
adduser daguo
usermod -aG sudo daguo
```

`adduser`会创建用户和家目录`/home/daguo`，并提示设置密码。姓名、电话等信息可以直接回车留空。这里设置的用户密码，后面执行sudo时也会用到。

`usermod`中的`-G sudo`指定附加组，`-a`表示追加，保留用户原有的组成员关系。在Debian/Ubuntu的标准配置中，sudo组成员可以通过sudo执行管理员命令，相关说明见[Ubuntu用户管理文档](https://documentation.ubuntu.com/server/how-to/security/user-management/)。

![使用adduser创建daguo用户并通过usermod加入sudo组](https://dg-typora.oss-cn-chengdu.aliyuncs.com/image-20261213150120735.png)

切换到新用户，测试sudo：

```bash
su - daguo
sudo whoami
```

输入`daguo`的密码后，输出`root`就说明提权成功。执行`exit`可以回到原来的root会话。

![切换到daguo用户后执行sudo whoami，输出root](https://dg-typora.oss-cn-chengdu.aliyuncs.com/image-20261213150213748.png)

### 2.2 配置免密sudo (可选)

默认情况下，sudo会要求输入当前用户的密码。如果希望个人管理账号执行sudo时不再输入密码，可以添加一份独立规则；保留密码验证则跳过这一小节。

在root终端中，通过`visudo`编辑规则文件：

```bash
visudo -f /etc/sudoers.d/daguo
```

写入以下内容并保存：

```sudoers
daguo ALL=(ALL:ALL) NOPASSWD: ALL
```

这条规则允许`daguo`无须密码执行任意sudo命令，也意味着该账号一旦被控制，就可以直接提权。

设置文件权限并检查配置：

```bash
chmod 0440 /etc/sudoers.d/daguo
visudo -c
```

检查通过后，在`daguo`的会话中执行：

```bash
sudo -k
sudo -n whoami
```

`sudo -k`清除已有的认证缓存，`sudo -n whoami`应直接输出`root`。

以后想恢复密码验证，删除这份规则并检查配置即可：

```bash
sudo rm /etc/sudoers.d/daguo
sudo visudo -c
```

## 3. 生成SSH密钥，上传公钥

SSH密钥登录使用一对密钥：私钥保存在本地电脑，公钥放到服务器。连接时由客户端使用私钥完成认证，不再发送服务器账号密码。

### 3.1 在本地生成密钥

在本地电脑的终端执行，Windows PowerShell、Linux和macOS终端都可以使用：

```bash
ssh-keygen -t ed25519 -C "daguo"
```

`-t ed25519`指定密钥类型，`-C`添加一段便于识别的备注。生成过程中会询问：

- 保存位置：回车使用默认路径`~/.ssh/id_ed25519`；如果提示文件已存在，不要覆盖仍在使用的私钥，可以取消生成并复用原密钥，或换一个文件名。使用其他文件名时，后续上传和登录命令中的路径也要同步修改
- 私钥口令：用于保护本地私钥，建议设置；之后连接时可能需要输入该口令，也可以通过本地SSH代理缓存

生成后会得到两个文件：`id_ed25519`是私钥，留在本地；`id_ed25519.pub`是公钥，接下来上传这一份。

### 3.2 通过ssh-copy-id上传公钥

Linux/macOS上可以使用`ssh-copy-id`，通过当前的账号密码或其他可用认证方式上传公钥。在本地执行：

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub daguo@203.0.113.10
```

输入`daguo`的服务器密码后，工具会把公钥追加到该用户的`~/.ssh/authorized_keys`。SSH使用其他端口时，加上`-p 端口号`。

如果本地没有`ssh-copy-id`，例如使用Windows自带的OpenSSH，或者服务器只允许初始账号登录，可以通过下面的方式手动添加公钥。两种方式选一种即可。

### 3.3 手动添加公钥

先在本地查看公钥。Linux/macOS执行：

```bash
cat ~/.ssh/id_ed25519.pub
```

Windows PowerShell执行：

```powershell
Get-Content "$HOME\.ssh\id_ed25519.pub"
```

复制输出中以`ssh-ed25519`开头的完整一行，然后回到服务器的root终端，创建目录和授权文件：

```bash
mkdir -p /home/daguo/.ssh
vim /home/daguo/.ssh/authorized_keys
```

将公钥粘贴进去，一把公钥占一行。如果文件里已有其他公钥，就另起一行添加。

在Vim中，先按`i`进入插入模式并粘贴公钥，再按`Esc`返回普通模式，输入`:wq`并回车保存退出。随后设置文件所属用户和权限：

```bash
chown -R daguo:daguo /home/daguo/.ssh
chmod 700 /home/daguo/.ssh
chmod 600 /home/daguo/.ssh/authorized_keys
```

`.ssh`目录和授权文件只允许所属用户访问、修改，SSH也会检查这些权限。密钥配置可参考[Ubuntu OpenSSH文档](https://documentation.ubuntu.com/server/how-to/security/openssh-server/)。

### 3.4 使用密钥连接服务器

在本地新开一个终端，使用刚才的私钥连接：

```bash
ssh -i ~/.ssh/id_ed25519 -o PreferredAuthentications=publickey daguo@203.0.113.10
```

`-i`指定私钥文件，`PreferredAuthentications=publickey`让这次连接使用公钥认证。私钥设置了口令时，输入的是本地私钥口令，不是服务器用户密码。

登录成功后执行`sudo whoami`，确认普通用户和sudo都能正常使用，就可以继续修改SSH认证配置。

## 4. 配置SSH，关闭root登录和密码认证

SSH服务端的主配置文件是`/etc/ssh/sshd_config`，也可以通过`/etc/ssh/sshd_config.d/`目录中的文件拆分配置。下面两种方式选一种即可，后续命令均在服务器的`daguo`会话中执行。

### 4.1 直接修改主配置文件

先备份，再编辑主配置：

```bash
sudo cp -a /etc/ssh/sshd_config /etc/ssh/sshd_config.bak
sudo vim /etc/ssh/sshd_config
```

在文件顶部、`Include`和`Match`之前添加以下设置：

```text
PubkeyAuthentication yes
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
```

各项含义如下：

| 配置                              | 作用                                           |
| --------------------------------- | ---------------------------------------------- |
| `PubkeyAuthentication yes`        | 启用公钥认证                                   |
| `PermitRootLogin no`              | 禁止root通过SSH登录                            |
| `PasswordAuthentication no`       | 关闭SSH密码认证                                |
| `KbdInteractiveAuthentication no` | 关闭键盘交互认证，避免通过这一方式输入密码登录 |

这些设置针对普通的密钥登录场景；使用SSH交互式多因素认证时，需要保留对应的认证方式。关闭root的SSH入口后，仍然可以通过普通用户执行sudo。

### 4.2 在sshd_config.d目录中新建配置（推荐）

如果希望把自己的设置单独放在一个文件里，可以使用`.d`目录，后续查看和调整更集中。

先打开主配置文件，确认全局区域有下面这一行，并且位于其他相关设置之前：

```text
Include /etc/ssh/sshd_config.d/*.conf
```

`Include`会载入该目录下所有以`.conf`结尾的配置文件。然后新建自己的文件：

```bash
sudo mkdir -p /etc/ssh/sshd_config.d
sudo vim /etc/ssh/sshd_config.d/00-local.conf
```

写入与主配置方式相同的四项设置：

```text
PubkeyAuthentication yes
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
```

对于这里的单值选项，OpenSSH通常使用先读取到的值。配置片段按文件名排序加载，`00-local.conf`是为了让自己的配置排在常见的`50-cloud-init.conf`等文件前面；如果还有更早的文件设置了相同选项，应一并整理。主配置中位于`Include`之前的设置也会先被读取，并不是文件名数字越大优先级越高，详见[官方配置说明](https://documentation.ubuntu.com/server/how-to/security/openssh-server/)。

### 4.3 检查配置并重载服务

保存后先检查语法：

```bash
sudo /usr/sbin/sshd -t
```

没有输出表示语法检查通过。还可以检查配置解析后的值：

```bash
sudo /usr/sbin/sshd -T | grep -E '^(pubkeyauthentication|permitrootlogin|passwordauthentication|kbdinteractiveauthentication) '
```

预期分别为`yes`、`no`、`no`、`no`。如果配置中存在`Match`条件块，还需使用`sshd -T -C user=daguo,addr=客户端公网IP,host=客户端主机名`核对对应连接的有效配置；其中IP和主机名替换为实际值。语法通过不代表认证一定符合预期，仍需在新终端测试。

然后重载SSH服务并查看状态：

```bash
sudo systemctl reload ssh
sudo systemctl status ssh --no-pager
```

服务状态应保持`active (running)`。现在从本地新开终端，用前面的密钥命令重新登录`daguo`。

还可以分别测试root和密码登录：

```bash
# 测试root登录
ssh root@203.0.113.10

# 测试普通用户的密码与键盘交互认证
ssh -o PubkeyAuthentication=no -o PreferredAuthentications=password,keyboard-interactive daguo@203.0.113.10
```

这两次应提示认证被拒绝，而`daguo`的密钥登录保持正常。

## 5. 使用UFW管理防火墙

UFW用于管理服务器的主机防火墙。个人服务器通常采用“默认拒绝入站、允许出站，再按需开放端口”的方式，命令说明可参考[Ubuntu防火墙文档](https://documentation.ubuntu.com/server/how-to/security/firewalls/)。

### 5.1 放行SSH，启用防火墙

先放行当前的SSH端口，再启用防火墙：

```bash
sudo ufw allow 22/tcp
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
sudo ufw status verbose
```

这里的22替换为当前实际使用的SSH端口。启用时输入`y`确认，最后应看到状态为`active`，以及SSH端口的`ALLOW`规则。启用后，从本地新开终端测试一次连接。

如果服务商还有安全组或防火墙面板，也要在那里放行相同端口；服务器有公网IPv6时，确认`/etc/default/ufw`启用了`IPV6=yes`，并在状态中检查对应的`(v6)`规则。

### 5.2 开放和删除业务端口

后面部署网站，需要HTTP和HTTPS时，开放对应TCP端口：

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

如果应用需要UDP端口，就指定`udp`。例如开放51820端口：

```bash
sudo ufw allow 51820/udp
```

不再使用某个服务时，可以删除对应规则。下面以删除HTTP放行为例：

```bash
sudo ufw delete allow 80/tcp
sudo ufw status numbered
```

`status numbered`会显示规则编号，也可以用`sudo ufw delete 编号`删除指定规则。每删除一条后重新查看编号，再继续操作。

如果后续使用Docker发布端口，不要认为UFW的入站规则一定能限制容器流量：Docker发布的端口可能绕过UFW规则，需要额外核对端口绑定地址与容器防火墙策略，Docker与UFW的配合方式见[Docker官方说明](https://docs.docker.com/engine/network/packet-filtering-firewalls/#docker-and-ufw)。

## 6. 修改SSH端口与配置连接别名

### 6.1 修改SSH端口

修改端口可以减少针对22端口的扫描噪声，保留22也不影响前面的密钥认证配置。下面以改为26547为例。

先在服务商安全组和UFW中放行新端口：

```bash
sudo ufw allow 26547/tcp
```

在前面选定的SSH配置文件中设置两个监听端口，暂时保留22。若当前实际端口不是22，下面的旧端口设置和防火墙命令均替换为当前端口：

```text
Port 22
Port 26547
```

检查配置、重载服务并查看监听端口：

```bash
sudo /usr/sbin/sshd -t
sudo systemctl reload ssh
sudo ss -lntp
```

本节仅适用于由`ssh.service`直接管理监听端口的环境。改动前可通过`sudo systemctl is-active ssh.socket`检查：如果输出`active`，表示启用了套接字监听，不要直接照搬本节的重载步骤。此时应先按对应Ubuntu版本的说明调整`ssh.socket`监听配置，再确认新端口可用；不确定时保留原端口，仅完成前面的密钥认证与访问控制即可。

在监听列表中确认26547已经出现，然后从本地连接：

```bash
ssh -p 26547 -i ~/.ssh/id_ed25519 daguo@203.0.113.10
```

`-p`指定服务器的SSH端口。新端口登录正常后，删除配置中的`Port 22`，再次检查配置并重载服务。检查所有配置片段，避免其他文件仍声明旧端口；通过`sudo ss -lntp`确认最终仅监听所需端口，并再次测试新端口登录，然后移除UFW和服务商安全组中旧端口的放行规则：

```bash
sudo ufw delete allow 22/tcp
sudo ufw status
```

### 6.2 配置本地SSH别名

IP、用户名、端口和密钥路径可以保存在本地SSH配置里，之后用一个别名连接。

编辑本地`~/.ssh/config`，Windows对应用户目录下的`.ssh\config`，添加：

```sshconfig
Host my-vps
    HostName 203.0.113.10
    User daguo
    Port 26547
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
```

`Host`是连接别名，`HostName`填写实际IP，`User`指定登录用户，`Port`填写最终使用的端口。没有改端口就填22，`IdentityFile`填写本地私钥路径。

以后在本地执行：

```bash
ssh my-vps
```

SSH就会读取这组配置连接服务器。

## 7. 后续维护

初始化完成后，平时主要关注系统更新、SSH登录日志，以及新增应用开放了哪些端口。

在服务器上更新软件：

```bash
sudo apt update
sudo apt upgrade
```

查看当天的SSH服务日志：

```bash
sudo journalctl -u ssh --since today --no-pager
```

查看监听端口和防火墙规则：

```bash
sudo ss -lntup
sudo ufw status numbered
```

更换电脑或轮换密钥时，先把新公钥加入`authorized_keys`，测试新密钥登录成功，再移除旧公钥。私钥留在本地并做好备份；如果SSH配置出错导致无法连接，可以通过服务商网页控制台进入系统修改。

到这里，日常管理就可以使用`daguo`账号和SSH密钥，需要管理员权限时再执行sudo；对外开放的端口则通过UFW按服务需要添加。后面部署应用时，沿用这套账号和端口管理方式即可。
