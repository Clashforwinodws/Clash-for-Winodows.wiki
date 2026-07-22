<!-- 
  本文为 v2rayN 使用指南 
  仓库地址：https://github.com/Clashforwinodws/Clash-for-Winodows
  GitHub Pages：https://clashforwinodws.github.io/Clash-for-Winodows/
  所有内部链接均指向完整的 Wiki URL
-->
<h1 align="center">v2rayN 使用指南</h1>

<p align="center">
<img width="617" height="324" alt="image" src="https://github.com/user-attachments/assets/632576d8-52df-4bf2-a94b-45afb4ed979c" /><br>
  <em>Windows 上最老牌、最自由的代理客户端——从 V2Ray 到 Xray，万物皆可接</em>
</p>

<hr>

<p>
  <strong>v2rayN</strong> 是 Windows 平台上历史最悠久、用户基数最庞大的 V2Ray/Xray 图形管理客户端。它不像许多后来者那样把自己绑定在单一内核上，而是提供了一个自由切换 V2Ray、Xray、Sing-Box 等多种核心的窗口，同时兼容 Clash 配置、V2Ray 订阅、Socks/HTTP 手动节点等几乎所有你能想到的节点来源。如果你手里既有机场的 Clash 订阅，又有自建的 VLESS+Reality 服务器，还有几台老旧的 Shadowsocks 节点，v2rayN 就是那个能把它们全部装进同一个界面的百宝箱。
</p>

<blockquote>
  <p>
    如果你是代理新手，建议先阅读 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/%E4%BB%80%E4%B9%88%E6%98%AF%E6%9C%BA%E5%9C%BA">什么是“机场”？</a> 
    打好基础。等你理清了机场、节点和订阅的关系，v2rayN 就是你 Windows 任务栏上那枚<strong>随时可以打开、永不罢工的万能工具箱</strong>。
  </p>
</blockquote>

<hr>

<h2>1. v2rayN 是什么？</h2>

<p>一个经得起时间考验的定义：</p>

<blockquote>
  <p><strong>v2rayN = 自由切换的 V2Ray/Xray/Sing-Box 内核 + 完善的可视化节点管理 + 全格式订阅兼容</strong></p>
</blockquote>

<p>
  它自身不产生任何代理节点，必须通过<strong>机场订阅链接</strong>、手动配置或扫码添加服务器信息。它和 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Windows">Clash for Windows</a> 
  同样是 Windows 上的代理客户端，但 v2rayN 走的是另一条路线：不追求规则引擎的精巧 UI，而是把“什么都能接、什么都能换”的开放性做到了极致。你可以用 V2Ray 内核连接 VMess 节点，切换到 Xray 内核跑 Reality，甚至换成 Sing-Box 核心来驱动 Hysteria2——所有这些都在同一个窗口里完成，不需要安装第二款软件。
</p>

<p>它的工作流既可直接连接，也可通过分流规则调度：</p>

<pre>
机场订阅 / 扫码 / 手动节点 / Clash 配置
      ↓
导入 v2rayN
      ↓
选择 V2Ray / Xray / Sing-Box 内核
      ↓
按路由规则或全局策略处理流量
      ↓
目标服务器
</pre>

<hr>

<h2>2. 为什么选择 v2rayN？</h2>

<p>在一众新兴客户端涌现的今天，v2rayN 依然拥有不可替代的几大优势：</p>

<h3>2.1 内核自由切换，不被单一生态锁定</h3>

<p>
  大多数客户端绑定了一个特定内核：Clash 客户端只能用 Clash 核心，Sing-Box 客户端只能用 Sing-Box。v2rayN 打破了这层壁垒，它的“设置”里藏着一个<strong>内核切换</strong>选项，你可以从 V2Ray、Xray、Sing-Box 甚至 mihomo（Clash.Meta 的命令行版）中选择当前使用的引擎。这意味着当你需要测速 VLESS Reality 时切到 Xray，想用 Hysteria2 时切到 Sing-Box，想运行 Clash 规则时切到 mihomo——一个客户端覆盖了别人三四个软件的功能。
</p>

<h3>2.2 全格式节点兼容，从机场到自建无所不接</h3>

<p>
  v2rayN 对节点格式的包容度几乎到了“来者不拒”的地步。它可以直接导入：
</p>
<ul>
  <li>V2Ray 标准订阅（VMess、VLESS、Trojan 等）</li>
  <li>Clash 订阅（YAML 格式，自动解析出节点）</li>
  <li>Shadowsocks 订阅（SIP002 等）</li>
  <li>手动添加的 Socks5、HTTP、VMess、VLESS、Trojan、Shadowsocks、Hysteria2 等</li>
  <li>扫描屏幕二维码导入（适配自建节点的分享）</li>
</ul>

<p>这份兼容性让它成为同时拥有多种代理来源的用户的“终极聚合器”。</p>

<h3>2.3 功能深度极其惊人</h3>

<p>
  除了基础的代理连接，v2rayN 还提供了许多客户端不曾触及的能力：批量测速并导出 CSV、自定义路由规则（支持域名、IP、GeoIP、协议等）、PAC 文件本地生成、局域网共享代理、UDP 转发开关、Mux 多路复用配置……它几乎把 V2Ray/Xray 核心的所有参数都做成了可点击的选项，适合喜欢深度控制每一个细节的用户。
</p>

<h3>2.4 轻量便携，一个文件夹走天下</h3>

<p>
  v2rayN 提供标准的便携版，解压后直接运行，所有配置和内核都保存在程序目录内。你把它放在 U 盘里，插到任何一台 Windows 电脑上都能立刻拥有完整的代理环境，不留任何系统痕迹。
</p>

<h3>2.5 成熟稳定，社区资源极其丰富</h3>

<p>
  作为一款已维护多年的开源项目，v2rayN 的稳定性经过了充分验证。网上有海量的图文教程、配置模板、问题解答，遇到任何问题几乎都能快速搜索到解决方案。
</p>

<hr>

<h2>3. 下载与安装</h2>

<p>
  v2rayN 的安装包和便携包统一通过 GitHub 官方发布，你可以通过以下地址获取最新版本，确保来源安全：
</p>

<p align="center">
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/releases" target="_blank">
    <strong>📦 v2rayN 官方 Releases 页面</strong>
  </a>
</p>

<p style="text-align: center; color: gray;">
  ▲ 在 Releases 列表中找到以 <code>v2rayN</code> 开头的文件。推荐下载 <code>v2rayN-windows-64.zip</code>（便携版，解压即用）或 <code>.exe</code> 安装包。
</p>

<p>两种部署方式任选：</p>

<ul>
  <li><strong>便携版（推荐）</strong>：下载 <code>.zip</code> 文件，解压到任意文件夹（不要放在系统受保护的 Program Files 目录下），进入文件夹双击 <code>v2rayN.exe</code> 即可运行。所有数据都在该文件夹内。</li>
  <li><strong>安装版</strong>：下载 <code>.exe</code> 安装包，按向导完成安装。程序会注册到开始菜单，并可选择开机自启。</li>
</ul>

<p>首次启动时，Windows 防火墙可能会弹出网络访问请求，请务必点击“允许”，否则 v2rayN 无法接管系统流量。</p>

<p align="center">
<img width="886" height="693" alt="image" src="https://github.com/user-attachments/assets/bb6c823f-056d-4e17-8038-dcfe03faa25b" /><br>
  <em>▲ 启动后，你会看到一个信息密度很高的主窗口，所有节点一目了然</em>
</p>

<hr>

<h2>4. 导入机场订阅</h2>

<p>机场提供的订阅链接，v2rayN 支持多种格式，推荐使用 V2Ray 标准格式或 Clash 格式：</p>

<pre><code>https://your-airport.com/sub?target=v2ray&url=xxxx</code></pre>

<p>在 v2rayN 中操作：</p>

<ol>
  <li>点击顶部菜单栏的 <strong>订阅分组</strong> → <strong>订阅分组设置</strong>。</li>
  <li>在弹出的窗口中点击“添加”，粘贴订阅链接，可自定义备注名称。</li>
  <li>勾选“启用”和“自动更新”，设置更新间隔（建议 360 分钟）。</li>
  <li>点击“确定”后，返回主界面，点击菜单栏 <strong>订阅分组</strong> → <strong>更新全部订阅（不通过代理）</strong>。</li>
  <li>节点加载完毕后，在主界面的服务器列表中按订阅来源分组显示。</li>
</ol>

<p align="center">
<img width="884" height="691" alt="image" src="https://github.com/user-attachments/assets/359e8a20-e334-4bf9-bc49-6b5071a7a049" /><br>
  <em>▲ 订阅分组支持多机场共存，每个机场独立管理更新策略</em>
</p>

<blockquote>
  <p>
    如果订阅链接下载失败，可以参考 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    中的订阅排错章节，大部分原理（User-Agent、403 错误等）在 v2rayN 中同样适用。
  </p>
</blockquote>

<hr>

<h2>5. 界面与核心功能</h2>

<p>v2rayN 的界面采用经典的 Windows 多窗格布局，左侧是服务器列表，右侧是日志和连接详情。</p>

<h3>5.1 服务器列表</h3>

<p>主工作区，所有节点按订阅分组或手动分组展示。每个节点显示：</p>
<ul>
  <li>协议类型图标（VMess、VLESS、Shadowsocks 等）。</li>
  <li>节点名称和地址。</li>
  <li>实时延迟（需手动测试或开启自动测速）。</li>
  <li>上行/下行速率（连接时）。</li>
</ul>

<p>右键点击节点，你可以：测速、编辑、复制、设为活动服务器、导出二维码、测试真实延迟等。</p>

<p align="center">
 <img width="1020" height="691" alt="image" src="https://github.com/user-attachments/assets/db875d6f-d7f9-46df-988c-f6f37e00fc94" /><br>
  <em>▲ 服务器列表支持多选、批量测速和分组折叠</em>
</p>

<h3>5.2 路由设置</h3>

<p>v2rayN 的内置路由功能相当于一个轻量级的规则引擎。你可以：</p>
<ul>
  <li>设置域名/IP 的黑白名单，指定哪些走代理、哪些直连。</li>
  <li>导入 GeoIP/GeoSite 数据文件（与 Clash 的 <code>geoip.dat</code> 通用）。</li>
  <li>选择“全局模式”“绕过大陆”“PAC 模式”等预设策略。</li>
  <li>导出 PAC 文件供浏览器使用。</li>
</ul>

<h3>5.3 日志与连接</h3>

<p>底部日志窗口实时显示核心的输出信息，可以快速定位 TLS 握手失败、认证错误等问题。“连接”标签页则列出当前所有活跃连接，适合排查异常流量。</p>

<h3>5.4 设置</h3>

<p>这里是 v2rayN 的控制中枢：</p>
<ul>
  <li><strong>内核切换</strong>：选择 V2Ray、Xray、Sing-Box 或 mihomo 作为运行核心。</li>
  <li><strong>本地监听端口</strong>：HTTP/SOCKS5 代理端口，默认 10808/10809。</li>
  <li><strong>Mux 多路复用</strong>：减少连接数，提高并发效率。</li>
  <li><strong>UDP 转发</strong>：控制是否代理游戏、语音等 UDP 流量。</li>
  <li><strong>开机启动与最小化</strong>：配置后台运行行为。</li>
</ul>

<hr>

<h2>6. 代理模式详解</h2>

<p>v2rayN 提供了四种预设的代理策略，可通过系统托盘右键快速切换：</p>

<table>
  <tr>
    <th>模式</th>
    <th>行为</th>
    <th>适用场景</th>
  </tr>
  <tr>
    <td>全局模式</td>
    <td>所有流量走代理</td>
    <td>需要统一 IP、测试节点</td>
  </tr>
  <tr>
    <td>PAC 模式</td>
    <td>根据本地 PAC 文件分流（被墙域名走代理，其余直连）</td>
    <td>传统浏览器代理方案</td>
  </tr>
  <tr>
    <td>绕过大陆</td>
    <td>国内 IP 直连，境外 IP 走代理</td>
    <td>日常使用，推荐</td>
  </tr>
  <tr>
    <td>直连</td>
    <td>完全关闭代理</td>
    <td>内网、暂停代理</td>
  </tr>
</table>

<p>
  对于大多数用户，<strong>“绕过大陆”模式</strong>是最佳平衡点——国内服务直连保障速度，海外流量自动走代理，无需手动配置复杂的规则。如果你需要更精细的分流（如按域名指定节点），可以切换到 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
  这类规则引擎更完善的客户端。
</p>

<hr>

<h2>7. 配置文件与 Clash 生态的互通</h2>

<p>
  v2rayN 虽然出身 V2Ray 生态，但它对 Clash 配置文件的支持却非常友好。你可以将一份标准的 Clash YAML 配置直接拖入 v2rayN 窗口，它会自动解析出其中的节点并添加到列表中。反之，v2rayN 也可以将当前选中的节点导出为 Clash 兼容的 YAML 片段。
</p>

<p>这种双向兼容意味着：</p>
<ul>
  <li>你可以在 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Windows">Clash for Windows</a> 
    中管理复杂的策略组和规则，同时用 v2rayN 快速测试单个节点的连通性和速度。</li>
  <li>机场提供的 Clash 订阅，v2rayN 可以直接导入，无需转换工具。</li>
  <li>通过切换内核为 mihomo（Clash.Meta 的命令行版），v2rayN 甚至可以“化身”为一个 Clash.Meta 客户端，运行完整的 Clash 规则引擎。</li>
</ul>

<blockquote>
  <p>
    如果你对 Clash 配置语法不熟悉，建议先阅读 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    中的配置详解，这能帮你更好地利用 v2rayN 的规则潜力。
  </p>
</blockquote>

<hr>

<h2>8. v2rayN 与其他客户端的协同</h2>

<p>
  v2rayN 的开放架构让它成为 Clash 生态中一个独特的“工具型”补充：
</p>

<ul>
  <li>
    <strong>节点管理与测试中心</strong>：用 v2rayN 批量测速所有机场节点，筛选出最快的几个，再将它们手动添加到 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
    的策略组中。v2rayN 的测速报告（含 HTTP 延迟、下载速度等）比大多数 Clash 客户端更详尽。
  </li>
  <li>
    <strong>协议补充器</strong>：如果你在 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash</a> 
    中无法直接连接某个 V2Ray 协议的节点，可以用 v2rayN 连接它，然后在本机开启一个 SOCKS5 端口，再让 FlClash 通过 SOCKS5 代理出去。
  </li>
  <li>
    <strong>跨内核验证</strong>：当你怀疑某个节点在 Clash 内核下表现异常时，切换到 v2rayN + Xray 内核连接同一节点，可以快速判断是节点问题还是内核兼容性问题。
  </li>
</ul>

<p>
  与 v2rayN 可以搭配使用的客户端还包括 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX">ClashX</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX-Pro">ClashX Pro</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashN">ClashN</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Mi">Clash Mi</a> 等。
  这份跨越客户端和内核的自由，正是 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-%E5%8F%91%E5%B1%95%E5%8F%B2">Clash 发展史</a> 
  中所展现的代理生态最健康的那一面。
</p>

<hr>

<h2>9. 常见问题与排错</h2>

<h3>9.1 开启代理后浏览器无法访问网站</h3>
<ul>
  <li>确认服务器列表中已选中一个节点，并按 <strong>Enter</strong> 键将其设为活动服务器（节点前面会有一个勾选标记）。</li>
  <li>检查系统托盘图标是否为“代理开启”状态，右键尝试切换为“绕过大陆”或“全局模式”。</li>
  <li>查看底部日志，搜索 <code>rejected</code> 或 <code>timeout</code> 关键词判断问题环节。</li>
</ul>

<h3>9.2 订阅更新后节点列表没有变化</h3>
<ul>
  <li>点击菜单 <strong>订阅分组</strong> → <strong>更新全部订阅</strong> 手动触发。</li>
  <li>检查订阅链接是否能在浏览器中打开并返回节点文本。</li>
  <li>部分机场需要特定的 User-Agent，可在订阅分组设置中修改。</li>
</ul>

<h3>9.3 切换内核后启动报错</h3>
<ul>
  <li>确保你下载的内核文件（如 <code>xray.exe</code>、<code>sing-box.exe</code>）放在 v2rayN 的 <code>bin</code> 文件夹内。</li>
  <li>不同内核对配置参数的兼容性不同，切换内核后可能需要调整路由设置。</li>
</ul>

<h3>9.4 如何让其他设备通过这台电脑代理上网？</h3>
<ul>
  <li>在 v2rayN 设置中开启“允许来自局域网的连接”，记下 HTTP/SOCKS5 端口号。</li>
  <li>在手机或平板的 Wi-Fi 设置中配置代理，填入电脑的局域网 IP 和对应端口即可。</li>
</ul>

<hr>

<h2>10. v2rayN 与 Windows 上其他主流代理客户端的对比</h2>

<p>当你需要在 Windows 上选择代理工具时，这张表可以帮助你快速决策：</p>

<table>
  <tr>
    <th></th>
    <th>v2rayN</th>
    <th>Clash for Windows</th>
    <th>Clash Verge Rev</th>
  </tr>
  <tr>
    <td>内核</td>
    <td>多核心（V2Ray/Xray/Sing-Box/mihomo 自由切换）</td>
    <td>Clash Premium（可手动更换）</td>
    <td>Clash.Meta</td>
  </tr>
  <tr>
    <td>节点格式支持</td>
    <td>极广（V2Ray/Clash/SS 订阅，手动，扫码）</td>
    <td>Clash 订阅，手动 YAML</td>
    <td>Clash 订阅，手动 YAML</td>
  </tr>
  <tr>
    <td>规则引擎</td>
    <td>路由规则 + GeoIP/GeoSite，支持 PAC</td>
    <td>完整 Clash 规则引擎</td>
    <td>完整 Clash.Meta 规则引擎</td>
  </tr>
  <tr>
    <td>界面风格</td>
    <td>经典 Windows 多窗格，信息密度高</td>
    <td>Electron，现代化面板</td>
    <td>Tauri，轻量现代面板</td>
  </tr>
  <tr>
    <td>适合用户</td>
    <td>喜欢深度控制、多类型节点混用、需要自由切换内核的用户</td>
    <td>习惯图形化规则配置、专注 Clash 订阅的用户</td>
    <td>追求轻量、需要最新协议且喜欢简洁界面的用户</td>
  </tr>
</table>

<p>
  如果你手头的节点类型五花八门，或者你喜欢那种“所有参数都能调”的掌控感，v2rayN 目前仍是 Windows 上最全能的选择。如果你更看重规则的可视化编辑和分流体验，那么 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
  会是更顺畅的方案。两者并不互斥，你也可以同时安装，各取所长。
</p>

<hr>

<h2>总结</h2>

<blockquote>
  <p><strong>v2rayN 是 Windows 代理客户端的常青树。它用开放的架构和强大的兼容性，把 V2Ray、Xray、Sing-Box、Clash 等多种生态拧成一股绳，让你在一个窗口里完成从节点测速到多内核切换的全部操作。老派的技术内核，配上“什么都能接”的自由度，让它至今仍是许多高级用户的桌面标配。</strong></p>
</blockquote>

<p>使用 v2rayN 只需几个熟悉的动作：</p>

<pre>
从 Releases 下载便携包 → 解压运行 → 添加订阅链接 → 右键节点设为首选 → 开启系统代理
</pre>

<p>
  掌握了这些，你就拥有了一台 Windows 上的全能代理调度站。如果你想进一步了解 Clash 规则写法、或探索其他专注于特定内核的客户端，本 Wiki 中详尽的指南矩阵随时为你服务。
</p>

<p align="right">
  <em>—— 下一篇推荐：<a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Sing-Box">Sing-Box 使用指南</a>，看这款新兴的通用核心如何在服务端和客户端同时发挥威力。</em>
</p>

<hr>

<p align="center" style="color: gray; font-size: 0.9em;">
  本文档由 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows">Clashforwinodws/Clash-for-Winodows</a> 
  社区维护<br>
  页面地址：
  <a href="https://clashforwinodws.github.io/Clash-for-Winodows/">https://clashforwinodws.github.io/Clash-for-Winodows/</a>
</p>