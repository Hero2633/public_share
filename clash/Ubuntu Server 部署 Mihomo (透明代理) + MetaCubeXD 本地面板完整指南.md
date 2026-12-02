
**环境说明：**

- **操作系统**：Ubuntu 22.04 / 24.04 / 26.04 Server 等主流 systemd Linux（无图形界面）
- **系统架构**：`amd64` (`x86_64`) 与 `arm64` (`aarch64`)（手动安装示例以 `amd64` 为例；自动化脚本会自动识别架构）
- **权限要求**：普通用户需具备 `sudo` 权限（不强制全程使用 `root` 登录）
- **核心软件**：Mihomo (Clash Meta)
- **前端面板**：MetaCubeXD
- **核心功能**：全局透明代理 (TUN 模式)、本地 Web UI 控制、国内外流量自动分流。

---

**本教程只配置 TUN 模式，不配置系统代理！**

## 前置检查（普通用户必看）

在开始前，请先确认系统架构与基础工具已就绪：

```Bash
# 1. 确认系统架构（输出 x86_64 对应下文的 amd64；aarch64 对应 arm64）
uname -m

# 2. 检查/安装基础工具（自动化脚本额外需要 python3-yaml）
sudo apt update && sudo apt install -y curl wget tar gzip python3-yaml
```

---

# 第一部分：手动安装

适用于需要完全理解安装过程、或有特殊定制需求的用户。

## 一、安装 Mihomo 内核

**1. 下载并解压核心文件**

> **提示**：国内服务器直连 GitHub Release 下载常出现速度极慢或 0 字节卡死，**建议优先使用下方加速镜像命令**（也可替换为其他可用镜像站）。最新版本号请访问 [Mihomo Releases](https://github.com/MetaCubeX/mihomo/releases) 查询。

```Bash
# 方式一（推荐国内环境）：通过加速镜像下载
curl -fSL --connect-timeout 15 --max-time 180 \
  https://gh-proxy.org/https://github.com/MetaCubeX/mihomo/releases/download/v1.19.24/mihomo-linux-amd64-v1.19.24.gz \
  -o mihomo.gz

# 方式二（海外环境或镜像不可用时）：直连 GitHub 下载
# curl -fSL --connect-timeout 15 --max-time 180 \
#   https://github.com/MetaCubeX/mihomo/releases/download/v1.19.24/mihomo-linux-amd64-v1.19.24.gz \
#   -o mihomo.gz

# 解压文件（-f 避免目录已有同名文件时交互提示）
gunzip -f mihomo.gz

# 移动到系统可执行目录并赋权
sudo mv -f mihomo /usr/local/bin/mihomo
sudo chmod +x /usr/local/bin/mihomo

# 检查安装是否成功
mihomo -v
```

> **备选镜像**：如果 `gh-proxy.org` 不可用，可尝试 `https://ghfast.top/https://github.com/...` 或 `https://gh-proxy.com/https://github.com/...`。

## 二、配置 Systemd 后台服务

推荐使用以下命令直接写入服务配置（避免手动编辑粘贴时出错），也可以继续使用 `sudo nano /etc/systemd/system/mihomo.service` 手动编辑：

```Bash
sudo tee /etc/systemd/system/mihomo.service << 'EOF'
[Unit]
Description=mihomo Daemon, Another Clash Kernel.
After=network.target NetworkManager.service systemd-networkd.service iwd.service

[Service]
Type=simple
LimitNPROC=500
LimitNOFILE=1000000
CapabilityBoundingSet=CAP_NET_ADMIN CAP_NET_RAW CAP_NET_BIND_SERVICE CAP_SYS_TIME CAP_SYS_PTRACE CAP_DAC_READ_SEARCH CAP_DAC_OVERRIDE
AmbientCapabilities=CAP_NET_ADMIN CAP_NET_RAW CAP_NET_BIND_SERVICE CAP_SYS_TIME CAP_SYS_PTRACE CAP_DAC_READ_SEARCH CAP_DAC_OVERRIDE
Restart=always
ExecStartPre=/usr/bin/sleep 1s
ExecStart=/usr/local/bin/mihomo -d /etc/mihomo
ExecReload=/bin/kill -HUP $MAINPID

[Install]
WantedBy=multi-user.target
EOF
```

## 三、配置 Mihomo (`config.yaml`)

**1. 创建配置目录**

```Bash
sudo mkdir -p /etc/mihomo
```

**2. 下载主配置文件**

> **注意**：
> 1. `/etc/mihomo` 属于 `root`，普通用户下载时**必须加 `sudo`**，否则会报 `Permission denied`。
> 2. 必须携带 `-A "clash.meta"`，否则部分机场会返回 `404 Not Found` HTML 页面或纯 Base64 节点列表。
> 3. 订阅链接请用**单引号**包裹，防止其中的 `&`、`!` 等字符被 Shell 解析；加上 `-f` 参数可在 HTTP 404/500 时直接报错而不是把错误页面写入配置文件。

```Bash
sudo curl -fSL --max-time 30 -A "clash.meta" -o /etc/mihomo/config.yaml '你的订阅链接'

# 限制配置文件权限，保护节点密码与密钥
sudo chmod 600 /etc/mihomo/config.yaml

# 校验下载内容是否为有效的 YAML（应能看到 mixed-port、proxies 等字段，而不是 <html> 或一整行 Base64）
sudo head -n 20 /etc/mihomo/config.yaml
```

![](attachments/Ubuntu%20Server%20部署%20Mihomo%20(透明代理)%20+%20MetaCubeXD%20本地面板完整指南/file-20260326121136474.png)

注意**选择 Mihomo 内核**！不要选择"复制订阅"！

> 如果没有`选择Mihomo内核`这一个选项，可以直接从 Windows 下的 clash 软件中导出 yaml 文件，再上传到服务器：
> ![](attachments/Ubuntu%20Server%20部署%20Mihomo%20(透明代理)%20+%20MetaCubeXD%20本地面板完整指南/file-20260326121127178.png)
> 然后就会跳转到对应的 yaml 文件：
> ![](attachments/Ubuntu%20Server%20部署%20Mihomo%20(透明代理)%20+%20MetaCubeXD%20本地面板完整指南/file-20260326121104195.png)

**3. 修改 `config.yaml` 文件中的基础配置**

使用编辑器打开配置文件：

```Bash
sudo nano /etc/mihomo/config.yaml
```

> **重要提醒**：
> 1. 订阅文件中通常**已经自带** `external-controller`、`dns`、`sniffer` 等字段。修改时请**查找并替换**原有同名字段，**切勿直接复制粘贴到文件开头造成顶层字段重复**，否则会导致 YAML 解析失败或配置被覆盖！
> 2. Ubuntu 默认由 `systemd-resolved` 占用 `53` 端口，因此务必将 `dns.listen` 设为 `0.0.0.0:1053`（TUN 模式会通过 `dns-hijack` 自动劫持所有 `53` 端口 DNS 请求，无需占用 `53` 端口）。
> 3. 若订阅自带了完整的 `dns`（尤其是 `nameserver-policy`、`proxy-server-nameserver` 等机场专用解析规则），**强烈建议保留这些策略**，只需确保 `enable: true`、`listen: 0.0.0.0:1053`、`enhanced-mode: fake-ip`、`fake-ip-range: 198.18.0.1/16`。

以下为推荐的基础配置参考（`proxies`、`proxy-groups` 和 `rules` 请保留你订阅配置中的原有内容）：

```yaml
# 1. 开启外部控制台（方便后续看延迟和切节点）
# 安全提醒：若部署在公网/云服务器，建议改为 '127.0.0.1:9090' 并通过 SSH 端口转发访问，或在防火墙限制来源 IP
external-controller: '0.0.0.0:9090'
external-ui: /etc/mihomo/ui         # 指定前端面板文件路径，访问地址为 API地址/ui/
secret: '你的自定义密码'             # 必填！设置强密码防止他人控制你的代理

# 2. 开启 DNS 劫持（TUN 模式必须配合 DNS 劫持才能完美工作）
dns:
  enable: true
  listen: 0.0.0.0:1053              # 避开 Ubuntu systemd-resolved 占用的 53 端口
  ipv6: false
  enhanced-mode: fake-ip            # 强烈建议使用 fake-ip 模式，解析速度极快
  fake-ip-range: 198.18.0.1/16
  default-nameserver:               # 用于解析下方 DoT/DoH 上游 DNS 域名
    - 223.5.5.5
    - 119.29.29.29
  nameserver:                       # 若订阅已自带 nameserver / nameserver-policy / proxy-server-nameserver，建议保留订阅原有内容
    - 223.5.5.5
    - 114.114.114.114
    - tls://dns.alidns.com
  fake-ip-filter:
    - '*.lan'
    - '*.local'
    - '*.localhost'
    - 'time.*.com'
    - 'ntp.*.com'
    - '*.msftconnecttest.com'
    - '*.msftncsi.com'

# 3. 开启 TUN 模式核心配置
tun:
  enable: true
  stack: mixed                      # 网络栈，推荐 system 或 mixed
  dns-hijack:
    - any:53                        # 劫持所有 UDP/TCP 53 端口 DNS 请求
    - tcp://any:53
  auto-route: true                  # 自动设置全局路由，接管全部流量
  auto-detect-interface: true       # 自动识别出口网卡

# 4. 流量嗅探（从纯 IP 的网络包里提取真实域名，让分流规则不失效）
sniffer:
  enable: true
  force-dns-mapping: true
  parse-pure-ip: true
  override-destination: true
  sniff:
    HTTP:
      ports: [80, 8080-8880]
      override-destination: true
    TLS:
      ports: [443, 8443]
    QUIC:
      ports: [443, 8443]
```

> **密码设置提示**：建议使用字母和数字组合，避免使用 `'`、`"`、`:` 等特殊字符，以免 YAML 解析出错。

**端口说明**：
- `external-controller: 0.0.0.0:9090` - API 控制端口，用于局域网远程管理
- 访问面板时使用 `http://服务器IP:9090/ui/`

## 四、本地部署 MetaCubeXD 前端面板

为了避免因节点不通导致外部面板无法加载的问题，我们将 UI 部署在本地。

**1. 下载并解压面板资源**

```Bash
cd /etc/mihomo

# 方式一（推荐国内环境）：通过加速镜像下载最新编译版（版本号请从 MetaCubeXD Releases 获取）
sudo curl -fSL --connect-timeout 15 --max-time 180 \
  https://gh-proxy.org/https://github.com/MetaCubeX/metacubexd/releases/download/v1.246.3/compressed-dist.tgz \
  -o ui.tgz

# 方式二（海外环境或镜像不可用时）：直连下载
# sudo curl -fSL --connect-timeout 15 --max-time 180 \
#   https://github.com/MetaCubeX/metacubexd/releases/download/v1.246.3/compressed-dist.tgz \
#   -o ui.tgz

# 创建 ui 文件夹并解压
sudo mkdir -p ui
sudo tar -xzvf ui.tgz -C ui

# 清理压缩包
sudo rm -f ui.tgz
```

> **版本查询**：访问 [MetaCubeXD Releases](https://github.com/MetaCubeX/metacubexd/releases) 获取最新版本号。

**2. 修复权限与校验文件**

```Bash
sudo chown -R root:root /etc/mihomo/ui
sudo chmod -R 755 /etc/mihomo/ui

# 确认静态文件存在（MetaCubeXD 压缩包内通常包含 200.html、_nuxt 等文件）
ls -la /etc/mihomo/ui
```

## 五、启动并验证服务

**1. 预下载 GeoIP 数据库并测试配置语法**

首次运行 `mihomo -t` 或启动服务时，Mihomo 会自动下载 `geoip.metadb`（以及订阅中规则集）。如果国内网络直连下载缓慢或超时，建议先通过镜像预下载 `geoip.metadb`：

```Bash
# 可选但推荐（防止首次验证/启动因下载 GeoIP 卡住）
sudo curl -fSL --connect-timeout 15 --max-time 180 \
  https://gh-proxy.org/https://github.com/MetaCubeX/meta-rules-dat/releases/download/latest/geoip.metadb \
  -o /etc/mihomo/geoip.metadb

# 测试配置文件语法（极度常用！每次修改 config.yaml 后务必先执行）
sudo mihomo -d /etc/mihomo -t
# 预期输出：configuration file /etc/mihomo/config.yaml test is successful
```

**2. 重载 systemd 并启动服务**

```Bash
sudo systemctl daemon-reload
sudo systemctl enable mihomo  # 设置开机自启
sudo systemctl start mihomo   # 启动服务
sudo systemctl status mihomo --no-pager   # 查看运行状态
sudo journalctl -u mihomo -n 30 --no-pager # 检查启动日志是否有端口冲突或报错
```

## 六、访问控制台与日常测试

**1. 访问面板**

在同局域网的浏览器中打开（注意结尾的 `/` 不可省略）：

👉 **`http://你的服务器IP:9090/ui/`**

- **API Base URL**: `http://你的服务器IP:9090`
- **Secret**: 你在 `config.yaml` 中设置的密码

> 若局域网无法访问面板，请确认已放行 9090 端口（如开启了 UFW：`sudo ufw allow 9090/tcp`）。

**2. 测速并切换可用节点（首次必看）**

进入面板后，请先点击左侧 **「代理」** 页面 → 点击右上角或分组旁的 **测速按钮**，确认并切换到一个**绿色低延迟可用节点**（部分机场订阅默认选中的第一个节点可能是公告占位节点或已失效节点，直接测试可能会超时）。

**3. 连通性测试命令**

```Bash
# 验证直连 (应返回国内 IP)
curl cip.cc

# 验证代理 (应返回海外节点 IP)
curl ifconfig.me
# 或测试海外 HTTPS 连通性
curl -I https://www.google.com
```

---

# 第二部分：自动化安装 (mihomo-manager)

使用一键化管理脚本，自动完成安装、更新、卸载等操作。脚本位于 `scripts/mihomo-manager.sh`。

## 一、获取脚本与安装依赖

服务器**无代理**时，可用以下任一方式将 `scripts/mihomo-manager.sh` 和 `conf/merge.yaml` 放到服务器上（两者需保持同级目录结构）：

**方式一：直接在无代理服务器上通过加速镜像下载（推荐）**

```Bash
mkdir -p ~/clash/scripts ~/clash/conf
cd ~/clash

# 下载管理脚本与默认合并配置
curl -fSL --connect-timeout 15 --max-time 60 \
  https://gh-proxy.org/https://raw.githubusercontent.com/Hero2633/public_share/main/clash/scripts/mihomo-manager.sh \
  -o scripts/mihomo-manager.sh

curl -fSL --connect-timeout 15 --max-time 60 \
  https://gh-proxy.org/https://raw.githubusercontent.com/Hero2633/public_share/main/clash/conf/merge.yaml \
  -o conf/merge.yaml
```

**方式二：从已有仓库的本地电脑上传到服务器**

```Bash
# 在本地电脑终端执行（将用户名和服务器IP替换为实际值）
scp -r clash/ 你的用户名@服务器IP:~/
```

进入 `clash/` 目录后安装依赖并赋予脚本执行权限：

```Bash
cd ~/clash

# 安装 YAML 解析依赖（Ubuntu/Debian 默认自带 python3，补充 python3-yaml 即可）
sudo apt update && sudo apt install -y python3-yaml curl tar gzip

# 赋予执行权限
chmod +x scripts/mihomo-manager.sh
```

## 二、脚本功能介绍

| 功能 | 说明 |
|------|------|
| `--install, -i` | 安装 Mihomo 和 MetaCubeXD（支持订阅链接或本地配置文件） |
| `--update, -u` | 更新到最新版本或指定版本 |
| `--uninstall` | 完全卸载 Mihomo 和所有配置 |
| `--version, -V` | 显示当前安装的版本信息 |
| `--check, -c` | 检查是否有新版本可用 |
| `--proxy, -p` | 指定代理地址（格式：端口 或 IP:端口） |
| `--verbose` | 显示详细执行过程 |
| `--quiet` | 静默模式（只显示错误） |
| `--help, -h` | 显示帮助信息 |

## 三、使用方法

### 1. 安装 Mihomo 和 MetaCubeXD

**使用本地配置文件安装：**

```Bash
# 配置文件可以是任意路径
sudo ./scripts/mihomo-manager.sh --install -i /path/to/your/config.yaml
```

**使用订阅链接安装（请用单引号包裹链接）：**

```Bash
sudo ./scripts/mihomo-manager.sh --install -i 'https://你的订阅链接'
```

**安装过程说明：**

脚本会自动执行以下步骤：
1. 检查系统环境与架构（自动识别 `x86_64` / `aarch64` 并映射为 `amd64` / `arm64`，检查 `python3-yaml`）
2. 查询最新版本并与已安装版本对比（若无代理环境下 GitHub 版本查询受阻，自动回退到内置稳定版本 `v1.19.24` / `v1.246.3`）
3. 若组件已是最新，仅更新配置并重启服务；若需要更新则备份旧版本
4. 下载资源（自动按 `gh-proxy.org` -> `ghfast.top` -> `gh-proxy.com` -> 直连顺序回退）
5. 使用 `-A "clash.meta"` 获取并校验订阅 YAML（防止 404 HTML 或 Base64 静默写入）
6. 智能合并配置（应用 `conf/merge.yaml` 中的 `tun`、防冲突 `dns.listen: 0.0.0.0:1053` 和面板配置，同时保留订阅中的节点与 `nameserver-policy` 等高级 DNS 策略）
7. 预下载 GeoIP 数据库、配置 systemd 并启动服务
8. 清理临时备份文件

> **重要安全与使用提醒**：
> 1. 脚本安装完成后会使用默认面板密码 `mihomo2024`，请第一时间修改 `/etc/mihomo/config.yaml` 中的 `secret` 字段并执行 `sudo systemctl restart mihomo`。
> 2. 测试代理前请先访问面板 `http://服务器IP:9090/ui/` → **「代理」**页测速并切换到一个绿色低延迟可用节点。

**安装完成后，脚本会显示：**

```
========================================
  安装完成！
========================================

  Mihomo 版本:     Mihomo Meta v1.19.24 ...
  MetaCubeXD 版本: v1.246.3

  配置文件:        /etc/mihomo/config.yaml (权限 600)
  面板地址:        http://192.168.1.100:9090/ui/
  面板默认密码:    mihomo2024 (安全提醒：请尽快修改！)
  修改密码方法:    编辑 /etc/mihomo/config.yaml 中的 secret 字段后执行 sudo systemctl restart mihomo

  首次使用提示:
    请先打开面板进入「代理」页点击测速，切换至绿色低延迟可用节点，再测试连通性！

  测试命令:
    直连测试: curl cip.cc
    代理测试: curl ifconfig.me 或 curl -I https://www.google.com

========================================
```

### 2. 更新 Mihomo 和 MetaCubeXD

**更新到最新版本：**

```Bash
sudo ./scripts/mihomo-manager.sh --update
```

**更新到指定版本：**

```Bash
sudo ./scripts/mihomo-manager.sh --update -v v1.19.22
```

**更新过程说明：**

脚本会自动执行以下步骤：
1. 获取最新版本信息
2. 检查是否需要更新（已是最新则跳过）
3. 备份配置文件
4. 下载所有资源（Mihomo 和 MetaCubeXD）
5. 停止 Mihomo 服务
6. 替换内核文件和面板文件
7. 重启服务

> 更新失败时会自动回滚到更新前的状态。

**更新完成后，脚本会显示：**

```
========================================
  更新完成！
========================================

  Mihomo:     v1.19.22 -> v1.19.24
  MetaCubeXD: v1.241.3 -> v1.246.3

  请在浏览器按 Ctrl+F5 强制刷新面板缓存
========================================
```

### 3. 卸载 Mihomo 和 MetaCubeXD

```Bash
sudo ./scripts/mihomo-manager.sh --uninstall
```

**卸载过程说明：**

脚本会直接执行卸载，不做备份。卸载步骤：
1. 停止 Mihomo 服务
2. 禁用 systemd 服务
3. 删除服务文件
4. 删除 Mihomo 可执行文件
5. 删除配置目录
6. 清理缓存文件

### 4. 检查版本更新

```Bash
./scripts/mihomo-manager.sh --check
```

**输出示例：**

```
[INFO] 检查最新版本...

组件            当前版本        最新版本        状态
--------------------------------------------------------
Mihomo         v1.19.24        v1.19.24        已是最新
MetaCubeXD     v1.246.3        v1.246.3        已是最新
```

### 5. 查看版本信息

```Bash
./scripts/mihomo-manager.sh --version
```

**输出示例：**

```
mihomo-manager: 1.1.0
Mihomo:         v1.19.24
MetaCubeXD:     v1.246.3
```

## 四、使用代理

如果网络环境需要代理才能访问 GitHub，可以使用 `--proxy` 参数指定代理地址：

**使用本地代理（只指定端口）：**

```Bash
# 使用本地 7890 端口的代理
sudo ./scripts/mihomo-manager.sh --update --proxy 7890

# 检查更新时使用代理
./scripts/mihomo-manager.sh --check --proxy 7890
```

**使用远程代理（指定 IP 和端口）：**

```Bash
# 使用远程代理服务器
sudo ./scripts/mihomo-manager.sh --update --proxy 192.168.1.100:7890
```

**代理说明：**
- 支持 HTTP 和 SOCKS5 代理协议
- 代理地址格式：`端口` 或 `IP:端口`
- 脚本会自动检测本地 Mihomo 代理，也可手动指定

## 五、参数说明

| 参数 | 说明 |
|------|------|
| `--install, -i <url\|file.yaml>` | 安装 Mihomo 和 MetaCubeXD |
| `--update, -u` | 更新到最新版本 |
| `--update, -u -v <version>` | 更新到指定版本（如 `v1.19.22`） |
| `--uninstall` | 完全卸载 |
| `--version, -V` | 显示版本信息 |
| `--check, -c` | 检查是否有新版本 |
| `--proxy, -p <port\|host:port>` | 指定代理地址 |
| `--verbose` | 显示详细执行过程 |
| `--quiet` | 静默模式（只显示错误） |
| `--help, -h` | 显示帮助信息 |

## 六、故障排除

### 1. 脚本无法运行或提示缺少 YAML 依赖

```Bash
# 检查脚本权限
ls -la scripts/mihomo-manager.sh

# 如果没有执行权限，添加权限
chmod +x scripts/mihomo-manager.sh

# 若提示缺少 PyYAML / yq，安装 python3-yaml 即可
sudo apt update && sudo apt install -y python3-yaml
```

### 2. 下载失败或订阅校验失败

- **GitHub 下载失败/卡住**：脚本内置了 `gh-proxy.org`、`ghfast.top`、`gh-proxy.com` 多镜像自动回退；若全部不可用，请使用 `--proxy` 指定可用代理。
- **订阅返回 HTML 404 或非 YAML**：请检查订阅链接是否被单引号包裹、是否支持 Clash Meta / Mihomo 格式；若机场仅提供通用订阅，建议在本地 Clash 客户端导入后导出 `.yaml` 文件，改用 `-i /path/to/config.yaml` 安装。

### 3. 服务启动后日志报 `bind: address already in use`（53 端口冲突）

Ubuntu 默认开启 `systemd-resolved` 监听 `127.0.0.53:53`。请检查 `/etc/mihomo/config.yaml` 中的 `dns.listen`，确保其为 `0.0.0.0:1053`（而非 `0.0.0.0:53`），然后重启服务：

```Bash
sudo systemctl restart mihomo
sudo journalctl -u mihomo -n 20 --no-pager
```

### 4. 更新时代理不可用

脚本会自动检测当前运行的 Mihomo 代理，并使用它下载更新资源。如果代理不可用，脚本会回退到镜像/直连下载。

### 5. 安装后无法访问面板

```Bash
# 检查 Mihomo 服务状态
sudo systemctl status mihomo --no-pager

# 检查配置文件语法
sudo mihomo -d /etc/mihomo -t

# 检查防火墙设置（若开启 UFW 需放行 9090）
sudo ufw status
sudo ufw allow 9090/tcp
```

### 6. 查看详细日志

```Bash
# 查看 Mihomo 服务日志
sudo journalctl -u mihomo -f

# 使用 --verbose 查看脚本详细执行过程
sudo ./scripts/mihomo-manager.sh --install -i config.yaml --verbose
```

## 七、配置文件位置

| 文件 | 说明 |
|------|------|
| `scripts/mihomo-manager.sh` | 管理脚本 |
| `conf/merge.yaml` | 默认合并配置（TUN、1053 DNS、sniffer 等） |
| `/usr/local/bin/mihomo` | Mihomo 可执行文件 |
| `/etc/mihomo/config.yaml` | Mihomo 运行配置文件（权限 600） |
| `/etc/mihomo/ui/` | MetaCubeXD 前端面板文件 |
| `/etc/systemd/system/mihomo.service` | systemd 服务文件 |

## 八、备份与恢复

**自动备份：**

脚本在更新前会自动备份配置文件到 `/tmp/mihomo-backup-YYYYMMDDHHMMSS/` 目录，更新成功后自动删除。

**手动备份：**

```Bash
sudo cp -r /etc/mihomo ~/mihomo-backup-$(date +%Y%m%d%H%M%S)
```

**恢复配置：**

```Bash
# 停止服务
sudo systemctl stop mihomo

# 恢复配置文件
sudo cp -r ~/mihomo-backup-YYYYMMDDHHMMSS/config.yaml /etc/mihomo/

# 验证配置
sudo mihomo -d /etc/mihomo -t

# 重启服务
sudo systemctl restart mihomo
```
