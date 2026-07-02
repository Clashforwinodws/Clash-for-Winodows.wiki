<!-- 
  本文为 ClashX Meta 使用指南 
  仓库地址：https://github.com/Clashforwinodws/Clash-for-Winodows
  GitHub Pages：https://clashforwinodws.github.io/Clash-for-Winodows/
  所有内部链接均指向完整的 Wiki URL
-->
<h1 align="center">ClashX Meta 使用指南</h1>

<p align="center">
<img width="1024" height="538" alt="image" src="https://github.com/user-attachments/assets/18535f44-5285-4fee-84e6-5e691aa70ed6" /><br>
  <em>macOS 上最纯粹的 Clash.Meta 菜单栏体验，将新协议的力量藏在不起眼的角落</em>
</p>

<hr>

<p>
  <strong>ClashX Meta</strong> 是 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX">ClashX</a> 
  家族中专注于 Clash.Meta 内核的独立分支。它在保留 ClashX 经典菜单栏交互的同时，将核心引擎彻底替换为 <strong>Clash.Meta</strong>，并剥离了一些非必要的额外模块，力求成为一个更纯粹、更轻量的 Meta 协议专用客户端。如果说 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX-Pro">ClashX Pro</a> 
  是全能战士，那 ClashX Meta 就是一把专门为 VLESS、Hysteria2 等新协议磨砺的利刃。
</p>

<blockquote>
  <p>
    如果你是代理新手，建议先阅读 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/%E4%BB%80%E4%B9%88%E6%98%AF%E6%9C%BA%E5%9C%BA">什么是“机场”？</a> 
    打好基础。当你掌握了机场与客户端的协作逻辑后，ClashX Meta 就是你 Mac 菜单栏上那枚<strong>只服务于未来协议的导航信标</strong>。
  </p>
</blockquote>

<hr>

<h2>1. ClashX Meta 是什么？</h2>

<p>用一个精简的等式表达：</p>

<blockquote>
  <p><strong>ClashX Meta = ClashX 的菜单栏灵魂 + Clash.Meta 纯净内核 + 去掉额外负载的极简哲学</strong></p>
</blockquote>

<p>
  它和其他 Clash 客户端一样，本身不产生任何代理节点，必须通过<strong>机场订阅链接</strong>或手动填入服务器信息来获得“航线”。它在 macOS 上以一个菜单栏图标的形式存在，不占 Dock 栏位置，没有主窗口——所有操作都通过点击图标后的下拉菜单完成。这种“隐身”特性让它在日常使用中几乎没有存在感，却又在需要时随叫随到。
</p>

<p>它的数据流向清晰且高效：</p>

<pre>
机场节点与规则
      ↓
订阅链接导入
      ↓
ClashX Meta (Clash.Meta 内核)
      ↓
规则引擎分流决策
      ↓
流量从最优节点发出
      ↓
目标服务器
</pre>

<hr>

<h2>2. 为什么选择 ClashX Meta？</h2>

<p>在 macOS 已经拥有多款优秀 Clash 客户端的情况下，ClashX Meta 用以下特点找到了自己的位置：</p>

<h3>2.1 专注于 Clash.Meta 内核</h3>

<p>
  与 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX">ClashX</a> 
  默认使用 Clash Premium 不同，ClashX Meta 一出场就带着完整的 Clash.Meta 内核。它原生支持新一代代理协议的全部生态：
</p>
<ul>
  <li>VLESS + XTLS / Reality</li>
  <li>Hysteria / Hysteria2</li>
  <li>TUIC</li>
  <li>Shadowsocks 2022</li>
  <li>当然也完全兼容 VMess、Trojan 等传统协议</li>
</ul>

<p>你不需要手动替换内核，不需要配置复杂的环境变量，安装即用。</p>

<h3>2.2 纯粹的菜单栏体验</h3>

<p>
  ClashX Meta 没有独立的大窗口，所有功能都收纳在菜单栏图标的下拉菜单中。切换节点、更改代理模式、管理配置、查看日志——全部通过点击和悬停完成。这对于喜欢 Dock 栏干净、桌面整洁的 Mac 用户来说，是一种非常契合的交互方式。
</p>

<h3>2.3 轻量且专注</h3>

<p>
  相比于 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX-Pro">ClashX Pro</a>，ClashX Meta 移除了增强模式的复杂设置和内置仪表板（你仍可通过浏览器访问 Clash 的 API 面板），将资源占用压得更低。它更适合那些已经明确自己只用 Meta 协议，不需要额外功能的用户。
</p>

<h3>2.4 与 ClashX 生态无缝衔接</h3>

<p>
  如果你曾使用 ClashX，它的菜单栏布局、配置文件夹位置、快捷键习惯完全一致。配置文件格式与 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash</a> 
  等 Meta 客户端通用，你可以把任何地方写好的 VLESS 规则直接拖进来用。
</p>

<h3>2.5 开源与持续更新</h3>

<p>ClashX Meta 是独立的开源项目，社区维护活跃，紧跟着 Clash.Meta 内核的每一个版本更新。对于那些依赖 Reality 或 Hysteria2 的用户来说，这确保了客户端不会因为内核陈旧而掉队。</p>

<hr>

<h2>3. 下载与安装</h2>

<p>
  ClashX Meta 只发布 macOS 版本，安装包统一托管在 GitHub 官方 Releases 页面。你可以通过以下地址获取最新版本，确保安全性：
</p>

<p align="center">
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/releases" target="_blank">
    <strong>📦 ClashX Meta 官方 Releases 页面</strong>
  </a>
</p>

<p style="text-align: center; color: gray;">
  ▲ 在 Releases 列表中找到以 <code>ClashX.Meta</code> 开头的 <code>.dmg</code> 文件下载即可。注意区分 Intel 和 Apple Silicon 版本。
</p>

<p>安装步骤与普通 Mac 应用完全一样：</p>

<ol>
  <li>下载 <code>.dmg</code> 文件，打开后将 ClashX Meta 图标拖入「应用程序」文件夹。</li>
  <li>首次启动时，macOS 会弹出安全提示，前往「系统设置 - 隐私与安全性」中点击「仍要打开」。</li>
  <li>启动后，菜单栏右上角会出现 ClashX Meta 的图标，点击即可展开功能菜单。</li>
</ol>

<p align="center">
<img width="1024" height="646" alt="image" src="https://github.com/user-attachments/assets/59a2ba85-4f98-42d4-8000-d013aa5b793e" /><br>
  <em>▲ 菜单栏上的这个小图标，就是你管理 Meta 协议节点的全部入口</em>
</p>

<hr>

<h2>4. 导入机场订阅</h2>

<p>机场提供的订阅链接依旧是起点，推荐使用包含 <code>flag=meta</code> 参数的链接以获得最佳兼容性：</p>

<pre><code>https://your-airport.com/sub?token=xxxx&flag=meta</code></pre>

<p>在 ClashX Meta 中的操作：</p>

<ol>
  <li>点击菜单栏图标，选择 <strong>配置 → 托管配置 → 管理</strong>。</li>
  <li>在弹出窗口中点击“添加”，粘贴订阅链接并命名。</li>
  <li>点击确定，ClashX Meta 会自动下载并解析节点，随后将该配置设为当前使用。</li>
</ol>

<p align="center">
<img width="740" height="500" alt="image" src="https://github.com/user-attachments/assets/7bb66a6a-5976-48c6-b510-b219712fa3fb" /><br>
  <em>▲ 托管配置支持设置自动更新间隔，节点变化时自动同步</em>
</p>

<blockquote>
  <p>
    如果链接无法拉取，可查阅 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    中的订阅排错部分，那里对 User-Agent 限制和常见错误码有详细解答。
  </p>
</blockquote>

<hr>

<h2>5. 界面与核心功能</h2>

<p>ClashX Meta 的所有功能都隐藏在菜单栏里，但它能做的事一点也不少。我们将菜单逐层拆解：</p>

<h3>5.1 出站模式</h3>

<p>菜单顶部是三种代理模式的快速切换：</p>
<ul>
  <li><strong>规则判断</strong>：按配置文件的规则智能分流，日常使用推荐。</li>
  <li><strong>全局连接</strong>：所有流量强行走代理。</li>
  <li><strong>直接连接</strong>：关闭代理，恢复直连。</li>
</ul>

<h3>5.2 策略组与节点</h3>

<p>菜单中间区域会列出配置文件中的所有策略组。将鼠标悬停在某个策略组上，会展开该组包含的所有节点，延迟数值实时显示。点击即可切换，无需打开任何额外窗口。</p>

<p align="center">
<img width="834" height="1024" alt="image" src="https://github.com/user-attachments/assets/3291aee9-3f72-4d4d-867a-9c075c93eed8" /><br>
  <em>▲ 所有节点和策略组都在菜单中，悬停即可操作</em>
</p>

<h3>5.3 设置为系统代理</h3>

<p>这是 ClashX Meta 的主开关。勾选后，系统网络设置中的代理会被自动配置，浏览器和大多数应用即会通过代理访问网络。取消勾选则恢复直连。</p>

<h3>5.4 增强模式</h3>

<p>ClashX Meta 保留了轻量版的增强模式，可以尝试接管部分绕过系统代理的应用流量。对于需要完整 TUN 虚拟网卡的用户，建议搭配 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX-Pro">ClashX Pro</a> 
  使用。
</p>

<h3>5.5 配置管理</h3>

<p>在 <strong>配置</strong> 菜单中，你可以：</p>
<ul>
  <li>快速在不同订阅或本地配置文件之间切换。</li>
  <li>打开配置文件夹，用文本编辑器直接修改 YAML。</li>
  <li>更新托管配置，手动刷新机场节点。</li>
</ul>

<h3>5.6 日志与连接</h3>

<p>点击菜单中的 <strong>日志</strong> 会打开实时日志窗口，记录每一条连接的 DNS 解析和规则匹配过程。<strong>连接</strong> 窗口则展示当前所有活跃连接，便于排查异常流量。</p>

<hr>

<h2>6. 代理模式详解</h2>

<p>ClashX Meta 提供三种代理模式，逻辑简洁：</p>

<table>
  <tr>
    <th>模式</th>
    <th>行为</th>
    <th>适用场景</th>
  </tr>
  <tr>
    <td>规则判断</td>
    <td>按配置文件规则智能分流</td>
    <td>日常使用，推荐</td>
  </tr>
  <tr>
    <td>全局连接</td>
    <td>所有流量走代理</td>
    <td>需要统一境外 IP 时</td>
  </tr>
  <tr>
    <td>直接连接</td>
    <td>关闭代理，直连网络</td>
    <td>内网环境、暂停代理</td>
  </tr>
</table>

<p>
  建议长期保持在 <strong>规则判断</strong> 模式。ClashX Meta 会按照你导入的规则集，自动让国内流量直连、海外流量走代理，让你几乎感受不到代理的存在。
</p>

<hr>

<h2>7. 配置文件：Meta 内核的完整舞台</h2>

<p>
  ClashX Meta 使用的 YAML 配置文件与 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX-Pro">ClashX Pro</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash</a> 
  完全兼容。你可以在任何 Meta 客户端之间搬运配置，无缝使用。
</p>

<p>一个包含 VLESS Reality 和 Hysteria2 节点的配置示例：</p>

<pre><code class="language-yaml">port: 7890
socks-port: 7891
mode: Rule
log-level: info

proxies:
  - name: "日本-Reality"
    type: vless
    server: jp.example.com
    port: 443
    uuid: your-uuid
    flow: xtls-rprx-vision
    network: tcp
    servername: www.apple.com
    reality-opts:
      public-key: xxxxx
      short-id: yyyyy

  - name: "新加坡-Hysteria2"
    type: hysteria2
    server: sg.example.com
    port: 443
    password: your-password

proxy-groups:
  - name: "默认代理"
    type: select
    proxies:
      - "日本-Reality"
      - "新加坡-Hysteria2"

rules:
  - DOMAIN-SUFFIX,apple.com,DIRECT
  - DOMAIN-SUFFIX,icloud.com,DIRECT
  - GEOSITE,openai,默认代理
  - GEOIP,CN,DIRECT
  - MATCH,默认代理
</code></pre>

<p>
  你可以直接在 Finder 中找到配置文件，用 VS Code 或 TextEdit 编辑。修改保存后 ClashX Meta 会自动重载。通过手写配置，你可以实现：
</p>
<ul>
  <li>为 Apple 服务（iCloud、App Store、Apple Music）设置直连，避免登录异常。</li>
  <li>利用 <code>PROCESS-NAME</code> 为特定 Mac 应用指定专用节点。</li>
  <li>配置 Proxy Provider 动态拉取多机场节点并自动归类。</li>
</ul>

<blockquote>
  <p>
    想系统学习配置语法，可参考 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    中的完整配置详解。
  </p>
</blockquote>

<hr>

<h2>8. ClashX Meta 与其他客户端的协同</h2>

<p>
  ClashX Meta 的配置文件与整个 Clash.Meta 生态互联互通，你可以轻松地在多设备间同步规则：
</p>

<ul>
  <li>
    macOS 家族：
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX">ClashX</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX-Pro">ClashX Pro</a>
  </li>
  <li>
    桌面跨平台：
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Windows">Clash for Windows</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashN">ClashN</a>
  </li>
  <li>
    个性与协作：
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Nyanpasu">Clash Nyanpasu</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Party">Clash Party</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Mi">Clash Mi</a>
  </li>
  <li>
    移动端：
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Meta-for-Android">Clash Meta for Android</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash</a>
  </li>
</ul>

<p>
  一个典型的跨设备工作流：在 Mac 上用 ClashX Meta 配合 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
  调试出一套包含 VLESS 节点的完美配置，然后导出到 Windows 上的 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashN">ClashN</a> 
  或手机上的 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash</a>。一次编写，全平台运行——这正是 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-%E5%8F%91%E5%B1%95%E5%8F%B2">Clash 发展史</a> 
  所展现的生态力量。
</p>

<hr>

<h2>9. 常见问题与排错</h2>

<h3>9.1 勾选“设置为系统代理”后浏览器无法访问外网</h3>
<ul>
  <li>确认菜单栏的策略组中已选中有效节点，且延迟数值正常。</li>
  <li>尝试切换到 <strong>全局连接</strong> 模式，如果能上网则说明规则配置有问题，检查 YAML 文件的 rules 部分。</li>
  <li>检查 macOS 的「系统设置 - 网络 - 代理」是否被其他 VPN 软件覆盖。</li>
</ul>

<h3>9.2 终端工具（git、brew）不走代理</h3>
<ul>
  <li>终端应用默认不遵守系统代理。开启 ClashX Meta 的 <strong>增强模式</strong> 可部分解决。</li>
  <li>或者在终端中手动设置环境变量：<code>export https_proxy=http://127.0.0.1:7890</code>。</li>
  <li>如需彻底接管，建议搭配 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX-Pro">ClashX Pro</a> 
    使用其完整的 TUN 模式。</li>
</ul>

<h3>9.3 VLESS 或 Hysteria2 节点显示“不支持”</h3>
<ul>
  <li>确认你使用的是 ClashX Meta，而不是普通 ClashX。两者菜单栏图标相近，注意辨别。</li>
  <li>检查节点配置字段是否完整（Reality 的公钥、短 ID 等）。</li>
</ul>

<h3>9.4 订阅更新后节点没有变化</h3>
<ul>
  <li>点击菜单栏的 <strong>配置 → 托管配置 → 更新</strong> 手动刷新。</li>
  <li>在浏览器中直接打开订阅链接，验证链接是否仍有效。</li>
</ul>

<hr>

<h2>10. ClashX Meta 与 ClashX、ClashX Pro 的对比</h2>

<p>三款同样根植于 macOS 的客户端，有着明确的差异化定位：</p>

<table>
  <tr>
    <th></th>
    <th>ClashX Meta</th>
    <th>ClashX</th>
    <th>ClashX Pro</th>
  </tr>
  <tr>
    <td>默认内核</td>
    <td>Clash.Meta</td>
    <td>Clash Premium</td>
    <td>Clash.Meta</td>
  </tr>
  <tr>
    <td>VLESS / Hysteria2</td>
    <td>✅ 原生支持</td>
    <td>❌ 需手动换内核</td>
    <td>✅ 原生支持</td>
  </tr>
  <tr>
    <td>TUN 模式</td>
    <td>增强模式（有限接管）</td>
    <td>增强模式（有限接管）</td>
    <td>完整 TUN 虚拟网卡</td>
  </tr>
  <tr>
    <td>仪表板</td>
    <td>可通过浏览器访问 API 面板</td>
    <td>无</td>
    <td>内置 Web 仪表板</td>
  </tr>
  <tr>
    <td>交互方式</td>
    <td>纯菜单栏</td>
    <td>纯菜单栏</td>
    <td>菜单栏 + 可选仪表板</td>
  </tr>
  <tr>
    <td>适合用户</td>
    <td>专注 Meta 协议、追求极简的 macOS 用户</td>
    <td>传统协议用户、追求最轻量</td>
    <td>需要新协议 + 完整系统接管的专业用户</td>
  </tr>
</table>

<p>
  如果你已经确定机场提供的是 VLESS 或 Hysteria2 节点，且不需要完整的 TUN 接管，那么 ClashX Meta 在轻量和专注之间找到了一个甜蜜点。如果你需要更强的系统级控制，可以移步至 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX-Pro">ClashX Pro</a>。三者的配置文件完全互通，切换代价为零。
</p>

<hr>

<h2>总结</h2>

<blockquote>
  <p><strong>ClashX Meta 是 macOS 上为 Clash.Meta 内核量身定做的极简菜单栏客户端。它去掉了所有多余的负重，只保留最纯粹的 Meta 协议支持和最熟悉的菜单栏操作，让前沿协议在 Mac 上运行得安静且高效。</strong></p>
</blockquote>

<p>上手 ClashX Meta 只需三件事：</p>

<pre>
从 Releases 下载 → 导入机场订阅 → 勾选“设置为系统代理”并保持规则判断模式
</pre>

<p>
  之后，它会安静地待在菜单栏里，用最小的存在感帮你打理所有的网络分流。如果你希望探索更多可视化配置或跨平台同步玩法，本 Wiki 中其他十几款客户端指南随时待命。
</p>

<p align="right">
  <em>—— 下一篇推荐：<a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashN">ClashN 使用指南</a>，看 Windows 端的原生体验如何诠释同样的 Meta 内核。</em>
</p>

<hr>

<p align="center" style="color: gray; font-size: 0.9em;">
  本文档由 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows">Clashforwinodws/Clash-for-Winodows</a> 
  社区维护<br>
  页面地址：
  <a href="https://clashforwinodws.github.io/Clash-for-Winodows/">https://clashforwinodws.github.io/Clash-for-Winodows/</a>
</p>