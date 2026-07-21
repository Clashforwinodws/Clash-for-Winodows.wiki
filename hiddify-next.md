<!-- 
  本文为 Hiddify Next 使用指南 
  仓库地址：https://github.com/Clashforwinodws/Clash-for-Winodows
  GitHub Pages：https://clashforwinodws.github.io/Clash-for-Winodows/
  所有内部链接均指向完整的 Wiki URL
-->
<h1 align="center">Hiddify Next 使用指南</h1>

<p align="center">
<img width="420" height="280" alt="image" src="https://github.com/user-attachments/assets/55bee3aa-6edf-49cf-8d36-baf7db0cd153" /><br>
  <em>多核心、多协议、全平台——把机场订阅变成一件艺术品</em>
</p>

<hr>

<p>
  <strong>Hiddify Next</strong> 是一款基于 Flutter 构建的跨平台代理客户端，它不将自己绑定在某一特定内核上，而是同时支持 <strong>Sing-Box</strong>、<strong>Xray</strong>、<strong>V2Ray</strong>、<strong>Clash.Meta</strong> 等多种后端引擎。这种“万核归一”的设计，让它能在一个统一的现代化界面里，管理来自不同机场的 VLESS、Trojan、Shadowsocks、Hysteria2 乃至 Tuic 节点，同时还完美兼容 Clash 配置文件与订阅链接。如果你手上既有传统机场，又有自建的 Sing-Box 服务器，Hiddify Next 就是那把能打开所有锁的万能钥匙。
</p>

<blockquote>
  <p>
    如果你是代理新手，建议先阅读 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/%E4%BB%80%E4%B9%88%E6%98%AF%E6%9C%BA%E5%9C%BA">什么是“机场”？</a> 
    打好基础。等你搞懂了机场、订阅和客户端的关系，Hiddify Next 就是你设备上那座<strong>能调度所有航空公司航班的超级塔台</strong>。
  </p>
</blockquote>

<hr>

<h2>1. Hiddify Next 是什么？</h2>

<p>一个不偏不倚的定义：</p>

<blockquote>
  <p><strong>Hiddify Next = Flutter 跨平台现代化界面 + 多核心自由切换 + 全协议覆盖的代理调度中心</strong></p>
</blockquote>

<p>
  它自身仍然不制造代理节点，必须依靠<strong>机场订阅链接</strong>或手动导入服务器信息才能工作。但与大多数仅绑定单一内核的客户端不同，Hiddify Next 允许你在设置中一键切换 Sing-Box、Xray 或 Clash.Meta 作为运行核心。当你导入一个 Clash 格式的订阅时，它会自动选择最优的内核去解析；当你添加一个 Sing-Box 专用的 Reality 节点时，它同样能完美驾驭。这种灵活性意味着你不再需要为了不同协议而安装多个客户端。
</p>

<p>它的内部工作流可以概括为：</p>

<pre>
机场订阅 / 手动节点 / 自建服务器
      ↓
导入 Hiddify Next
      ↓
根据节点类型自动选择最合适的内核
      ↓
规则引擎或路由策略进行分流
      ↓
流量从目标节点发出
      ↓
互联网
</pre>

<hr>

<h2>2. 为什么选择 Hiddify Next？</h2>

<p>在代理客户端百家争鸣的今天，Hiddify Next 用以下几个独特优势开辟了自己的赛道：</p>

<h3>2.1 多核心架构，告别内核焦虑</h3>

<p>
  无论是 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
  专注的 Clash.Meta，还是 Xray 生态下的诸多工具，你总得先选边站。Hiddify Next 的“多核心”设计让你无需抉择——它内置了 Sing-Box、Xray、Clash.Meta 等多个经过优化的后端，并且在导入节点时会自动匹配最佳内核。如果一个机场同时提供 VLESS Reality 和 Hysteria2 节点，你不必手动切换内核，它会自行处理。
</p>

<h3>2.2 现代化的 Flutter 界面，原生且流畅</h3>

<p>
  与 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash</a> 
  一样，Hiddify Next 使用 Google Flutter 框架构建，在 Android、iOS、Windows、macOS 和 Linux 上拥有高度一致的视觉和交互体验。但它更进一步，提供了丰富的主题自定义、深色/浅色模式、以及一块直观的仪表板，让网络状态一目了然。
</p>

<h3>2.3 全协议覆盖，一座桥梁连接新旧生态</h3>

<p>Hiddify Next 几乎支持你所能列出的所有主流代理协议：</p>
<ul>
  <li>VLESS + XTLS / Reality</li>
  <li>VMess</li>
  <li>Trojan / Trojan-Go</li>
  <li>Shadowsocks / Shadowsocks 2022</li>
  <li>Hysteria / Hysteria2</li>
  <li>TUIC</li>
  <li>WireGuard</li>
  <li>SSH（是的，它甚至可以管理 SSH 隧道）</li>
</ul>

<p>这份协议清单意味着，不管你的机场正在使用什么技术，或者你自建的服务器是什么类型，Hiddify Next 都有极大概率直接兼容。</p>

<h3>2.4 智能路由与可视化规则编辑器</h3>

<p>
  它提供了图形化的路由规则编辑功能，你可以用类似拖拽的方式指定哪些域名走代理、哪些直连。同时也保留了 YAML/JSON 配置编辑器，方便喜欢手写规则的用户。导入 Clash 订阅后，规则会自动转换为内部路由策略，无需重新配置。
</p>

<h3>2.5 活跃的开源社区与频繁更新</h3>

<p>Hiddify Next 是完全开源的项目，社区活跃，版本迭代迅速。对于新协议和安全补丁的跟进，几乎与内核上游保持同步。</p>

<hr>

<h2>3. 下载与安装</h2>

<p>
  Hiddify Next 覆盖了 Android、iOS、Windows、macOS 和 Linux，所有安装包统一通过 GitHub 官方发布。你可以通过以下地址获取最新版本，确保文件安全无篡改：
</p>

<p align="center">
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/releases" target="_blank">
    <strong>📦 Hiddify Next 官方 Releases 页面</strong>
  </a>
</p>

<p style="text-align: center; color: gray;">
  ▲ 在 Releases 列表中找到以 <code>Hiddify-Next</code> 开头的文件，根据你的设备选择对应的 <code>.apk</code>、<code>.dmg</code>、<code>.exe</code> 或 <code>.AppImage</code> 下载。
</p>

<p>各平台安装要点：</p>

<ul>
  <li><strong>Android</strong>：下载 <code>.apk</code> 文件，允许“安装未知来源应用”后直接安装。部分定制系统可能需要关闭纯净模式。</li>
  <li><strong>iOS</strong>：通常通过 TestFlight 或侧载（如 AltStore）方式安装 <code>.ipa</code> 文件，由于系统限制，需按提示信任企业证书。</li>
  <li><strong>Windows</strong>：下载 <code>.exe</code> 或 <code>.msix</code> 安装包，双击运行。便携版用户可下载 <code>.zip</code> 解压即用。</li>
  <li><strong>macOS</strong>：下载 <code>.dmg</code> 文件，将应用拖入“应用程序”文件夹。首次启动需在「系统设置 - 隐私与安全性」中允许运行。</li>
  <li><strong>Linux</strong>：提供 <code>.AppImage</code> 和 <code>.deb</code>，AppImage 需在属性中勾选“允许作为程序执行”。</li>
</ul>

<p align="center">
<img width="508" height="393" alt="image" src="https://github.com/user-attachments/assets/11761a4c-f99c-4999-9408-e57c319ca02d" /><br>
  <em>▲ 首次启动 Hiddify Next，你会看到一个布局现代、信息清晰的仪表板</em>
</p>

<hr>

<h2>4. 导入机场订阅</h2>

<p>机场提供的 Clash 订阅链接或 Sing-Box 订阅链接都可以被 Hiddify Next 识别，推荐使用包含完整参数的链接：</p>

<pre><code>https://your-airport.com/sub?token=xxxx&flag=clash</code></pre>

<p>在 Hiddify Next 中的操作流程：</p>

<ol>
  <li>打开应用，点击底部导航栏的 <strong>配置</strong> 标签。</li>
  <li>点击右下角的“+”按钮，选择 <strong>从订阅链接导入</strong>。</li>
  <li>粘贴订阅链接，为它起一个好记的名字（比如“主机场-Clash”）。</li>
  <li>点击保存，Hiddify Next 会自动识别订阅类型，下载节点并加载到当前配置中。</li>
</ol>

<p align="center">
<img width="508" height="393" alt="image" src="https://github.com/user-attachments/assets/af8b539c-b9c7-47d9-af40-0d7f69a0256f" /><br>
  <em>▲ 你可以同时添加多个订阅，每个都能独立设置更新间隔和 User-Agent</em>
</p>

<blockquote>
  <p>
    如果导入时遇到网络错误或格式不识别，可以查阅 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    中的订阅排错部分，大部分原理是通用的。
  </p>
</blockquote>

<hr>

<h2>5. 界面与核心功能</h2>

<p>Hiddify Next 的底部导航栏将功能分为几个清晰的板块：</p>

<h3>5.1 主页（仪表板）</h3>

<p>展示网络连接总览：当前代理状态、实时速率、总流量消耗、活跃连接数。顶部有一个醒目的一键连接/断开开关。下方卡片式布局展示了各节点的延迟和状态，整体视觉效果非常现代。</p>

<p align="center">
<img width="665" height="300" alt="image" src="https://github.com/user-attachments/assets/260aa802-cce0-47e1-a79a-1c2426a78f77" /><br>
  <em>▲ 主面板信息密度高但不易混乱，圆形速率表盘是标志性设计</em>
</p>

<h3>5.2 代理（节点）</h3>

<p>按协议或订阅来源分类展示所有节点。每个节点右侧有实时延迟，长按或右键可查看详情、测速、编辑或复制分享链接。策略组支持手动选择、自动最低延迟、故障转移等模式。</p>

<h3>5.3 路由规则</h3>

<p>可视化路由编辑器，支持按域名、IP、地理位置、应用包名（Android/iOS）等条件创建规则。规则可以通过拖拽排序优先级，修改后即时生效。对于习惯 Clash 规则语法的用户，也可以切换到“高级模式”直接编辑 JSON/YAML。</p>

<h3>5.4 日志</h3>

<p>实时滚动显示连接日志，按时间、级别分类。你可以过滤出错误条目，快速定位节点连通性问题。</p>

<h3>5.5 设置</h3>

<p>这里汇集了 Hiddify Next 的强大定制能力：</p>
<ul>
  <li><strong>内核切换</strong>：在 Sing-Box、Xray、Clash.Meta 等内核之间手动选择，或保持自动。</li>
  <li><strong>TUN 模式</strong>：创建虚拟网卡，强制接管所有系统流量（需对应权限）。</li>
  <li><strong>DNS 配置</strong>：自定义 DoH/DoT 加密 DNS，内置多套预设。</li>
  <li><strong>外观</strong>：主题颜色、语言、字体大小、布局样式。</li>
  <li><strong>备份与还原</strong>：将当前所有配置和订阅打包备份。</li>
</ul>

<hr>

<h2>6. 代理模式详解</h2>

<p>Hiddify Next 提供了灵活的模式组合，可根据需求自由搭配：</p>

<table>
  <tr>
    <th>模式</th>
    <th>行为</th>
    <th>适用场景</th>
  </tr>
  <tr>
    <td>规则模式</td>
    <td>按照路由规则智能分流</td>
    <td>日常使用，最推荐</td>
  </tr>
  <tr>
    <td>全局模式</td>
    <td>所有流量强行走代理</td>
    <td>测试节点、需要统一 IP</td>
  </tr>
  <tr>
    <td>直连模式</td>
    <td>完全关闭代理</td>
    <td>内网环境、临时暂停</td>
  </tr>
  <tr>
    <td><strong>TUN 模式</strong></td>
    <td>系统级虚拟网卡，接管非标准应用流量</td>
    <td>终端、容器、游戏等特殊场景</td>
  </tr>
</table>

<p>
  大部分时间，保持 <strong>规则模式</strong> 并开启 TUN 模式（如需），可以获得全覆盖且智能的网络体验。Hiddify Next 的默认路由规则已经对常见国内外网站做了优化，导入订阅后几乎无需改动。
</p>

<hr>

<h2>7. 配置文件与多核心协同</h2>

<p>
  Hiddify Next 的配置体系比单一内核的客户端更复杂一些，但它用智能的自动检测简化了用户的操作。当你导入一个标准的 Clash 订阅时，它会自动将 Clash 的 Proxy、Proxy-Group、Rule 等字段映射为自己的内部结构，同时选择 Clash.Meta 作为执行内核。
</p>

<p>你也可以手动创建或编辑 JSON 配置文件，一个典型的混合配置片段如下：</p>

<pre><code class="language-json">{
  "dns": {
    "servers": ["https://dns.google/dns-query"]
  },
  "outbounds": [
    {
      "tag": "日本-Reality",
      "protocol": "vless",
      "settings": {
        "vnext": [{
          "address": "jp.example.com",
          "port": 443,
          "users": [{"id": "your-uuid", "flow": "xtls-rprx-vision"}]
        }]
      },
      "streamSettings": {
        "network": "tcp",
        "security": "reality",
        "realitySettings": {
          "serverName": "www.apple.com",
          "publicKey": "xxxxx",
          "shortId": "yyyyy"
        }
      }
    }
  ],
  "routing": {
    "rules": [
      {"domain": ["openai.com"], "outboundTag": "日本-Reality"},
      {"domain": ["geosite:cn"], "outboundTag": "direct"}
    ]
  }
}
</code></pre>

<p>
  得益于多核心支持，你完全可以用同样的配置逻辑接入 Xray 和 Sing-Box 节点。如果你熟悉 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
  中的配置思维，上手 Hiddify Next 的规则编辑也不会感到陌生。
</p>

<hr>

<h2>8. Hiddify Next 与其他客户端的协同</h2>

<p>
  尽管 Hiddify Next 自己就是一个全能选手，但它仍然可以与 Clash 生态中的其他工具配合使用，因为配置文件可以在不同客户端之间转换和迁移：
</p>

<ul>
  <li>
    你可以在 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
    中调试好一份 Clash 配置，导出后直接导入 Hiddify Next 使用，它会自动适配。
  </li>
  <li>
    如果你在手机上使用 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Meta-for-Android">Clash Meta for Android</a> 
    或 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash</a>，可以把相同的订阅链接同时配给 Hiddify Next 作为备用客户端。
  </li>
  <li>
    macOS 用户可以白天用 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX-Pro">ClashX Pro</a> 
    的菜单栏快速切换，晚上打开 Hiddify Next 分析流量日志。
  </li>
</ul>

<p>
  其他可互操作的客户端还包括 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Windows">Clash for Windows</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashN">ClashN</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Nyanpasu">Clash Nyanpasu</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Party">Clash Party</a>，
  整个 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-%E5%8F%91%E5%B1%95%E5%8F%B2">Clash 发展史</a> 
  中形成的配置标准化，让 Hiddify Next 这种多核心客户端也能完美融入。
</p>

<hr>

<h2>9. 常见问题与排错</h2>

<h3>9.1 导入 Clash 订阅后节点列表为空</h3>
<ul>
  <li>确认订阅链接直接在浏览器中打开能返回正常的 YAML 或 Base64 编码文本。</li>
  <li>检查是否因为 User-Agent 被机场拦截，在订阅设置中更换 User-Agent 字符串。</li>
  <li>尝试将订阅类型手动指定为“Clash”，而不是“自动检测”。</li>
</ul>

<h3>9.2 部分节点（VLESS Reality）连接失败但机场确认可用</h3>
<ul>
  <li>进入设置确认当前使用的内核支持 Reality 协议（建议选择 Sing-Box 或 Xray 内核）。</li>
  <li>核对 Reality 的公钥、短 ID、服务器名称是否与节点信息完全一致。</li>
</ul>

<h3>9.3 TUN 模式导致局域网打印或文件共享失效</h3>
<ul>
  <li>在路由规则中添加局域网 IP 段的直连规则（如 192.168.0.0/16、10.0.0.0/8）。</li>
  <li>临时关闭 TUN 模式，使用系统代理模式进行日常办公。</li>
</ul>

<h3>9.4 应用后台耗电过高</h3>
<ul>
  <li>Hiddify Next 在持续运行多个内核时可能比单核客户端消耗更多资源。在不使用时断开代理，或设置中限制后台活动。</li>
</ul>

<hr>

<h2>10. Hiddify Next 与 Clash 生态客户端的对比</h2>

<p>为了帮你在众多选择中定位，这里将 Hiddify Next 与几款代表性的 Clash 客户端作横向比较：</p>

<table>
  <tr>
    <th></th>
    <th>Hiddify Next</th>
    <th>Clash Verge Rev</th>
    <th>FlClash</th>
  </tr>
  <tr>
    <td>内核</td>
    <td>多核心 (Sing-Box, Xray, Clash.Meta 等)</td>
    <td>Clash.Meta</td>
    <td>Clash.Meta</td>
  </tr>
  <tr>
    <td>协议覆盖面</td>
    <td>极广（含 SSH, WireGuard）</td>
    <td>Clash.Meta 协议簇</td>
    <td>Clash.Meta 协议簇</td>
  </tr>
  <tr>
    <td>界面框架</td>
    <td>Flutter（跨平台一致）</td>
    <td>Tauri（轻量）</td>
    <td>Flutter（跨平台一致）</td>
  </tr>
  <tr>
    <td>Clash 订阅兼容</td>
    <td>✅ 完全兼容</td>
    <td>✅ 原生支持</td>
    <td>✅ 完全兼容</td>
  </tr>
  <tr>
    <td>适合用户</td>
    <td>拥有多种类型节点、需要统一管理的用户</td>
    <td>专注 Clash.Meta、追求轻量稳定的用户</td>
    <td>需要跨平台统一体验的 Clash 用户</td>
  </tr>
</table>

<p>
  如果你的代理来源非常多元——既有机场的 Clash 订阅，又有自建的 Xray 服务器，甚至偶尔需要挂 SSH 隧道——那么 Hiddify Next 的一站式设计能为你省去安装多个客户端的麻烦。如果主要使用机场 Clash 订阅且追求极致轻量，那么 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
  仍然是可靠之选。两者并不互斥，你可以按需选用。
</p>

<hr>

<h2>总结</h2>

<blockquote>
  <p><strong>Hiddify Next 是当下最多元、最开放的代理客户端之一。它不框定你使用哪一种协议或哪一个内核，而是用 Flutter 的现代化界面和多核心智能调度，把所有可能性放在一个应用里。从机场 Clash 订阅到自建 Reality 节点，从手机到桌面，它都游刃有余。</strong></p>
</blockquote>

<p>开始使用只需三个动作：</p>

<pre>
从 Releases 下载对应版本 → 导入机场订阅或手动添加节点 → 点击连接，选择规则模式
</pre>

<p>
  一旦连接成功，它就会隐藏在后台，用你设定的规则打理一切。如果你还想深挖某个特定内核或客户端的配置技巧，本 Wiki 中详细的客户端指南阵列已为你铺好了路。
</p>

<p align="right">
  <em>—— 下一篇推荐：<a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash 使用指南</a>，看另一款 Flutter 客户端如何用纯 Clash.Meta 内核达到相同的优雅体验。</em>
</p>

<hr>

<p align="center" style="color: gray; font-size: 0.9em;">
  本文档由 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows">Clashforwinodws/Clash-for-Winodows</a> 
  社区维护<br>
  页面地址：
  <a href="https://clashforwinodws.github.io/Clash-for-Winodows/">https://clashforwinodws.github.io/Clash-for-Winodows/</a>
</p>