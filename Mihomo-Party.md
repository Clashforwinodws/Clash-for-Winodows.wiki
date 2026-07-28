<!-- 
  本文为 Mihomo Party 使用指南 
  仓库地址：https://github.com/Clashforwinodws/Clash-for-Winodows
  GitHub Pages：https://clashforwinodws.github.io/Clash-for-Winodows/
  所有内部链接均指向完整的 Wiki URL
-->
<h1 align="center">Mihomo Party 使用指南</h1>

<p align="center">
<img width="1024" height="538" alt="image" src="https://github.com/user-attachments/assets/8232dd12-12dd-44d2-b2ba-af6b24697f23" /><br>
  <em>mihomo 内核遇上派对模式——更现代、更安全的团队代理协作新纪元</em>
</p>

<hr>

<p>
  <strong>Mihomo Party</strong> 是 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Party">Clash Party</a> 
  的精神续作，专为拥抱 <strong>mihomo</strong>（原 Clash.Meta）内核最新特性的用户打造。它完整继承了 Clash Party 的多用户协作基因——派对房间、团队策略组、一键配置分享——同时在底层彻底切换至 mihomo 内核，原生支持 VLESS+Reality、Hysteria2、Tuic 等前沿协议，并对 DNS 泄露防护、TUN 模式性能和规则匹配速度做了深度优化。如果说 Clash Party 是一场欢乐的聚会，Mihomo Party 就是把聚会搬进了一间由钛合金骨架支撑的现代音乐厅。
</p>

<blockquote>
  <p>
    对代理协作不太熟悉？建议先阅读 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/%E4%BB%80%E4%B9%88%E6%98%AF%E6%9C%BA%E5%9C%BA">什么是“机场”？</a> 
    和 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Party">Clash Party 使用指南</a> 
    建立基础。等你理解了团队代理的价值，Mihomo Party 就是你与伙伴们共同驾驭的<strong>下一代航空编队指挥中心</strong>。
  </p>
</blockquote>

<hr>

<h2>1. Mihomo Party 是什么？</h2>

<p>一个最精准的定义：</p>

<blockquote>
  <p><strong>Mihomo Party = mihomo 全协议内核 + Clash Party 协作模型 + 面向未来的安全与性能增强</strong></p>
</blockquote>

<p>
  它自己依然不制造代理节点，必须依靠<strong>机场订阅链接</strong>或手动输入服务器来工作。但与 Clash Party 不同的是，Mihomo Party 不再依赖 Clash.Meta 旧版本，而是直接运行在最新的 mihomo 内核上，这意味着它能第一时间享受到社区对协议实现的安全性加固、TUN 栈重写以及更精细的 GeoSite/GeoIP 匹配能力。同时，派对房间协议也升级为端到端加密，房主发出的节点切换指令不再通过明文中转，而是使用 TLS 加密通道，防止中间人篡改。
</p>

<p>它的工作流兼顾个人与团队：</p>

<pre>
机场订阅 / 自建节点
      ↓
导入 Mihomo Party
      ↓
mihomo 内核解析配置
      ↓
个人规则分流
      ↓
（可选）加入派对房间，共享团队策略组
      ↓
流量统一或按角色发往最优节点
      ↓
互联网
</pre>

<hr>

<h2>2. 为什么选择 Mihomo Party？</h2>

<p>在协作代理这个细分领域，Mihomo Party 用下面几个硬核升级牢牢站稳了脚跟：</p>

<h3>2.1 彻底拥抱 mihomo 内核，协议一网打尽</h3>

<p>
  与 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash</a> 
  等主流 Meta 客户端一样，Mihomo Party 内置 mihomo 最新稳定版，原生支持所有你期待的现代协议：
</p>
<ul>
  <li>VLESS + XTLS-Vision + Reality（完全体，且支持 uTLS 指纹伪装）</li>
  <li>Hysteria / Hysteria2</li>
  <li>Tuic v5</li>
  <li>Shadowsocks 2022 加密</li>
  <li>VMess、Trojan 等经典协议</li>
</ul>

<p>更关键的是，mihomo 内核在 Reality 的实现上修复了某些已知的指纹特征，并允许自定义 TCP 分片大小和 SNI 混淆策略，这对于高限制网络环境下的团队统一出口非常关键。</p>

<h3>2.2 派对协作 2.0：加密、分层、更灵活</h3>

<p>
  Mihomo Party 重新设计了派对房间的通信架构。房主创建房间时会生成一个 TLS 证书，所有成员通过扫描二维码或输入房间码加入，之后的配置同步和节点切换指令均在 TLS 层上传输。新增的功能包括：
</p>
<ul>
  <li><strong>分层管理</strong>：房主可以为不同成员分配不同权限——只读、可切换节点、可编辑规则。</li>
  <li><strong>条件同步</strong>：可以设置“仅当成员连接在特定 Wi-Fi 下才自动同步团队策略”，避免出差时被错误切换。</li>
  <li><strong>变更日志</strong>：每次房主更改团队节点，所有成员都会在通知中心收到一条带时间戳和延迟数据的历史记录。</li>
</ul>

<h3>2.3 性能与隐私的双重强化</h3>

<p>
  mihomo 内核自带的 <strong>新 TUN 栈</strong>（system-stack 和 gvisor 可选）在虚拟网卡层面实现了更低的 CPU 占用和更少的丢包。配合 Mihomo Party 的可视化流量图表，你能直观看到每个应用、每个团队成员的实时带宽占用。DNS 模块支持独立的 DoH/DoT/DoQ 服务器，并可开启“DNS 查询也走代理”，彻底杜绝泄露。
</p>

<h3>2.4 跨平台与便携共存</h3>

<p>
  Mihomo Party 同样覆盖 Windows、macOS、Linux 三大桌面平台，提供安装版和便携版。便携版仅包含一个主程序和 <code>mihomo</code> 核心文件，解压即用，所有配置和缓存均保存在本地，非常适合放在加密 U 盘中与团队成员共享基础环境。
</p>

<hr>

<h2>3. 下载与安装</h2>

<p>
  Mihomo Party 的所有安装包统一通过 GitHub 官方渠道发布，确保安全和完整性。请访问以下地址获取适合你系统的最新版本：
</p>

<p align="center">
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/releases" target="_blank">
    <strong>📦 Mihomo Party 官方 Releases 页面</strong>
  </a>
</p>

<p style="text-align: center; color: gray;">
  ▲ 在 Releases 列表中找到以 <code>Mihomo-Party</code> 开头的文件。Windows 用户推荐下载 <code>.exe</code> 安装包或便携版 <code>.zip</code>；macOS 下载 <code>.dmg</code>；Linux 下载 <code>.AppImage</code>。
</p>

<p>各平台快速上手指南：</p>
<ul>
  <li><strong>Windows</strong>：双击安装包或解压便携版到非系统保护目录，运行 <code>MihomoParty.exe</code>。</li>
  <li><strong>macOS</strong>：打开 <code>.dmg</code>，将 Mihomo Party 拖入“应用程序”文件夹，首次启动在「系统设置 - 隐私与安全性」中允许。</li>
  <li><strong>Linux</strong>：赋予 <code>.AppImage</code> 执行权限后双击运行，或使用 <code>./Mihomo-Party.AppImage</code> 启动。</li>
</ul>

<p align="center">
<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/7e2414ef-d725-49d2-99b6-602dda17d7bd" /><br>
  <em>▲ 首次启动，会提供从 Clash Party 迁移配置的向导，一键导入旧房间和规则</em>
</p>

<hr>

<h2>4. 导入机场订阅</h2>

<p>机场提供的 Clash 订阅链接依然是 Mihomo Party 的核心燃料：</p>

<pre><code>https://your-airport.com/sub?token=xxxx&flag=meta</code></pre>

<p>操作流程：</p>
<ol>
  <li>点击左侧菜单 <strong>订阅</strong>，再点击右上角“+” → <strong>从 URL 导入</strong>。</li>
  <li>粘贴链接并命名，还可勾选“自动更新”和设置间隔。</li>
  <li>保存后，Mihomo Party 会立即下载、解析并缓存节点。</li>
</ol>

<p align="center">
 <img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/84537e57-3afe-4598-90b3-b848d10bea46" /><br>
  <em>▲ 每个订阅的缓存状态、上次更新时间清晰展示，方便团队管理员统一维护</em>
</p>

<blockquote>
  <p>
    导入错误？前往 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    查阅订阅排错章节，大部分 User-Agent 和格式问题都有解。
  </p>
</blockquote>

<hr>

<h2>5. 界面与核心功能</h2>

<p>Mihomo Party 的界面在保留 Clash Party 经典布局的基础上，为 mihomo 内核的新能力增设了专用面板。</p>

<h3>5.1 仪表板</h3>
<p>展示全局连接状态、速率、总流量和当前派对房间的在线人数。右侧有一个“mihomo 内核状态”指示器，实时显示内核版本、TUN 栈类型和内存占用。</p>

<h3>5.2 派对（协作中枢）</h3>
<p>这里承载了所有团队功能：</p>
<ul>
  <li>创建/加入房间，支持 TLS 加密。</li>
  <li>成员权限分配（房主、管理员、成员）。</li>
  <li>团队策略组：标记为“团队控制”的节点组，房主可远程切换，成员端即时跟随。</li>
  <li>同步日志：每次策略变更都有记录，可回溯谁在何时将出口切到了哪个节点。</li>
</ul>

<h3>5.3 代理与规则</h3>
<p>节点列表支持按协议类型筛选（VLESS、Hysteria2 等）。规则编辑器内建 GeoSite 数据库管理，可一键更新，并支持拖拽调整优先级。</p>

<h3>5.4 连接与日志</h3>
<p>实时连接面板增加了“按应用过滤”功能，在 TUN 模式下能识别具体的进程名。日志窗口可导出加密的 .log 文件，分享给团队管理员进行远程排查。</p>

<h3>5.5 设置</h3>
<p>集中管理内核行为、DNS、TUN 栈切换、外观主题以及本地缓存策略。高级选项里可以调整 mihomo 的嗅探配置、连接超时和加密套件偏好。</p>

<hr>

<h2>6. 代理模式详解</h2>

<table>
  <tr>
    <th>模式</th>
    <th>行为</th>
    <th>适用场景</th>
  </tr>
  <tr>
    <td>规则</td>
    <td>按本地配置分流，团队策略组受房主控制</td>
    <td>日常使用，推荐</td>
  </tr>
  <tr>
    <td>全局</td>
    <td>所有流量走代理</td>
    <td>测试节点、统一 IP</td>
  </tr>
  <tr>
    <td>直连</td>
    <td>关闭代理</td>
    <td>内网调试</td>
  </tr>
  <tr>
    <td><strong>TUN 模式</strong></td>
    <td>系统级虚拟网卡，强制接管全部流量，包括 UDP</td>
    <td>游戏、语音、终端工具</td>
  </tr>
</table>

<p>推荐组合：<strong>规则模式 + TUN 模式</strong>，并加入一个派对房间以便团队统一管理关键出口。</p>

<hr>

<h2>7. 配置文件：mihomo 的完整表达</h2>

<p>
  与 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX-Pro">ClashX Pro</a> 
  等完全兼容，Mihomo Party 的配置依然是标准 YAML，且增加了 <code>party</code> 扩展块。一个包含团队策略和 Reality 节点的示例：
</p>

<pre><code class="language-yaml">party:
  room-id: "room-xxxxx"
  sync-interval: 60

proxies:
  - name: "德国-Reality"
    type: vless
    server: de.example.com
    port: 443
    uuid: your-uuid
    flow: xtls-rprx-vision
    tls: true
    servername: www.google.com
    reality-opts:
      public-key: xxxxx
      short-id: yyyy
    client-fingerprint: chrome

proxy-groups:
  - name: "团队出口"
    type: select
    proxies: ["德国-Reality"]
    party-controlled: true

rules:
  - GEOSITE,openai,团队出口
  - GEOIP,CN,DIRECT
  - MATCH,团队出口
</code></pre>

<blockquote>
  <p>
    配置语法入门，请移步 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a>。
  </p>
</blockquote>

<hr>

<h2>8. 与其他客户端的协同</h2>

<p>
  Mihomo Party 的 mihomo 内核配置可在全生态流转：
</p>
<ul>
  <li>在 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
    中调试规则，导出后直接拖入 Mihomo Party。</li>
  <li>配合 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/v2rayN">v2rayN</a> 
    的节点测速能力筛选优质节点，再手动加入团队策略组。</li>
  <li>移动端成员可使用 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash</a> 或 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Meta-for-Android">Clash Meta for Android</a> 
    手动导入房主分享的配置，虽无实时同步，但基础规则一致。</li>
</ul>

<p>
  其他可搭配客户端还包括 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX">ClashX</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashN">ClashN</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Sing-Box">Sing-Box</a> 等。这种“多人协作 + 多核互补”的玩法，正是 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-%E5%8F%91%E5%B1%95%E5%8F%B2">Clash 发展史</a> 
  走向开放生态的最佳注脚。
</p>

<hr>

<h2>9. 常见问题与排错</h2>

<h3>9.1 加入派对房间后，节点没有同步</h3>
<ul>
  <li>确认房主已将对应策略组设置为“团队控制”，并打开了“自动同步”。</li>
  <li>检查防火墙是否放行了 Mihomo Party 的同步端口（默认使用 8443）。</li>
</ul>

<h3>9.2 使用 Reality 节点时日志提示“fingerprint rejected”</h3>
<ul>
  <li>在节点配置中设置 <code>client-fingerprint: chrome</code>（或最新浏览器指纹），某些严格机场要求特定指纹。</li>
</ul>

<h3>9.3 TUN 模式下局域网设备无法访问本机服务</h3>
<ul>
  <li>在路由规则中添加局域网 IP 段直连规则，或在高级设置中开启“绕过局域网”。</li>
</ul>

<hr>

<h2>10. Mihomo Party 与 Clash Party 的对比</h2>

<table>
  <tr>
    <th></th>
    <th>Mihomo Party</th>
    <th>Clash Party</th>
  </tr>
  <tr>
    <td>内核</td>
    <td>mihomo（原 Clash.Meta 最新版）</td>
    <td>Clash.Meta（旧版或特定分支）</td>
  </tr>
  <tr>
    <td>Reality 支持</td>
    <td>✅ 完整 uTLS 指纹伪装</td>
    <td>⚠️ 基础支持，无自定义指纹</td>
  </tr>
  <tr>
    <td>派对通信加密</td>
    <td>TLS 加密通道</td>
    <td>明文（带基础校验）</td>
  </tr>
  <tr>
    <td>TUN 栈</td>
    <td>system / gvisor 可选</td>
    <td>仅 system</td>
  </tr>
  <tr>
    <td>成员权限管理</td>
    <td>分层权限、条件同步</td>
    <td>基础房主/成员</td>
  </tr>
  <tr>
    <td>推荐场景</td>
    <td>需要最高安全性、新协议和精细化团队管理的用户</td>
    <td>追求简便、协议要求不高的家庭/小团队</td>
  </tr>
</table>

<p>
  如果你已经身处 Clash Party 的生态，Mihomo Party 提供了平滑的升级路径；如果你正在寻找一个既能协作、又能扛得住最严格网络环境的工具，它几乎就是目前的顶配。
</p>

<hr>

<h2>总结</h2>

<blockquote>
  <p><strong>Mihomo Party 将 mihomo 内核的澎湃性能与派对协作的社交便利融为一体。它用加密的同步通道、分层的权限管理和对 Reality/Hysteria2 的极致支持，重新定义了“团队代理”的安全基准——让一群人共享高速节点的同时，不必在隐私上做出任何妥协。</strong></p>
</blockquote>

<p>开启 Mihomo Party 只需三步：</p>

<pre>
从 Releases 下载安装 → 导入机场订阅 → 创建或加入派对房间，选择规则模式
</pre>

<p>
  之后，你和你关心的人就会在同一片干净、高速的网络下各自奔跑。想探索更多单人或团队代理的玩法？本 Wiki 的客户端指南矩阵随时为你扩展边界。
</p>

<p align="right">
  <em>—— 下一篇推荐：<a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Sing-Box">Sing-Box 使用指南</a>，了解如何将 Mihomo Party 无法覆盖的自建节点通过 Sing-Box 统一管理。</em>
</p>

<hr>

<p align="center" style="color: gray; font-size: 0.9em;">
  本文档由 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows">Clashforwinodws/Clash-for-Winodows</a> 
  社区维护<br>
  页面地址：
  <a href="https://clashforwinodws.github.io/Clash-for-Winodows/">https://clashforwinodws.github.io/Clash-for-Winodows/</a>
</p>