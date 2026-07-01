<!-- 
  本文为 Clash Nyanpasu 使用指南 
  仓库地址：https://github.com/Clashforwinodws/Clash-for-Winodows
  GitHub Pages：https://clashforwinodws.github.io/Clash-for-Winodows/
  所有内部链接均指向完整的 Wiki URL
-->
<h1 align="center">Clash Nyanpasu 使用指南</h1>

<p align="center">
<img width="738" height="387" alt="image" src="https://github.com/user-attachments/assets/51c1777f-2ea7-481b-9070-9b5675e2fd4c" /><br>
  <em>一款颜值与实力并存的 Clash.Meta 桌面客户端，让规则引擎也变得可爱起来</em>
</p>

<hr>

<p>
  <strong>Clash Nyanpasu</strong>（简称 Nyanpasu）是一款基于 Tauri 框架、内核为 <strong>Clash.Meta</strong> 的跨平台代理客户端。它不同于传统工具冰冷的技术面孔，而是用一套活泼可爱的 UI 设计和丰富的视觉主题，将强大的分流能力包装成了一只“桌面宠物”。但别被它的外表欺骗——在协议支持、规则编辑和系统接管深度上，Nyanpasu 完全不输任何硬核客户端。
</p>

<blockquote>
  <p>
    如果你还不太清楚代理工具的基础构成，请先阅读 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/%E4%BB%80%E4%B9%88%E6%98%AF%E6%9C%BA%E5%9C%BA">什么是“机场”？</a> 
    来建立认知。一旦理解了机场与客户端的分工，Clash Nyanpasu 就是你桌面上那台<strong>最会卖萌的飞行调度员</strong>。
  </p>
</blockquote>

<hr>

<h2>1. Clash Nyanpasu 是什么？</h2>

<p>可以这样定义它：</p>

<blockquote>
  <p><strong>Clash Nyanpasu = 高颜值 Tauri 界面 + Clash.Meta 强劲内核 + 多主题/多面板的个性化代理中心</strong></p>
</blockquote>

<p>
  它依然遵循 Clash 客户端的基本原则——自己不提供代理，需要<strong>机场订阅链接</strong>或手动节点才能工作。但与众不同的是，Nyanpasu 在“呈现方式”上下了大功夫：它内置多套主题、支持自定义 CSS、提供侧边栏和卡片式面板，甚至还有桌面小部件。如果你每天都要盯着代理客户端看，那它希望成为你愿意多看几眼的那一个。
</p>

<p>它的工作流和其他 Clash 客户端一致：</p>

<pre>
机场节点与规则
      ↓
订阅链接导入
      ↓
Clash Nyanpasu (Clash.Meta 内核)
      ↓
规则引擎分流
      ↓
TUN / 系统代理接管流量
      ↓
目标服务器
</pre>

<hr>

<h2>2. 为什么选择 Clash Nyanpasu？</h2>

<p>在已经有众多优秀客户端的情况下，Nyanpasu 用以下几个闪光点抓住了特定用户群的心：</p>

<h3>2.1 独一无二的视觉体验</h3>

<p>
  Nyanpasu 提供了多套精心设计的主题（包括经典的“Nyanpasu”猫娘风格），并且支持 <strong>自定义 CSS</strong> 和 <strong>插件</strong>。你可以把界面调整成任何你喜欢的模样，这在代理工具中是非常罕见的。对于习惯美化桌面环境、连终端配色都要反复调整的用户来说，Nyanpasu 简直是量身定做。
</p>

<h3>2.2 基于 Clash.Meta 的强大内核</h3>

<p>
  与 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash</a> 
  一样，Nyanpasu 搭载 Clash.Meta 内核，原生支持：
</p>
<ul>
  <li>VLESS + XTLS / Reality</li>
  <li>Hysteria / Hysteria2</li>
  <li>TUIC</li>
  <li>Shadowsocks 2022</li>
  <li>VMess、Trojan 等全部常见协议</li>
</ul>

<p>任何紧跟协议潮流的机场，Nyanpasu 都能从容接入。</p>

<h3>2.3 桌面小部件与侧边栏</h3>

<p>
  Nyanpasu 提供桌面悬浮小部件，可以实时显示上传/下载速率、当前节点和流量使用情况，无需打开主窗口就能对网络状态一目了然。侧边栏布局也经过了重新设计，节点和规则的信息密度更高，操作更直觉。
</p>

<h3>2.4 完善的 TUN 模式与系统接管</h3>

<p>
  Nyanpasu 的 TUN 模式支持自动配置虚拟网卡、DNS 劫持，能强制将终端、Docker、虚拟机等非标准应用的流量一并纳入规则管理。这在开发环境中尤其有用，避免了部分应用“偷偷直连”的尴尬。
</p>

<h3>2.5 活跃的社区与开源</h3>

<p>
  Nyanpasu 是完全开源的项目，社区活跃，主题和插件也在不断增加。如果你有前端开发能力，甚至可以自己动手写一个专属主题。同时，它也保持着较快的更新频率，对 Clash.Meta 内核的新特性跟进及时。
</p>

<hr>

<h2>3. 下载与安装</h2>

<p>Nyanpasu 覆盖 Windows、macOS 和 Linux，下载渠道统一：</p>

<ul>
  <li><strong>GitHub 官方 Releases 页面</strong>（唯一推荐渠道）</li>
</ul>

<p>各平台安装：</p>

<ol>
  <li><strong>Windows</strong>：下载 <code>.exe</code> 安装包或 <code>.msi</code>，双击安装。</li>
  <li><strong>macOS</strong>：下载 <code>.dmg</code> 文件，拖入 Applications 文件夹，首次启动需在「系统设置 - 隐私与安全性」中允许运行。</li>
  <li><strong>Linux</strong>：提供 <code>.AppImage</code> 和 <code>.deb</code>，AppImage 需赋予执行权限后运行。</li>
</ol>

<p align="center">
<img width="501" height="399" alt="image" src="https://github.com/user-attachments/assets/e85a464e-b98c-41ff-84d3-ce3dae687e68" /><br>
  <em>▲ 第一次打开，你就会被它可爱的欢迎界面所吸引</em>
</p>

<hr>

<h2>4. 导入机场订阅</h2>

<p>机场订阅链接是将节点导入 Nyanpasu 的标准方式：</p>

<pre><code>https://your-airport.com/api/v1/client/subscribe?token=xxxx</code></pre>

<p>在 Nyanpasu 中操作：</p>

<ol>
  <li>打开左侧侧边栏，进入 <strong>订阅</strong> 页面。</li>
  <li>点击右上角的“+”按钮，选择 <strong>从 URL 导入</strong>。</li>
  <li>粘贴订阅链接，命名后保存。</li>
  <li>应用会自动拉取、解析节点并加载到内核中。</li>
</ol>

<p align="center">
<img width="620" height="494" alt="image" src="https://github.com/user-attachments/assets/f7d600bd-4416-4f30-9610-ee70d701607b" /><br>
  <em>▲ 订阅设置中你可以独立配置更新间隔和 User-Agent</em>
</p>

<blockquote>
  <p>
    如果导入失败，可参阅 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    中的订阅排错章节，了解常见错误码和解决方案。
  </p>
</blockquote>

<hr>

<h2>5. 界面与核心功能</h2>

<p>Nyanpasu 的界面围绕侧边栏和主面板布局，每一项功能都经过视觉打磨：</p>

<h3>5.1 仪表板（主面板）</h3>

<p>这是启动后看到的第一个页面，展示：</p>
<ul>
  <li>当前节点的连接状态和延迟。</li>
  <li>实时速率和总流量统计。</li>
  <li>代理模式的快捷切换（规则/全局/直连）。</li>
  <li>桌面小部件的开关设置。</li>
</ul>

<p align="center">
<img width="620" height="494" alt="image" src="https://github.com/user-attachments/assets/e6ca43f3-4119-49be-9bf4-b4b0af97c518" /><br>
  <em>▲ 卡片式布局，所有关键信息一目了然</em>
</p>

<h3>5.2 代理（节点管理）</h3>

<p>展示所有节点和策略组，策略组类型清晰标注：手动选择、自动测速（闪电图标）、故障转移。右键点击节点可直接测速、查看详情、或将其从组中暂时移除。支持拖拽排序，自定义节点顺序。</p>

<h3>5.3 规则（分流配置）</h3>

<p>可视化规则编辑器，支持按域名、域名后缀、IP、进程名等条件新建规则。编辑完毕后无需重启，实时生效。也保留了 YAML 源码编辑模式，方便进阶用户直接手写复杂规则。</p>

<h3>5.4 日志</h3>

<p>实时滚动显示连接日志，支持按颜色区分日志级别，可以按域名过滤。排查某个网站打不开时，这里能直接显示命中了哪条规则、走哪个节点。</p>

<h3>5.5 连接</h3>

<p>当前活跃连接列表，按速率、占用流量排序。可以手动终止某个连接，或者查看某应用正在连接哪些目标 IP。</p>

<h3>5.6 设置</h3>

<p>在这里集中管理：</p>
<ul>
  <li><strong>主题与外观</strong>：切换内置主题、导入自定义 CSS。</li>
  <li><strong>TUN 模式</strong>：开启虚拟网卡，接管系统全部流量。</li>
  <li><strong>DNS 配置</strong>：自定义 DoH/DoT 加密 DNS。</li>
  <li><strong>内核管理</strong>：可切换 Clash.Meta 内核版本。</li>
  <li><strong>桌面小部件</strong>：开启悬浮窗，自定义显示内容。</li>
</ul>

<hr>

<h2>6. 代理模式详解</h2>

<p>Nyanpasu 的代理模式与 Clash 生态保持一致，但额外强化了 TUN 模式的体验：</p>

<table>
  <tr>
    <th>模式</th>
    <th>行为</th>
    <th>适用场景</th>
  </tr>
  <tr>
    <td>规则（Rule）</td>
    <td>按配置文件规则智能分流</td>
    <td>日常使用，推荐</td>
  </tr>
  <tr>
    <td>全局（Global）</td>
    <td>所有流量走代理</td>
    <td>测试、需要统一境外 IP</td>
  </tr>
  <tr>
    <td>直连（Direct）</td>
    <td>关闭代理，直连</td>
    <td>内网环境、暂停代理</td>
  </tr>
  <tr>
    <td><strong>TUN 模式</strong></td>
    <td>系统级虚拟网卡，强制接管全系统流量</td>
    <td>开发环境、终端/容器/虚拟机也要走规则时</td>
  </tr>
</table>

<p>
  日常使用推荐 <strong>规则模式</strong>，如果你需要让终端和 IDE 的流量也被正确分流，再额外开启 <strong>TUN 模式</strong>。Nyanpasu 的 TUN 模式配置比较直观，在设置中打开开关并授权后即可工作，无需手动修改复杂参数。
</p>

<hr>

<h2>7. 配置文件：元内核的完整能力</h2>

<p>
  和其他 Meta 内核客户端一样，Nyanpasu 使用的 YAML 配置文件与 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX-Pro">ClashX Pro</a> 
  完全通用。你可以在内置编辑器中直接编辑。
</p>

<p>一个包含 VLESS、Hysteria2 和 TUN 配置的示例：</p>

<pre><code class="language-yaml">port: 7890
socks-port: 7891
mode: rule

tun:
  enable: true
  stack: system
  auto-route: true
  auto-detect-interface: true

proxies:
  - name: "日本-VLESS"
    type: vless
    server: jp.example.com
    port: 443
    uuid: your-uuid
    flow: xtls-rprx-vision
    network: tcp
    servername: www.microsoft.com
    reality-opts:
      public-key: xxxxx
      short-id: yyyyy

  - name: "新加坡-Hysteria2"
    type: hysteria2
    server: sg.example.com
    port: 443
    password: your-password

proxy-groups:
  - name: "默认"
    type: select
    proxies:
      - "日本-VLESS"
      - "新加坡-Hysteria2"

rules:
  - GEOSITE,netflix,默认
  - GEOSITE,openai,默认
  - GEOIP,CN,DIRECT
  - MATCH,默认
</code></pre>

<p>借助 Nyanpasu 的可视化规则编辑器，你可以快速添加常用网站的分流规则，而不必直接手写 YAML。但对于 Proxy Provider、WireGuard 出站等高级特性，还是需要直接在配置文件中编写。</p>

<blockquote>
  <p>
    配置语法入门建议结合 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    系统学习，避免缩进错误和参数遗漏。
  </p>
</blockquote>

<hr>

<h2>8. Clash Nyanpasu 与其他客户端的协同</h2>

<p>
  Nyanpasu 的配置文件完全兼容整个 Clash.Meta 生态，你可以将同一份配置在多个客户端间流转：
</p>

<ul>
  <li>
    桌面端：
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Windows">Clash for Windows</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX">ClashX</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX-Pro">ClashX Pro</a>
  </li>
  <li>
    移动端：
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Meta-for-Android">Clash Meta for Android</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Android">Clash for Android</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash</a>
  </li>
  <li>
    其他：
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge">Clash Verge</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Party">Clash Party</a>
  </li>
</ul>

<p>
  一个典型场景：你在 Windows 上用 Nyanpasu 调配好一套包含 VLESS 节点的主题皮肤和规则集，然后导出配置文件，再导入到 Mac 的 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX-Pro">ClashX Pro</a> 中，功能完全不变。这种生态内的无缝迁移，正是 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-%E5%8F%91%E5%B1%95%E5%8F%B2">Clash 发展史</a> 
  带给每个用户的便利。
</p>

<hr>

<h2>9. 常见问题与排错</h2>

<h3>9.1 Nyanpasu 界面显示异常或主题加载失败</h3>
<ul>
  <li>尝试在设置中切换回默认主题，确认是否是自定义 CSS 导致的渲染问题。</li>
  <li>更新显卡驱动或关闭硬件加速（在高级设置中）。</li>
</ul>

<h3>9.2 开启 TUN 模式后网络断开</h3>
<ul>
  <li>确认 Nyanpasu 已获取管理员/root 权限，TUN 虚拟网卡需要系统级授权。</li>
  <li>在设置中调整 TUN 的“绕过局域网”选项，或将局域网 IP 段加入直连规则。</li>
</ul>

<h3>9.3 部分节点（VLESS/Hysteria2）显示不支持</h3>
<ul>
  <li>确保当前使用的是 Clash.Meta 内核，Nyanpasu 的“设置 → 内核”中可以查看版本。</li>
  <li>检查节点配置的格式和字段是否完整（Reality 的公钥、短 ID 等）。</li>
</ul>

<h3>9.4 桌面小部件不更新或卡死</h3>
<ul>
  <li>部分系统可能对悬浮窗权限有限制，检查系统设置中是否允许 Nyanpasu 显示悬浮窗。</li>
  <li>尝试关闭再重新开启小部件功能。</li>
</ul>

<hr>

<h2>10. Clash Nyanpasu 与同类桌面客户端的对比</h2>

<p>把 Nyanpasu 与其他流行的 Meta 桌面客户端放在一起，你可以更清晰地做出选择：</p>

<table>
  <tr>
    <th></th>
    <th>Clash Nyanpasu</th>
    <th>Clash Verge Rev</th>
    <th>FlClash (桌面)</th>
  </tr>
  <tr>
    <td>内核</td>
    <td>Clash.Meta</td>
    <td>Clash.Meta</td>
    <td>Clash.Meta</td>
  </tr>
  <tr>
    <td>界面特点</td>
    <td>高颜值、多主题、自定义 CSS、桌面小部件</td>
    <td>简洁现代，视觉舒适，无花哨元素</td>
    <td>跨平台统一，Material Design 3</td>
  </tr>
  <tr>
    <td>TUN 模式</td>
    <td>✅ 完善</td>
    <td>✅ 完善</td>
    <td>✅ 完善</td>
  </tr>
  <tr>
    <td>协议支持</td>
    <td>VLESS, Hysteria2, TUIC 等</td>
    <td>VLESS, Hysteria2, TUIC 等</td>
    <td>VLESS, Hysteria2, TUIC 等</td>
  </tr>
  <tr>
    <td>自定义程度</td>
    <td>极高（CSS、插件、主题）</td>
    <td>中等（内置主题）</td>
    <td>中等（内置主题）</td>
  </tr>
  <tr>
    <td>适合用户</td>
    <td>颜控、喜欢个性化、前端/设计向用户</td>
    <td>追求稳定与轻量的实用主义者</td>
    <td>需要跨平台统一体验的用户</td>
  </tr>
</table>

<p>
  如果你每天都要长时间面对客户端，并且希望代理工具也能成为桌面上的一道风景，Nyanpasu 绝对能让你眼前一亮。当然，如果更看重纯粹的简洁和性能，也可以试试 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a>。两者配置互通，随时可以切换。
</p>

<hr>

<h2>总结</h2>

<blockquote>
  <p><strong>Clash Nyanpasu 是 Clash.Meta 生态里最有个性的桌面客户端，它用可爱的皮囊包裹着严肃的内核，用极高的自定义度满足你对代理工具的一切幻想——同时从未在协议支持和分流能力上打折扣。</strong></p>
</blockquote>

<p>入门的操作依然简单：</p>

<pre>
下载安装 → 导入机场订阅 → 开启系统代理并保持规则模式
</pre>

<p>
  如果你希望再进一步，可以打开 TUN 模式、加载一套好看的主题、或者手写一份复杂的规则集。而本 Wiki 中的其他客户端指南，随时等着帮你将这份配置同步到手机、平板，或者另一台电脑。
</p>

<p align="right">
  <em>—— 下一篇推荐：<a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Party">Clash Party 使用指南</a>，看看另一款“派对风格”的 Meta 客户端如何玩出团队协作的新花样。</em>
</p>

<hr>

<p align="center" style="color: gray; font-size: 0.9em;">
  本文档由 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows">Clashforwinodws/Clash-for-Winodows</a> 
  社区维护<br>
  页面地址：
  <a href="https://clashforwinodws.github.io/Clash-for-Winodows/">https://clashforwinodws.github.io/Clash-for-Winodows/</a>
</p>