# Clash 使用教程（2026 最新入门版）

![Image](https://images.openai.com/static-rsc-4/USR-0xOvRM_hPzcudbUvvkCYVQtawDOrTpOF0Se8Lwhi83O-nVvVuJ0rynAefvNrxF-7WK-_ddG2g-L5tusTgEskRF5yktFwDcc55gT4CtU-Ztg_JYhdv_nrwzVdW7SCFZp52T-Q1Txs3x76KFtXWgtQGAH2AiZTKV4yFBnNT54PzNck6VVhlxmm0--m6HvA?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/lk5JBB5KS-UNU_pjcV3bKZR5GBXXLp0-3xS3rnzixOgAez0YGG1ExXnLf6eksr_5pQoFSdeqQ1qWxlMGtVdAMf5LhLTCUUw0oxedmYQnQQ-eIDD4_LKGSz97dbbstt-qbkidHvanqH83aToB1lSYgrLTq7hL4bf_uCX95WVQlB9yMIAUShwtlWNXxTQSAegh?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/QYCI-S39xK4IVLOesFfFz_2mz-DwPqwRhU5l_En5to8vu7qyj68HQJvGPqM-lc4Y_ca3Hbv4q5djEmfNGcpT3DH3jiVRv6ETr6ROVe3uvdgDSuHiVXiqcnpat7EyMwJ6zlIcLSMmBQ2CJsTHsVO2lFcGTArC5KFMDJFIdXb8xVYMUIlmG2w7HYYdnDshs4cF?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/JKqCDoa2wNNDemDey2kc3lymjLa3nJGsAC9Yk9as9nWwg3rAB9VkBnF0Jx3iWacDDOw9DNk7w9O4gSKF72UMfBegeZr0lHMdMJltidlC45Z7loCMqgQ3duImwGfaavoqbYWokBRWmcMAE2Xxyf8IsDx4lqOqALe6ygcgy_I7wypETQjgoDXaqFVH3gSIgxmr?purpose=fullsize)

Clash 是一套基于**规则分流（Rule-Based Routing）**的代理管理工具。它本身不是传统意义上的 VPN，而是通过代理核心对网络请求进行识别，然后根据规则决定：

* 哪些流量直连
* 哪些流量代理
* 使用哪个节点
* 如何进行 DNS 解析

目前主流 Clash 客户端通常基于 Mihomo 核心运行，它继承了 Clash 的规则系统，并增加了 TUN、更多协议和增强 DNS 等能力。([clashknow.com][1])

---

# 一、Clash 工作原理

普通 VPN：

```
所有流量
   ↓
VPN服务器
   ↓
互联网
```

Clash：

```
应用程序
    ↓
Clash代理核心
    ↓
规则判断
    ↓
 ┌─────────┐
 │         │
直连     代理节点
 │         │
国内网站   海外网站
```

例如：

访问：

```
baidu.com
```

规则：

```
DOMAIN-SUFFIX,baidu.com,DIRECT
```

结果：

```
直接访问
```

访问：

```
google.com
```

规则：

```
DOMAIN-SUFFIX,google.com,Proxy
```

结果：

```
通过代理节点访问
```

---

# 二、准备工作

使用 Clash 需要三个东西：

## 1. Clash 客户端

常见客户端：

| 平台      | 推荐客户端                  |
| ------- | ---------------------- |
| Windows | Clash Verge Rev        |
| macOS   | ClashX Meta            |
| Android | Clash Meta for Android |
| Linux   | Mihomo CLI             |

---

## 2. 配置文件

Clash 运行依赖：

```
config.yaml
```

里面包含：

* 节点信息
* 代理组
* DNS
* 分流规则

结构：

```yaml
proxies:
  - name: Japan
    type: ss
    server: example.com

proxy-groups:
  - name: Proxy
    type: select

rules:
  - GEOIP,CN,DIRECT
  - MATCH,Proxy
```

---

## 3. 订阅链接

大多数用户不用手动写 YAML。

通常流程：

```
购买服务
    ↓
获得订阅链接
    ↓
导入 Clash
    ↓
自动生成配置
```

Clash 客户端通常支持直接导入订阅 URL。([Clash Official Website][2])

---

# 三、Windows 安装 Clash Verge Rev

## 第一步：下载安装

安装完成后打开：

```
Clash Verge Rev
```

首次启动：

允许：

* 防火墙权限
* 管理员权限

---

# 四、导入配置文件

打开：

```
Profiles（配置）
```

点击：

```
Import
```

选择：

### 方法1：订阅链接

输入：

```
https://xxx.com/sub?token=xxxx
```

点击：

```
Import
```

---

### 方法2：本地 YAML

选择：

```
config.yaml
```

导入。

---

成功后会看到：

```
节点列表
代理组
规则
更新时间
```

---

# 五、选择代理模式

Clash 常见三种模式：

进入：

```
Settings
 ↓
Mode
```

---

## 1. Rule 模式（推荐）

默认：

```
mode: rule
```

工作方式：

```
国内网站
 ↓
DIRECT

国外网站
 ↓
Proxy
```

适合：

* 日常使用
* 办公
* 浏览网页

([虚空终端][3])

---

## 2. Global 模式

所有流量：

```
全部经过代理
```

适合：

* 临时测试
* 特殊网络环境

缺点：

国内网站速度可能下降。

---

## 3. Direct 模式

关闭代理：

```
所有连接直连
```

---

# 六、选择节点

进入：

```
Proxies
```

你会看到：

```
Proxy

├── 自动选择
├── 香港节点
├── 日本节点
├── 美国节点
```

---

常见代理组：

## Select

手动选择：

```
Proxy
 ↓
Japan
```

---

## URL-Test

自动测速：

```
节点A 80ms
节点B 200ms

选择节点A
```

---

## Fallback

自动故障切换：

```
节点A失败
 ↓
节点B
```

---

# 七、开启系统代理

进入：

```
Settings
```

开启：

```
System Proxy
```

效果：

```
浏览器
微信
部分软件

      ↓

    Clash
```

---

# 八、开启 TUN 模式（高级）

## 什么是 TUN？

普通代理：

```
浏览器
 ↓
代理设置
 ↓
Clash
```

问题：

部分软件不会读取代理。

例如：

* 游戏
* 命令行工具
* 部分客户端

TUN：

```
所有系统流量

       ↓

虚拟网卡

       ↓

Clash

       ↓

规则处理
```

因此覆盖范围更广。([Clash Official][4])

---

开启：

```
Settings

↓

TUN Mode

↓

Enable
```

需要：

Windows：

```
管理员权限
```

macOS：

```
系统网络扩展权限
```

([Clash Official][4])

---

# 九、DNS 设置优化

Clash 支持：

* 普通 DNS
* DoH
* Fake-IP

推荐：

```yaml
dns:
  enable: true
  enhanced-mode: fake-ip
```

Fake-IP 原理：

```
域名

↓

虚拟IP

↓

Clash匹配规则

↓

真实连接
```

优点：

* 减少 DNS 污染影响
* 提升规则匹配效率

([ClashX官网][5])

---

# 十、规则解释

Clash 最核心的是 rules。

例如：

## 国内直连

```yaml
- GEOIP,CN,DIRECT
```

意思：

```
中国IP
↓

直连
```

---

## 指定网站代理

```yaml
- DOMAIN-SUFFIX,google.com,Proxy
```

意思：

```
google.com

↓

Proxy
```

---

## 默认代理

```yaml
- MATCH,Proxy
```

意思：

```
其他所有流量

↓

代理
```

---

完整逻辑：

```
请求

↓

规则1？

↓

规则2？

↓

规则3？

↓

MATCH兜底
```

---

# 十一、测速与优化

进入：

```
Proxies

↓

测试延迟
```

选择：

* 延迟低
* 丢包少
* 稳定节点

建议：

| 用途       | 节点     |
| -------- | ------ |
| 网页       | 香港/日本  |
| Google服务 | 日本/新加坡 |
| AI工具     | 美国/日本  |
| 视频       | 香港/美国  |

---

# 十二、常见问题

## 1. Clash显示连接但打不开网页

检查：

```
System Proxy
```

是否开启。

---

## 2. TUN无法启动

解决：

Windows：

```
右键管理员运行
```

macOS：

```
允许网络扩展
```

---

## 3. DNS异常

尝试：

关闭：

```
Fake-IP
```

改：

```
normal
```

---

## 4. 节点全部超时

检查：

* 订阅是否过期
* 节点服务器状态
* 系统时间

---

# 十三、进阶配置方向

熟练后可以学习：

## 1. 自定义规则

例如：

```
AI网站 → 美国节点

视频 → 香港节点

国内网站 → DIRECT
```

---

## 2. 分应用代理

例如：

```
Chrome → Proxy

Steam → Direct
```

---

## 3. 多设备共享

开启：

```yaml
allow-lan: true
```

局域网设备：

```
手机
电脑
平板

↓

Clash电脑
```

([虚空终端][3])

---

# Clash 学习路线建议

```
第一阶段
↓
安装客户端
导入订阅
选择节点

第二阶段
↓
理解模式
Rule / Global / Direct

第三阶段
↓
学习 YAML

第四阶段
↓
DNS优化
TUN模式

第五阶段
↓
自定义规则
多设备代理
```

如果是普通用户，掌握 **订阅导入 + Rule模式 + 节点选择 + TUN模式** 已经可以满足 90% 使用需求；如果用于跨境办公、开发测试或企业网络管理，则建议继续学习 **Mihomo 内核、规则集和 DNS 架构**。

图片内容来源于网络整理。