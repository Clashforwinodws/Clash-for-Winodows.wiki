<!-- 
  本文为 Surfboard 使用指南 
  仓库地址：https://github.com/Clashforwinodws/Clash-for-Winodows
  GitHub Pages：https://clashforwinodws.github.io/Clash-for-Winodows/
  所有内部链接均指向完整的 Wiki URL
-->
<h1 align="center">Surfboard 使用指南</h1>

<p align="center">
<img width="1024" height="538" alt="image" src="https://github.com/user-attachments/assets/29a08f8a-7a4d-4904-bc90-cb2d9f073aa1" /><br>
  <em>Android 上的 Surge 精神继承者——用模块化配置，驾驭每一比特的流向</em>
</p>

<hr>

<p>
  <strong>Surfboard</strong> 是一款将 iOS 上 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Surge">Surge</a> 
  的配置哲学完整移植到 Android 平台的代理客户端。它不追 Clash 的 YAML 语法，也不学 V2Ray 的 JSON 格式，而是独树一帜地采用了 Surge 风格的 INI 配置体系，并在此基础上延伸出了自己的模块化生态。对于从 Surge 迁移过来的用户，Surfboard 几乎是零学习成本；对于 Android 原生用户，它则提供了一种比 Clash 更接近“规则集 + 模块”的玩法——你既可以把它当作纯粹的代理工具，也可以将它塑造成一个带广告拦截、脚本重写的网络中枢。
</p>

<blockquote>
  <p>
    如果你对代理生态还很陌生，建议先阅读 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/%E4%BB%80%E4%B9%88%E6%98%AF%E6%9C%BA%E5%9C%BA">什么是“机场”？</a> 
    和 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    打好基础。等你理解了节点、订阅和分流的关系，Surfboard 就是你 Android 手机上那枚<strong>能让 Surge 规则与 Clash 订阅共舞的万能适配器</strong>。
  </p>
</blockquote>

<hr>

<h2>1. Surfboard 是什么？</h2>

<p>一个精确定位：</p>

<blockquote>
  <p><strong>Surfboard = Android 原生 VPN 框架 + Surge 风格配置语法 + Clash 订阅兼容 + 模块化规则系统</strong></p>
</blockquote>

<p>
  它自身不产生任何代理节点，必须通过<strong>机场订阅链接</strong>、手动添加服务器或导入 Surge/Clash 配置来获取航线。和 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Android">Clash for Android</a> 
  的“策略组为中心”不同，Surfboard 以 <strong>Ruleset（规则集）</strong>和 <strong>Module（模块）</strong>为核心组织逻辑。你可以在主配置中引用远程规则集，再通过模块叠加额外的分流或重写行为，整个过程就像在搭积木。
</p>

<p>它的数据流向清晰且灵活：</p>

<pre>
机场订阅 / Surge 配置 / Clash 配置
      ↓
导入 Surfboard
      ↓
内置引擎解析（Surge 语法 / Clash 兼容）
      ↓
规则集 + 模块组合分流
      ↓
流量从目标节点发出
      ↓
互联网
</pre>

<hr>

<h2>2. 为什么选择 Surfboard？</h2>

<p>在 Android 代理客户端百花齐放的今天，Surfboard 用以下特色找到了自己的忠实用户群：</p>

<h3>2.1 Surge 语法的 Android 原生实现</h3>

<p>
  如果你曾经在 iPhone 或 Mac 上使用过 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Surge">Surge</a>，你会对 Surfboard 的配置文件感到无比亲切。它使用的 <code>.conf</code> 格式与 Surge 高度相似：
</p>

<pre><code class="language-ini">[General]
loglevel = notify
dns-server = system, 223.5.5.5

[Proxy]
HK-01 = ss, hk1.example.com, 443, encrypt-method=aes-256-gcm, password=xxxx

[Proxy Group]
手动选择 = select, HK-01, DIRECT

[Rule]
DOMAIN-SUFFIX,openai.com,手动选择
GEOIP,CN,DIRECT
FINAL,手动选择
</code></pre>

<p>
  这种语法比 Clash YAML 更紧凑，对于熟悉 Surge 的用户来说几乎没有迁移成本。Surfboard 甚至还支持导入 Surge 的 <code>.conf</code> 文件，自动转换大部分字段。
</p>

<h3>2.2 模块系统：即插即用的规则扩展</h3>

<p>
  与 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Surge">Surge</a> 的 Module 类似，Surfboard 支持加载 <code>.sgmodule</code> 格式的模块文件。社区中有大量现成的 Surfboard 模块，覆盖广告拦截、流媒体解锁、AI 分流、Cookie 获取等场景。你只需在配置中引用模块的远程 URL，所有规则自动生效，无需修改主配置。
</p>

<h3>2.3 兼容 Clash 订阅与配置</h3>

<p>
  虽然 Surfboard 的原生语法是 Surge 风格，但它对 Clash 生态的兼容性却出奇地好：
</p>
<ul>
  <li>可以直接导入 Clash 订阅链接，自动解析出节点。</li>
  <li>支持导入 Clash YAML 配置，并尝试将规则映射为 Surfboard 的 Ruleset。</li>
  <li>部分机场同时提供 Surfboard 格式的订阅，体验更佳。</li>
</ul>

<p>这意味着你不需要为了 Surfboard 而放弃之前积累的 Clash 资源。两者可以在同一台设备上共存，共享同一份机场订阅。</p>

<h3>2.4 规则集（Ruleset）远程引用</h3>

<p>
  Surfboard 的规则集机制允许你从远程 URL 加载分流规则，而不必将所有规则都写进主配置。例如，你可以分别引用“广告拦截规则集”“AI 服务规则集”“国内直连规则集”，每个规则集独立维护、独立更新。这与 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
  的 Rule Provider 思想一致，但实现得更早，社区积累也更丰富。
</p>

<h3>2.5 轻量且持续维护</h3>

<p>
  Surfboard 的安装包精简，运行时资源占用低，在老旧 Android 设备上也能流畅运行。开发者维护活跃，对新协议和 Android 新版本的适配跟进及时。
</p>

<hr>

<h2>3. 下载与安装</h2>

<p>
  Surfboard 的 APK 安装包主要通过 Google Play 和开发者的 GitHub 仓库发布。如果你需要统一获取本 Wiki 涉及的多款客户端资源，也可以访问我们维护的发布页：
</p>

<p align="center">
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/releases" target="_blank">
    <strong>📦 Clashforwinodws 官方 Releases 页面</strong>
  </a>
</p>

<p style="text-align: center; color: gray;">
  ▲ 该页面汇总了本 Wiki 涉及的多款客户端最新版本。你可以在其中找到 Surfboard 的 APK，也可以获取 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Android">Clash for Android</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/v2rayNG">v2rayNG</a> 等替代品。
</p>

<p>安装步骤：</p>
<ol>
  <li>下载 APK 文件到手机。</li>
  <li>在 Android 设置中允许“安装未知来源应用”。</li>
  <li>点击 APK 完成安装，桌面出现 Surfboard 图标。</li>
  <li>首次启动时，应用会请求 VPN 权限，点击“允许”以接管网络流量。</li>
</ol>

<p align="center">
<img width="1024" height="683" alt="image" src="https://github.com/user-attachments/assets/4d7c0bc8-a717-4dee-aec0-13ad55213252" /><br>
  <em>▲ 首次打开 Surfboard，你会看到一个简洁的仪表板，连接状态一目了然</em>
</p>

<hr>

<h2>4. 导入机场订阅</h2>

<p>机场提供的订阅链接是获取节点的主要方式。Surfboard 支持 Surge 格式和 Clash 格式的订阅：</p>

<pre><code>https://your-airport.com/sub?target=surge&token=xxxx</code></pre>

<p>或者：</p>

<pre><code>https://your-airport.com/sub?target=clash&token=xxxx</code></pre>

<p>在 Surfboard 中操作：</p>

<ol>
  <li>打开应用，点击右上角的菜单按钮（三个点），选择 <strong>配置</strong>。</li>
  <li>点击底部中间的“+”按钮，选择 <strong>从 URL 导入</strong>。</li>
  <li>粘贴订阅链接，自定义一个名称。</li>
  <li>点击保存，Surfboard 会自动下载并解析节点。</li>
  <li>返回主界面，在配置列表中选中刚导入的配置，点击底部连接按钮。</li>
</ol>

<p align="center">
 <img width="2198" height="1145" alt="image" src="https://github.com/user-attachments/assets/91bf2c10-1fd6-432f-8222-556cb1fab172" /><br>
  <em>▲ 配置管理页面支持多份配置共存，点击即可切换</em>
</p>

<blockquote>
  <p>
    如果导入失败，请参考 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    中的订阅排错部分。Surfboard 的订阅设置中同样支持自定义 User-Agent。
  </p>
</blockquote>

<hr>

<h2>5. 界面与核心功能</h2>

<p>Surfboard 的界面围绕“仪表板”和“配置”两个核心区域展开：</p>

<h3>5.1 仪表板</h3>
<p>主屏幕展示了连接状态、当前节点、实时速率、总流量和活跃规则数量。底部有一个大型的连接/断开按钮，点击即可切换状态。仪表板的信息密度适中，不会让人感到压抑。</p>

<p align="center">
<img width="1080" height="2400" alt="image" src="https://github.com/user-attachments/assets/94b7064a-51d2-4d7c-8a7f-4678e0448ea3" /><br>
  <em>▲ 仪表板将最常用的状态信息集中展示，无需进入菜单即可掌握全局</em>
</p>

<h3>5.2 节点与策略组</h3>
<p>在仪表板中点击当前节点，可以展开完整的节点列表和策略组。策略组类型包括手动选择、自动测速、故障转移等，行为与 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Windows">Clash for Windows</a> 
  中的策略组类似。你可以点击任意节点切换，也可以长按查看详细信息。</p>

<h3>5.3 配置管理</h3>
<p>通过右上角菜单进入。这里列出了所有已导入的配置，支持：</p>
<ul>
  <li>新建空白配置</li>
  <li>从 URL 导入</li>
  <li>从本地文件导入</li>
  <li>编辑当前配置（内置文本编辑器）</li>
  <li>导出配置</li>
</ul>

<h3>5.4 模块管理</h3>
<p>Surfboard 的特色功能区。你可以：</p>
<ul>
  <li>从 URL 添加 <code>.sgmodule</code> 模块。</li>
  <li>启用/禁用模块，无需修改主配置。</li>
  <li>调整模块的执行顺序。</li>
</ul>

<h3>5.5 日志</h3>
<p>实时显示连接日志，支持按级别过滤和按关键词搜索。排查问题时，这里的 DNS 解析和规则匹配记录非常详尽。</p>

<hr>

<h2>6. 代理模式详解</h2>

<p>Surfboard 提供多种代理模式，通过仪表板或配置中的 General 段切换：</p>

<table>
  <tr>
    <th>模式</th>
    <th>行为</th>
    <th>适用场景</th>
  </tr>
  <tr>
    <td>规则模式</td>
    <td>按配置中的规则和规则集智能分流</td>
    <td>日常使用，推荐</td>
  </tr>
  <tr>
    <td>全局模式</td>
    <td>所有流量走代理</td>
    <td>测试、统一出口 IP</td>
  </tr>
  <tr>
    <td>直连模式</td>
    <td>所有流量不走代理</td>
    <td>暂停代理、内网调试</td>
  </tr>
</table>

<p>
  与 Clash 客户端类似，<strong>规则模式</strong>是平衡速度与可达性的最佳选择。Surfboard 的规则系统支持 <code>DOMAIN</code>、<code>DOMAIN-SUFFIX</code>、<code>DOMAIN-KEYWORD</code>、<code>IP-CIDR</code>、<code>GEOIP</code>、<code>RULE-SET</code> 等多种匹配方式，精细度极高。
</p>

<hr>

<h2>7. 配置文件与 Clash 生态的互通</h2>

<p>
  Surfboard 的原生配置是 Surge 风格，但它的兼容层做得相当出色。你可以：
</p>

<ul>
  <li>直接导入 Clash 订阅，Surfboard 会自动提取节点。</li>
  <li>导入 Clash YAML 配置，Surfboard 会尝试转换规则部分（复杂策略组可能有所丢失）。</li>
  <li>使用社区工具将 Clash 配置完整转换为 Surfboard 格式。</li>
  <li>导出 Surfboard 配置中的节点为通用链接（vmess://、ss:// 等），供其他客户端使用。</li>
</ul>

<p>一个包含模块引用的 Surfboard 配置示例：</p>

<pre><code class="language-ini">[General]
loglevel = notify
dns-server = system, 223.5.5.5, https://dns.alidns.com/dns-query

[Proxy]
HK-Hysteria = hysteria2, hk.example.com, 443, password=xxxx

[Proxy Group]
代理 = select, HK-Hysteria, DIRECT

[Rule]
RULE-SET,https://example.com/adblock.sgmodule,REJECT
RULE-SET,https://example.com/ai.sgmodule,代理
GEOIP,CN,DIRECT
FINAL,代理

[Module]
https://example.com/youtube-unlock.sgmodule
</code></pre>

<blockquote>
  <p>
    想了解更多 Clash 规则语法与分流思想？请阅读 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    ，其中的逻辑在 Surfboard 中同样有参考价值。
  </p>
</blockquote>

<hr>

<h2>8. Surfboard 与其他客户端的协同</h2>

<p>
  Surfboard 在 Android 生态中占据了一个独特的位置——它是 Surge 用户的移动端替代品，同时也是 Clash 用户尝试 Surge 风格配置的桥梁。它可以与多种客户端无缝配合：
</p>

<ul>
  <li>
    <strong>与 Surge 协同</strong>：在 iPhone 上使用 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Surge">Surge</a>，在 Android 平板上使用 Surfboard，两份配置可以高度相似，维护起来心智负担极低。
  </li>
  <li>
    <strong>与 Clash 客户端协同</strong>：在电脑上使用 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
    精细调试规则，然后将节点信息通过订阅链接共享给 Surfboard 使用。
  </li>
  <li>
    <strong>与 v2rayNG 互补</strong>：Surfboard 的强项在规则和模块，而 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/v2rayNG">v2rayNG</a> 
    的强项在极致轻量和 V2Ray 协议深度支持。两者可以共存，按场景切换。
  </li>
</ul>

<p>
  其他可搭配的客户端还包括 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Meta-for-Android">Clash Meta for Android</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Hiddify-Next">Hiddify Next</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/karing">karing</a> 等。
  这种跨客户端、跨平台的自由组合，正是 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-%E5%8F%91%E5%B1%95%E5%8F%B2">Clash 发展史</a> 
  中开放生态的最美好一面。
</p>

<hr>

<h2>9. 常见问题与排错</h2>

<h3>9.1 导入 Clash 订阅后节点显示但不连接</h3>
<ul>
  <li>检查节点协议是否被 Surfboard 的内核支持。部分新协议（如 VLESS Reality）可能需要特定版本。</li>
  <li>在日志中搜索节点名称，查看具体的连接错误信息。</li>
  <li>尝试使用机场提供的 Surge 格式订阅，兼容性通常更好。</li>
</ul>

<h3>9.2 模块加载后规则不生效</h3>
<ul>
  <li>确认模块的 URL 可以正常访问。</li>
  <li>检查模块格式是否为 <code>.sgmodule</code>，部分社区模块可能针对 Surge 编写，存在不兼容字段。</li>
  <li>尝试在配置中手动将模块规则复制到 [Rule] 段测试。</li>
</ul>

<h3>9.3 部分应用不走代理</h3>
<ul>
  <li>确认 Surfboard 的分应用代理设置中，该应用没有被设为“直连”。</li>
  <li>检查 Android 系统是否限制了 Surfboard 的后台运行，将其加入电池优化白名单。</li>
</ul>

<h3>9.4 如何将 Surfboard 配置分享给其他设备？</h3>
<ul>
  <li>在配置管理中选择“导出”，生成 <code>.conf</code> 文件。</li>
  <li>其他 Android 设备上的 Surfboard 可以直接导入该文件。</li>
  <li>对于非 Surfboard 客户端，则需要手动转换格式或使用同一份机场订阅重新导入。</li>
</ul>

<hr>

<h2>10. Surfboard 与 Android 上其他代理客户端的对比</h2>

<table>
  <tr>
    <th></th>
    <th>Surfboard</th>
    <th>Clash for Android</th>
    <th>v2rayNG</th>
  </tr>
  <tr>
    <td>配置语法</td>
    <td>Surge 风格 INI</td>
    <td>Clash YAML</td>
    <td>V2Ray JSON</td>
  </tr>
  <tr>
    <td>Clash 订阅兼容</td>
    <td>✅ 支持</td>
    <td>✅ 原生</td>
    <td>❌ 需转换</td>
  </tr>
  <tr>
    <td>规则能力</td>
    <td>规则集 + 模块，非常灵活</td>
    <td>完整 Clash 规则引擎</td>
    <td>基础路由 + 分应用代理</td>
  </tr>
  <tr>
    <td>模块系统</td>
    <td>✅ 支持 .sgmodule</td>
    <td>❌ 无</td>
    <td>❌ 无</td>
  </tr>
  <tr>
    <td>适合用户</td>
    <td>Surge 用户迁移、喜欢模块化配置的玩家</td>
    <td>Clash 生态忠实用户、需要策略组可视化</td>
    <td>V2Ray 节点用户、追求极致轻量</td>
  </tr>
</table>

<p>
  如果你是 Surge 的长期用户，Surfboard 是 Android 上最舒适的归宿。如果你已经深度使用 Clash 生态，希望手机和电脑保持完全一致的规则体验，那么 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Android">Clash for Android</a> 
  或 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Meta-for-Android">Clash Meta for Android</a> 
  会更合适。两者并不冲突，你完全可以同时安装，按场景切换。
</p>

<hr>

<h2>总结</h2>

<blockquote>
  <p><strong>Surfboard 是 Android 平台上一颗被低估的明珠。它以 Surge 风格的配置语法为骨，以模块化规则系统为翼，同时伸出兼容 Clash 订阅的触手，让不同生态的用户都能在其中找到属于自己的节奏。如果你喜欢搭积木式的规则组合，Surfboard 会让你上瘾。</strong></p>
</blockquote>

<p>开始使用 Surfboard 的路径：</p>

<pre>
从 GitHub 或 Google Play 下载 APK → 导入机场订阅（Surge 或 Clash 格式） → 根据需要加载模块 → 点击连接
</pre>

<p>
  完成后，Surfboard 就会在后台安静地按照你的规则集工作。想进一步探索 Clash 生态的深度？本 Wiki 中的其他客户端指南已经为你铺好了路。
</p>

<p align="right">
  <em>—— 下一篇推荐：<a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Quantumult-X">Quantumult X 使用指南</a>，看看 iOS 平台如何用脚本和重写玩出更多花样。</em>
</p>

<hr>

<p align="center" style="color: gray; font-size: 0.9em;">
  本文档由 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows">Clashforwinodws/Clash-for-Winodows</a> 
  社区维护<br>
  页面地址：
  <a href="https://clashforwinodws.github.io/Clash-for-Winodows/">https://clashforwinodws.github.io/Clash-for-Winodows/</a>
</p>