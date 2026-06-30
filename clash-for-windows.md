<!-- 
  本文为 Clash for Windows 使用指南 
  仓库地址：https://github.com/Clashforwinodws/Clash-for-Winodows
  GitHub Pages：https://clashforwinodws.github.io/Clash-for-Winodows/
  所有内部链接均指向完整的 Wiki URL
-->
<h1 align="center">Clash for Windows 使用指南</h1>

<p align="center">
<img width="1024" height="538" alt="image" src="https://github.com/user-attachments/assets/f838d44e-5fb9-492e-8123-56450ff93f93" /><br>
  <em>桌面端的代理指挥中心，让每一款软件都行走在最优路线上</em>
</p>

<hr>

<p>
  在 Windows 平台上，<strong>Clash for Windows</strong>（简称 CFW）是将 Clash 核心的强大规则引擎与直观图形界面结合得最紧密的客户端。它既不是 VPN，也不是简单的代理开关，而是一个可以精确到每一个域名、每一个进程的<strong>智能分流控制器</strong>。通过导入机场订阅，你可以让 Chrome 走日本节点、Telegram 走新加坡节点、游戏走国内直连，全部自动完成。
</p>

<blockquote>
  <p>
    如果你是第一次接触代理工具，建议先阅读 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/%E4%BB%80%E4%B9%88%E6%98%AF%E6%9C%BA%E5%9C%BA">什么是“机场”？</a> 
    了解基础概念。明白机场与客户端的关系后，Clash for Windows 就是你桌面上那台<strong>永不迷航的导航仪</strong>。
  </p>
</blockquote>

<hr>

<h2>1. Clash for Windows 是什么？</h2>

<p>最直接的理解：</p>

<blockquote>
  <p><strong>Clash for Windows = Clash 核心 + Windows 图形化控制面板</strong></p>
</blockquote>

<p>
  它自身不提供任何代理服务器，你需要通过<strong>机场订阅链接</strong>或手动添加节点来获得“航线”。一旦有了节点，Clash for Windows 就会根据你制定的规则，为不同软件、不同网站选择不同的出口节点。
</p>

<p>
  它的核心能力是<strong>进程级分流</strong>和<strong>域名级分流</strong>。你可以让浏览器的所有流量走代理，而游戏客户端直连；也可以让 youtube.com 走香港节点，openai.com 走美国节点。所有这些判断都在本地瞬间完成，延迟几乎可以忽略不计。
</p>

<pre>
机场提供节点
      ↓
订阅链接
      ↓
Clash for Windows 导入
      ↓
规则引擎解析
      ↓
按应用/域名匹配策略
      ↓
流量从对应节点发出
      ↓
目标服务器
</pre>

<hr>

<h2>2. 为什么选择 Clash for Windows？</h2>

<p>Windows 上的代理工具种类繁多，但 CFW 凭借以下几个优势成为了许多用户的首选：</p>

<h3>2.1 进程级分流</h3>

<p>这是 CFW 最独特的功能之一。你可以直接指定某个 exe 程序的流量走哪个节点：</p>

<pre><code class="language-yaml">rules:
  - PROCESS-NAME,Telegram.exe,新加坡节点
  - PROCESS-NAME,chrome.exe,美国节点
  - PROCESS-NAME,steam.exe,DIRECT
</code></pre>

<p>这意味着不用再为“游戏卡不卡、视频快不快、聊天稳不稳”而反复切换节点，一切由规则自动分配。</p>

<h3>2.2 强大的规则系统</h3>

<p>除了进程名，CFW 还支持域名后缀、域名关键词、IP 地理位置、目标端口等多种匹配方式：</p>

<pre><code class="language-yaml">rules:
  - DOMAIN-SUFFIX,openai.com,美国节点
  - DOMAIN-KEYWORD,github,日本节点
  - GEOSITE,youtube,香港节点
  - GEOIP,CN,DIRECT
  - MATCH,剩余流量走默认节点
</code></pre>

<p>一份精心编写的规则文件，能让你同时拥有国内网站的流畅和海外服务的通畅，无需任何手动干预。</p>

<h3>2.3 多协议兼容</h3>

<p>CFW 支持的代理协议覆盖了主流和前沿：</p>

<ul>
  <li>Shadowsocks（SS）</li>
  <li>VMess</li>
  <li>Trojan</li>
  <li>Hysteria / Hysteria2</li>
  <li>TUIC</li>
  <li>VLESS（通过 Clash.Meta 内核）</li>
</ul>

<p>不管你用的是哪个机场，只要它提供标准订阅，CFW 几乎都能无缝接入。</p>

<h3>2.4 订阅自动更新</h3>

<p>只需粘贴一次订阅链接，CFW 就会按照你设定的间隔（如每 6 小时）自动从机场拉取最新节点。机场增加、删除、更换节点，你的客户端都会同步变化，完全不用手动维护。</p>

<h3>2.5 丰富的社区生态</h3>

<p>由于用户量巨大，网上有大量现成的规则集、配置模板、图标皮肤。你可以直接使用别人优化好的规则，也可以深入自定义，可玩性极高。同时，CFW 与 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX">ClashX</a> 等客户端共享配置文件格式，生态互通。
</p>

<hr>

<h2>3. 下载与安装</h2>

<p>Clash for Windows 的安装非常直观，推荐从以下渠道获取：</p>

<ul>
  <li><strong>GitHub 官方 Releases 页面</strong>（最安全、版本最新）</li>
  <li>部分机场提供的定制版（可能带有内置规则，但需注意来源安全性）</li>
</ul>

<p>安装步骤：</p>

<ol>
  <li>下载 <code>Clash.for.Windows.Setup.x.x.x.exe</code> 安装程序或便携版压缩包。</li>
  <li>运行安装程序，选择安装路径（便携版直接解压即可）。</li>
  <li>安装完成后，桌面会生成 CFW 的蓝色猫咪图标，双击启动。</li>
</ol>

<p align="center">
<img width="850" height="603" alt="image" src="https://github.com/user-attachments/assets/912d21a6-eab8-42f4-94a8-0021f39bf66f" /><br>
  <em>▲ 安装过程与普通 Windows 软件完全一致</em>
</p>

<p>首次启动时，Windows 防火墙可能会弹出网络访问提示，请点击“允许”，否则 CFW 无法接管系统流量。</p>

<hr>

<h2>4. 导入机场订阅</h2>

<p>机场通常会提供一个如下格式的订阅链接：</p>

<pre><code>https://your-airport.com/link/xxxxxx?clash=1</code></pre>

<p>在 Clash for Windows 中：</p>

<ol>
  <li>打开软件，点击左侧菜单栏的 <strong>Profiles（配置）</strong>。</li>
  <li>在顶部输入框粘贴订阅链接，点击 <strong>Download</strong>。</li>
  <li>下载成功后，配置文件会出现在列表中，选中它即可启用。</li>
</ol>

<p align="center">
<img width="852" height="605" alt="image" src="https://github.com/user-attachments/assets/a5448177-096c-4c18-8a43-de61962bdc00" /><br>
  <em>▲ 粘贴订阅链接后点击 Download，节点和规则会自动加载</em>
</p>

<blockquote>
  <p>
    如果机场给的链接没有 <code>?clash=1</code> 参数，也可以直接使用，CFW 会自动识别。关于订阅链接的更多参数解释，可阅读 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a>。
  </p>
</blockquote>

<p>配置文件下载后，CFW 会自动解析其中的节点和规则，你可以在 <strong>Proxies（代理）</strong> 页面看到所有节点，以及它们被分配到的策略组。</p>

<hr>

<h2>5. 界面与核心功能</h2>

<p>CFW 的左侧菜单栏是它的控制中枢，每一项都对应一个关键模块：</p>

<h3>5.1 General（常规）</h3>

<p>这里是系统的总开关。你可以：</p>

<ul>
  <li>开启/关闭 <strong>System Proxy（系统代理）</strong>：控制是否接管 Windows 全局流量。</li>
  <li>切换代理模式：<strong>Rule（规则）</strong>、<strong>Global（全局）</strong>、<strong>Direct（直连）</strong>。</li>
  <li>设置开机启动、允许局域网连接等。</li>
</ul>

<p align="center">
<img width="850" height="603" alt="image" src="https://github.com/user-attachments/assets/18691ca3-6c0d-4463-859f-3d42db320b1f" /><br>
  <em>▲ 日常使用只需保证 System Proxy 开启，Mode 为 Rule</em>
</p>

<h3>5.2 Proxies（代理）</h3>

<p>展示所有节点和策略组。策略组是 CFW 规则系统的核心，常见类型包括：</p>

<ul>
  <li><strong>手动选择</strong>：你点哪个就用哪个。</li>
  <li><strong>自动测速</strong>（URL-Test）：自动选延迟最低的节点。</li>
  <li><strong>故障转移</strong>（Fallback）：前面的节点挂了自动用后面的。</li>
  <li><strong>负载均衡</strong>（Load-Balance）：把流量分给多个节点。</li>
</ul>

<p>你可以直接点击策略组图标，切换当前使用的节点，实时生效。</p>

<h3>5.3 Logs（日志）</h3>

<p>实时显示每一条连接的匹配过程：域名、命中的规则、最终选用的节点。当某个网站打不开时，来 Logs 里搜索域名，就能立刻看到是规则问题还是节点问题。</p>

<h3>5.4 Connections（连接）</h3>

<p>以列表和图表形式展示当前所有活跃连接，包括连接的目标 IP、流量速率、总流量等。你可以在这里手动关闭某条连接，或查看哪些程序在大量占用带宽。</p>

<h3>5.5 Profiles（配置）</h3>

<p>管理你的订阅配置，支持多个机场同时存在，方便切换。CFW 还支持对配置文件进行本地编辑、差异对比、语法高亮。</p>

<hr>

<h2>6. 代理模式详解</h2>

<p>CFW 的三种代理模式，决定了流量的总体走向：</p>

<table>
  <tr>
    <th>模式</th>
    <th>行为</th>
    <th>适用场景</th>
  </tr>
  <tr>
    <td>Rule（规则）</td>
    <td>按配置文件中的规则分流</td>
    <td>日常使用，推荐</td>
  </tr>
  <tr>
    <td>Global（全局）</td>
    <td>所有流量都走代理节点</td>
    <td>测试节点连通性、需要全局匿名</td>
  </tr>
  <tr>
    <td>Direct（直连）</td>
    <td>所有流量不走代理</td>
    <td>暂停代理、访问内网</td>
  </tr>
</table>

<p>大多数情况下，<strong>Rule 模式</strong>是最佳选择。它保证了百度、淘宝等国内网站走直连，Google、YouTube 等走代理，速度最快、流量最省。</p>

<hr>

<h2>7. 配置文件：规则的心脏</h2>

<p>CFW 的一切行为都由一个 YAML 配置文件控制。你可以在 Profiles 页面右键点击配置，选择 <strong>Edit</strong> 查看完整内容。典型的文件结构如下：</p>

<pre><code class="language-yaml">port: 7890              # HTTP/SOCKS 代理端口
socks-port: 7891
allow-lan: false        # 是否允许局域网设备连接
mode: rule              # 代理模式
log-level: info

proxies:                # 所有节点定义
  - name: "香港01"
    type: ss
    server: hk1.example.com
    port: 443
    cipher: aes-256-gcm
    password: "xxxxx"

proxy-groups:           # 策略组
  - name: "代理选择"
    type: select
    proxies:
      - "香港01"
      - "日本02"
      - "自动测速"

rules:                  # 分流规则
  - DOMAIN-SUFFIX,openai.com,代理选择
  - GEOIP,CN,DIRECT
  - MATCH,代理选择
</code></pre>

<p>进阶用户可以手工修改这个文件来实现：</p>
<ul>
  <li>为流媒体（Netflix、Disney+）指定专门的解锁节点。</li>
  <li>屏蔽特定广告或追踪域名。</li>
  <li>针对游戏端口设置直连，避免延迟增加。</li>
</ul>

<blockquote>
  <p>
    如果你更喜欢现代化的编辑体验，可以试试 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a>，它提供了更友好的配置管理界面和内核切换能力。
  </p>
</blockquote>

<hr>

<h2>8. Clash for Windows 与其他客户端的协同</h2>

<p>Clash 生态的魅力在于，所有客户端都共用同一套配置标准。你在 Windows 上调校好的规则、节点、策略组，可以直接导出，用于其他设备：</p>

<ul>
  <li>
    移动端：
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Android">Clash for Android</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Meta-for-Android">Clash Meta for Android</a>
  </li>
  <li>
    macOS：
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX">ClashX</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX-Pro">ClashX Pro</a>
  </li>
  <li>
    Linux：
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge">Clash Verge</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Nyanpasu">Clash Nyanpasu</a>
  </li>
  <li>
    其他平台：
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Party">Clash Party</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash</a>
  </li>
</ul>

<p>
  一次配置，全平台同步，这正是 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-%E5%8F%91%E5%B1%95%E5%8F%B2">Clash 发展史</a> 
  中逐渐形成的“统一代理配置”理念。你可以在电脑上用 CFW 打磨出完美的规则，然后导出到手机和平板，保证一致的上网体验。
</p>

<hr>

<h2>9. 常见问题与排错</h2>

<h3>9.1 开启 System Proxy 后浏览器无法上网</h3>
<ul>
  <li>检查 <strong>Proxies</strong> 页面是否已选中一个可用节点，且节点延迟正常。</li>
  <li>尝试切换到 <strong>Global 模式</strong>，如果能上网则说明规则有问题，需检查配置文件 rules 部分。</li>
  <li>确认 Windows 的“代理设置”没有被其他软件篡改，CFW 关闭时会自动还原。</li>
</ul>

<h3>9.2 某些软件不走代理</h3>
<ul>
  <li>部分应用（如 UWP 应用、命令行工具）可能绕过系统代理，需要使用 <strong>CFW 的 TUN 模式</strong> 进行强制接管。</li>
  <li>在 General 页面开启 <strong>TUN Mode</strong> 或 <strong>Service Mode</strong>，可以让系统级流量也被规则管理。</li>
</ul>

<h3>9.3 订阅下载失败</h3>
<ul>
  <li>检查链接是否过期，机场后台是否限制了 IP 或 User-Agent。</li>
  <li>在 CFW 的 Profiles 页面，可以手动设置下载的 User-Agent 来绕过限制。</li>
  <li>尝试用浏览器直接打开订阅链接，如果也无法访问，说明是机场端的问题。</li>
</ul>

<h3>9.4 游戏延迟高、卡顿</h3>
<ul>
  <li>游戏通常对延迟敏感，建议在规则中添加 <code>PROCESS-NAME,game.exe,DIRECT</code> 让游戏直连。</li>
  <li>或者使用 <strong>UDP 转发</strong> 功能，并选择一个专门优化游戏线路的节点。</li>
</ul>

<hr>

<h2>10. Clash for Windows 与 Clash Verge Rev 的对比</h2>

<p>
  随着 Clash 生态的发展，<strong>Clash Verge Rev</strong> 逐渐成为 CFW 的有力替代者。它基于 Tauri 构建，界面更现代，且内置 Clash.Meta 内核，支持更多新协议。
</p>

<p>简单对比：</p>

<table>
  <tr>
    <th></th>
    <th>Clash for Windows</th>
    <th>Clash Verge Rev</th>
  </tr>
  <tr>
    <td>内核</td>
    <td>Clash Premium / Clash.Meta 可选</td>
    <td>默认 Clash.Meta</td>
  </tr>
  <tr>
    <td>界面技术</td>
    <td>Electron</td>
    <td>Tauri（更轻量）</td>
  </tr>
  <tr>
    <td>新协议支持</td>
    <td>需切换内核</td>
    <td>原生支持 VLESS、Hysteria2 等</td>
  </tr>
  <tr>
    <td>配置编辑</td>
    <td>内置文本编辑器</td>
    <td>可视化编辑 + 文本编辑</td>
  </tr>
</table>

<p>
  如果你对协议要求不高，CFW 完全够用且社区资源最丰富；如果需要最新的协议支持和更现代的体验，可以尝试 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a>。两者配置文件通用，迁移成本几乎为零。
</p>

<hr>

<h2>总结</h2>

<blockquote>
  <p><strong>Clash for Windows 是 Windows 平台上最成熟、最灵活的代理分流客户端。它把复杂的网络规则变成了图形化的开关和策略组，让每个人都能轻松掌控自己的网络流向。</strong></p>
</blockquote>

<p>使用 CFW 的核心流程只有三步：</p>

<pre>
下载安装 → 导入机场订阅 → 开启 System Proxy（Rule 模式）
</pre>

<p>
  掌握这三步，你就已经能够享受智能分流的便利。如果你还想深入定制规则、玩转 TUN 模式、与全平台设备联动，可以继续阅读本 Wiki 中的其他客户端指南。
</p>

<p align="right">
  <em>—— 下一篇推荐：<a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev 使用指南</a>，探索下一代 Clash 客户端的全新体验。</em>
</p>

<hr>

<p align="center" style="color: gray; font-size: 0.9em;">
  本文档由 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows">Clashforwinodws/Clash-for-Winodows</a> 
  社区维护<br>
  页面地址：
  <a href="https://clashforwinodws.github.io/Clash-for-Winodows/">https://clashforwinodws.github.io/Clash-for-Winodows/</a>
</p>