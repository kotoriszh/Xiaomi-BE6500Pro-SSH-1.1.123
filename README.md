# 小米 BE6500 Pro（RD08）DDNS 命令注入提权

![firmware](https://img.shields.io/badge/firmware-1.1.123-blue)
![device](https://img.shields.io/badge/device-BE6500_Pro-orange)
![type](https://img.shields.io/badge/type-admin_to_root-red)

**Xiaomi BE6500 Pro（RD08）**，固件 **1.1.123** ，获取 root 权限，并启动SSH 服务。

后台 `ddns_add` 接口的 `password` 字段被原样写入 uci，随后由 root 身份的 DDNS updater 拼接到 `curl` 命令行中。拼接位置位于单引号内部，注入一个 `'` 即可闭合引号，使后续字节成为 curl 自身的参数，形成 root 权限下的任意文件写。写入 `/etc/crontabs/root` 后重启，可获得持久化的 root shell。

---
建议BE6500Pro优先使用 https://github.com/m1racle1217/miwifi-ssh-unlock 这个方案获取SSH, 仅在链 B被修复的情况下, 考虑使用本仓库内容
---

## 概述

| 项 | 值 |
|---|---|
| 型号 / 固件 | BE6500 Pro / RD08 / 1.1.123（`CHANNEL=release`） |
| 平台 | Qualcomm IPQ5332，aarch64，Linux 5.4.213 |
| 组件 | `xqnetwork/ddns_add` → `XQDDNS` → `/usr/lib/ddns/update_*_com.sh` |
| 类型 | 已认证（Web 管理员）→ root 本地提权 |
| 前提 | 后台管理员口令；非未授权漏洞 |
| 结果 | root 任意文件写 → crontab → root shell，重启后自动恢复 |

## 需要什么

| 项目 | 要求 |
|---|---|
| 路由器 | 小米 BE6500 Pro（RD08），固件 **1.1.123**，已初始化、后台可登录 |
| 测试主机 | macOS / Linux / Windows，Python 3.8+，仅用标准库，无需第三方包 |
| 网络 | 主机与路由器在**同一 LAN**；主机可访问路由器 Web；**路由器可反向访问主机的 TCP 8080** |
| 凭据 | 后台管理员口令 |
| 不需要 | 拆机、串口/TTL、刷固件、降级、root 权限；也不需要手机 |

网络侧的两个约束容易忽略：

1. 路由器必须能主动连到测试主机（payload 由路由器拉取）。若路由器开了「访客网络隔离」或主机的防火墙拦截入站 8080，payload 不会被拉取；
2. 若主机与路由器不同网段（例如主机的有线和无线分属两段），需要先确认路由可达。有线连接通常比 Wi-Fi 更稳定。

脚本本身不绑定固定网段：`--host` 填后台地址即可，payload 回调地址按「到该地址的路由」自动选取；多网卡或开了 VPN 时用 `--listen <本机IP>` 显式指定。

## 步骤

**1. 接入并确认地址**

主机接入路由器 LAN，确认能打开后台。记录路由器地址（默认 `192.168.31.1`）与主机在该网段的 IP。

**2. 只读检查（可选）**

确认设备存在该接口，不做任何修改：

```bash
python3 exploit/ddns_rce.py --host <ROUTER_IP> --password '<ADMIN_PASSWORD>' --check
```

返回 `{"code":0,...}` 表示存在 `ddnsv2` 接口；若为 `404`，该固件不含此功能。

**3. 执行利用**

```bash
python3 exploit/ddns_rce.py \
    --host <ROUTER_IP> \
    --password '<ADMIN_PASSWORD>' \
    --root-password '<ROOT_PASSWORD>'
```

脚本依次完成：登录获取 stok → 清理旧 ddns 段 → 调用 `ddns_add` 注入 → 在 `<LH>:8080` 启动 payload 服务 → 请求重启 → 轮询 22 端口。默认端口可用 `--port` 修改，绑定地址可用`--listen` 指定。

**4. 等待重启**

重启期间设备离线约 1–2 分钟，22 端口通常在 60–120 秒内开放。脚本会打印进度。

**5. 登录并验证**

```bash
ssh root@<ROUTER_IP>          # 口令为第 3 步设置的 <ROOT_PASSWORD>
id                            # 期望 uid=0(root)
```

## 关键参数

脚本已封装下列取值；手工构造请求时需保持一致。

| 参数 | 取值 | 说明 |
|---|---|---|
| `id` | `8` | cloudflare，对应 `update_cloudflare_com_v4.sh` |
| `username` | `Bearer` | 最短路径；取其他值时进入 `X-Auth-Email/Key` 分支，同样可注入 |
| `wanindex` | `WAN1` | 字符串；取 `1` 返回 1606 |
| `iptype` | `0` | 取 `1` 返回 1606 |

运行时另有一项前置条件：`/etc/config/ddns` 的 `upd_privateip` 必须为 `1`（出厂默认）。
该项缺失时，`send_update()` 判定 WAN 为私网地址并返回 127，更新脚本不会被执行。

## 解锁后的清理与长期运维建议

本仓库脚本仅负责获取初始 root SSH 权限，**不建议直接将初始注入的 crontab 作为长期固化方案使用**。成功通过 SSH 登录路由器后，建议按以下方向自行完成收尾与加固：

1. **立即清理临时残留，避免持续写入闪存**
   - 删掉触发时写入的 DDNS 配置段，避免后台服务持续向宿主机发起连接。
   - **务必移除 `/etc/crontabs/root` 中每分钟执行 `passwd root` 的定时任务**：`/etc/shadow` 软链指向 `/data/etc/shadow`（UBIFS 闪存持久分区），root 密码写入一次重启即生效，持续每分钟改写会无意义损耗闪存寿命。
   - 本脚本执行时会覆盖原 `/etc/crontabs/root`（出厂约 14 条系统定时任务），如需保留系统原有巡检与维护任务，请在清理时一并恢复。

2. **切换为更干净的开机持久化机制**
   - 建议使用 OpenWrt 标准的 `fw3 include`（在 `firewall` 配置中注册自定义持久化脚本）替代每分钟 cron 轮询，仅在开机或防火墙重载时幂等拉起一次 SSH，并将主机密钥保留在 `/data` 分区以防重启后指纹变更。
   - 如需还原官方状态，删除自定义的 `firewall` include、持久化目录并恢复原厂 crontab / `nvram` 配置即可。

3. **客户端兼容与安全加固**
   - 原厂内置的 `dropbear` 版本较老，仅支持 `ssh-rsa`；在 OpenSSH 8.8+（macOS / Windows 11 / 现代 Linux）上直连可能会报算法不协商，需在客户端显式指定 `HostKeyAlgorithms=+ssh-rsa` 与 `PubkeyAcceptedAlgorithms=+ssh-rsa`。
   - 长期使用更推荐自行部署静态编译的现代 `dropbear`（支持 Ed25519、仅公钥认证并禁用口令登录），无需改动原厂 `/etc/init.d/dropbear` 或开启 `telnet`。
   - **安全红线**：不要随意擦写 `mtd` / bootloader，不要把关键持久化脚本放在 `/data/other`，并避免破坏 BE6500 Pro 自带的米家中枢（`miot_central`）相关服务。

4. **关闭固件自动升级（OTA）**
   - 官方固件自动更新会重置系统环境且可能修补解锁入口。建议同步关闭 `otapred` / `xiaoqiang` 中的自动更新开关、注释 crontab 中的 `otapredownload` 定时任务，并在米家 App 中关闭自动升级。

## 文档

- [docs/writeup.md](docs/writeup.md)：根因、过滤绕过、手工复现、注入点枚举、可写路径、错误码、修复建议、自查方法

## 声明

- 仅用于自有设备或已获书面授权的设备，仅用于技术研究与自有设备管理。
- 使用者自行承担全部风险与后果。
- 作者不对任何设备损坏、数据丢失、保修失效或法律问题负责。

代码 MIT，文档 CC BY 4.0。
