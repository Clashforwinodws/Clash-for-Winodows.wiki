<!-- 
  本文为 Clash for Android 使用指南 
  仓库地址：https://github.com/Clashforwinodws/Clash-for-Winodows
  GitHub Pages：https://clashforwinodws.github.io/Clash-for-Winodows/
  所有内部链接均指向完整的 Wiki URL
-->
<h1 align="center">Clash for Android 使用指南</h1>

<p align="center">
<img width="1024" height="538" alt="image" src="https://github.com/user-attachments/assets/4de41304-a6b1-4d11-a78f-cf2197f6288c" /><br>
  <em>在手机上掌控每一比特的流向，把机场的力量装进口袋</em>
</p>

<hr>

<p>
  在 Android 设备上，<strong>Clash for Android</strong> 是 Clash 核心最成熟的移动端化身。它像一位精明的交通调度员，把机场提供的节点变成可控的航线，让你按应用、按网站、按需求来分配流量——国内直连、海外加速、AI 工具走专线，一切都由规则自动完成。
</p>

<blockquote>
  <p>
    如果你对“机场”这个概念还不熟悉，建议先阅读 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/%E4%BB%80%E4%B9%88%E6%98%AF%E6%9C%BA%E5%9C%BA">什么是“机场”？</a> 
    这篇文章。理解机场之后，Clash for Android 就是你随身携带的<strong>飞行控制台</strong>。
  </p>
</blockquote>

<hr>

<h2>1. Clash for Android 是什么？</h2>

<p>一句话总结：</p>

<blockquote>
  <p><strong>Clash for Android = Clash 核心 + Android 原生图形界面</strong></p>
</blockquote>

<p>
  它本身不提供任何代理服务，你需要<strong>订阅机场</strong>或者手动添加节点，才能让手机流量通过代理服务器转发出去。
</p>

<p>
  它最强大的能力是<strong>规则分流</strong>：你可以让微信、淘宝直连；ChatGPT、YouTube 走美国节点；GitHub 走日本节点；Netflix 走流媒体解锁节点……各走各的路，互不干扰。和传统 VPN 的全局接管相比，这种模式更快、更省流量、更智能。
</p>

<pre>
机场提供服务器
      ↓
订阅链接（航班列表）
      ↓
Clash for Android 导入
      ↓
规则引擎匹配
      ↓
按网站分流选择节点
      ↓
目标网站
</pre>

<hr>

<h2>2. 为什么选择 Clash for Android？</h2>

<p>在 Android 平台上代理工具众多，但 Clash for Android 有几个不可替代的优势：</p>

<h3>2.1 强大的规则引擎</h3>

<p>你可以编写类似下面的规则，让流量自动选择路线：</p>

<pre><code class="language-yaml">rules:
  - DOMAIN-SUFFIX,openai.com,美国节点
  - DOMAIN-KEYWORD,github,日本节点
  - GEOIP,CN,DIRECT
  - MATCH,香港节点
</code></pre>

<p>不需要每次手动切节点，应用会根据访问的域名、IP 归属地自动决策。这就是 <strong>“一次配置，永远自动”</strong> 的快感。</p>

<h3>2.2 支持多种代理协议</h3>

<p>兼容市面上几乎所有主流协议：</p>

<ul>
  <li>Shadowsocks（SS）</li>
  <li>VMess</li>
  <li>Trojan</li>
  <li>Hysteria</li>
  <li>TUIC</li>
  <li>Clash.Meta 内核支持的最新协议</li>
</ul>

<p>无论机场提供什么类型的节点，Clash for Android 基本都能接入，不用来回换客户端。</p>

<h3>2.3 订阅管理方便</h3>

<p>只需一个订阅链接：</p>

<pre><code>https://your-airport.com/sub?token=xxxx</code></pre>

<p>粘贴导入后，所有节点自动同步、自动更新，无需手动输入 IP、端口、密码。机场更新节点，你的手机也随之变化，像自动更新一份航线图。</p>

<h3>2.4 开源与持续更新</h3>

<p>Clash for Android 基于开源项目，全球开发者共同维护，版本迭代快，安全漏洞能及时修复，不用担心被“留后门”。</p>

<hr>

<h2>3. 下载与安装</h2>

<p>Clash for Android 通常以 APK 文件分发，可从以下渠道获取：</p>

<ul>
  <li><strong>GitHub 官方发布页</strong>（推荐）</li>
  <li><strong>可信第三方应用商店</strong></li>
  <li>部分机场自建下载站（注意安全）</li>
</ul>

<p>安装步骤：</p>

<ol>
  <li>在 Android 设备设置中允许「安装未知来源应用」。</li>
  <li>下载 APK 文件。</li>
  <li>点击安装，完成。</li>
</ol>

<p align="center">
<img width="1024" height="683" alt="image" src="https://github.com/user-attachments/assets/1f4a5015-4d69-49b7-bc73-368547fc6d13" /><br>
  <em>▲ 安装完成后，桌面会出现经典的「C」图标</em>
</p>

<hr>

<h2>4. 导入机场订阅</h2>

<p>这是最关键的一步。机场会给你一个类似下面的订阅链接：</p>

<pre><code>https://example-airport.com/sub?token=abcdef</code></pre>

<p>在 Clash for Android 中：</p>

<ol>
  <li>打开应用，进入 <strong>配置</strong> 页面。</li>
  <li>点击右上角「+」按钮，选择 <strong>从 URL 导入</strong>。</li>
  <li>粘贴订阅链接，自定义名称（如「我的机场」）。</li>
  <li>点击保存，应用自动拉取节点信息。</li>
</ol>

<p align="center">
<img width="915" height="1024" alt="image" src="https://github.com/user-attachments/assets/a40e40f2-9e16-4c33-9d7e-c12817935983" /><br>
  <em>▲ 几秒后，所有节点就会出现</em>
</p>

<blockquote>
  <p>
    如果想知道订阅链接里藏着什么参数，可以延伸阅读 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a>。
  </p>
</blockquote>

<hr>

<h2>5. 界面与核心功能</h2>

<p>Clash for Android 主界面分为几个标签页，每个都是控制面板的一部分：</p>

<h3>5.1 代理</h3>

<p>展示所有可用节点，通常按机场、地区或协议分组。你可以：</p>

<ul>
  <li>点击单个节点测速。</li>
  <li>长按查看详细信息。</li>
  <li>手动指定某个应用走哪个节点（需配合“分流策略组”）。</li>
</ul>

<p align="center">
<img width="915" height="1024" alt="image" src="https://github.com/user-attachments/assets/5a8f9292-7196-48a4-8aed-0fb106be9fe0" /><br>
  <em>▲ 右上角闪电图标可一键测试所有节点延迟</em>
</p>

<h3>5.2 规则</h3>

<p>显示当前配置文件内的分流规则和对应策略组。你可以临时调整策略组选择，而不必改动配置文件。例如，把「YouTube」策略组从香港节点临时切到日本节点，立即生效。</p>

<h3>5.3 日志</h3>

<p>连接出问题时，日志是首要排错工具。它实时显示 DNS 查询、规则匹配、连接建立情况。红色条目通常代表被拒绝或超时，点击可查看详情。</p>

<h3>5.4 设置</h3>

<p>包含应用核心行为：</p>

<ul>
  <li><strong>代理模式</strong>：全局、规则、直连三种。</li>
  <li><strong>启动时连接</strong>：打开应用即启用代理。</li>
  <li><strong>允许局域网连接</strong>：让其他设备通过手机代理上网。</li>
  <li><strong>DNS 设置</strong>：自定义加密 DNS 防止泄露。</li>
</ul>

<hr>

<h2>6. 代理模式详解</h2>

<p>Clash for Android 提供三种代理模式，适合不同场景：</p>

<table>
  <tr>
    <th>模式</th>
    <th>行为</th>
    <th>适用场景</th>
  </tr>
  <tr>
    <td>规则</td>
    <td>按配置文件规则分流</td>
    <td>日常使用（推荐）</td>
  </tr>
  <tr>
    <td>全局</td>
    <td>所有流量走代理</td>
    <td>需要全局出境</td>
  </tr>
  <tr>
    <td>直连</td>
    <td>所有流量不走代理</td>
    <td>临时关闭代理</td>
  </tr>
</table>

<p>日常推荐保持 <strong>规则模式</strong>，国内应用直连、国外应用走代理，兼顾速度与流量。</p>

<hr>

<h2>7. 配置文件：比界面更强大的控制力</h2>

<p>Clash for Android 背后依赖一个 YAML 配置文件，可直接在应用中编辑。它定义了节点、策略组、规则、DNS 等全部内容。</p>

<p>典型结构：</p>

<pre><code class="language-yaml">proxies:           # 节点列表
proxy-groups:      # 策略组（手动选择、自动测速等）
rules:             # 分流规则
dns:               # DNS 配置
</code></pre>

<p>进阶用户可以手动修改实现：</p>

<ul>
  <li>为 Netflix 单独指定流媒体解锁节点。</li>
  <li>屏蔽广告域名。</li>
  <li>设置 fallback 自动故障转移。</li>
</ul>

<p>
  修改后保存，应用会立刻重载配置。如果担心改错，可先在电脑端用 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
  测试，确认无误再导入手机。
</p>

<hr>

<h2>8. Clash for Android 与其他客户端的协同</h2>

<p>Clash 生态拥有众多客户端，它们共享同一套配置文件标准。你可以在不同设备上用同一份订阅，实现统一的规则体验：</p>

<ul>
  <li>
    电脑端：
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Windows">Clash for Windows</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a>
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
  <li>路由器/软路由：Clash.Meta 内核 + OpenWrt 插件</li>
</ul>

<p>
  这意味着在电脑上调好规则，导出配置，再导入手机，全平台同步。机场、节点、规则一次配置，到处使用，这正是整个 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-%E5%8F%91%E5%B1%95%E5%8F%B2">Clash 发展史</a> 
  中构想的“统一代理终端”。
</p>

<hr>

<h2>9. 常见问题与排错</h2>

<h3>9.1 订阅导入失败</h3>
<ul>
  <li>检查订阅链接是否完整，是否包含 <code>token=</code> 参数。</li>
  <li>在浏览器中打开链接，确认能返回节点文本。</li>
  <li>某些机场对 User-Agent 有限制，可在导入界面设置自定义 User-Agent。</li>
</ul>

<h3>9.2 连接成功但无法上网</h3>
<ul>
  <li>查看 <strong>日志</strong> 标签，确认规则是否命中正确节点。</li>
  <li>切换到 <strong>全局模式</strong>，若能上网则说明规则配置有问题。</li>
  <li>检查节点延迟，延迟过高的节点可能已失效。</li>
</ul>

<h3>9.3 部分应用无法代理</h3>
<ul>
  <li>Android 系统对 VPN 接口下的应用可能有特殊限制，确保 Clash 拥有后台运行和自启动权限。</li>
  <li>如果使用「绕过局域网及应用」功能，检查排除列表是否误加了目标应用。</li>
</ul>

<h3>9.4 耗电快</h3>
<ul>
  <li>Clash for Android 自身资源消耗很小，耗电主要源于长期维持 VPN 连接和后台网络活动。不使用时建议断开代理。</li>
  <li>开启「仅在应用启动时连接」可减少待机消耗。</li>
</ul>

<hr>

<h2>10. 与 Clash.Meta for Android 的区别</h2>

<p>
  你可能还听说过 <strong>Clash.Meta for Android</strong>（也称 Clash Meta for Android）。它是基于 Clash.Meta 内核的客户端，由社区维护，支持更多新协议（如 VLESS、Hysteria2）和高级功能（Proxy Provider 动态更新、WireGuard 出站等）。详情可参阅 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Meta-for-Android">Clash Meta for Android</a> 专页。
</p>

<p>对普通用户来说：</p>
<ul>
  <li>如果机场只提供 SS/Vmess/Trojan，原版 <strong>Clash for Android</strong> 足够。</li>
  <li>如果机场提供 Hysteria、VLESS 等新协议，则需使用 <strong>Clash Meta for Android</strong>。</li>
</ul>

<p>两者界面相似，配置文件互通，可按机场要求自由切换。</p>

<hr>

<h2>总结</h2>

<blockquote>
  <p><strong>Clash for Android 是手机端最灵活、最强大的代理管理工具。机场提供服务器，Clash 负责导航和分流。</strong></p>
</blockquote>

<p>只要掌握了：</p>

<pre>
下载安装 → 导入订阅 → 选择规则模式
</pre>

<p>这三个基本步骤，你就能应对 90% 的使用场景。而更多进阶玩法，可以结合本文提到的其他客户端文章，逐步探索整个 Clash 生态。</p>

<p align="right">
  <em>—— 下一篇推荐：<a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Windows">Clash for Windows 详细指南</a>，把同样的掌控力带回桌面。</em>
</p>

<hr>

<p align="center" style="color: gray; font-size: 0.9em;">
  本文档由 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows">Clashforwinodws/Clash-for-Winodows</a> 
  社区维护<br>
  页面地址：
  <a href="https://clashforwinodws.github.io/Clash-for-Winodows/">https://clashforwinodws.github.io/Clash-for-Winodows/</a>
</p>