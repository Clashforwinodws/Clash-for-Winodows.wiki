<!-- 
  本文为 FlClash 使用指南 
  仓库地址：https://github.com/Clashforwinodws/Clash-for-Winodows
  GitHub Pages：https://clashforwinodws.github.io/Clash-for-Winodows/
  所有内部链接均指向完整的 Wiki URL
-->
<h1 align="center">FlClash 使用指南</h1>

<p align="center">
<img width="1024" height="538" alt="image" src="https://github.com/user-attachments/assets/102b4bfb-b025-44a5-b69d-3f8f71b0a2de" /><br>
  <em>一个内核，全平台覆盖；一次配置，所有设备同步</em>
</p>

<hr>

<p>
  <strong>FlClash</strong> 是基于 Clash.Meta 内核、使用 Flutter 框架构建的跨平台代理客户端。它用一套代码实现了 Android、iOS、Windows、macOS、Linux 全平台覆盖，同时提供了高度一致的界面和操作体验。无论你手上拿的是手机、平板还是电脑，FlClash 都像一把万能钥匙，帮你打通机场节点与智能分流之间的最后一公里。
</p>

<blockquote>
  <p>
    如果你对代理工具的基础概念还不熟悉，建议先阅读 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/%E4%BB%80%E4%B9%88%E6%98%AF%E6%9C%BA%E5%9C%BA">什么是“机场”？</a> 
    这篇文章。理解机场与客户端的关系后，FlClash 就是你手中的<strong>全平台通行证</strong>。
  </p>
</blockquote>

<hr>

<h2>1. FlClash 是什么？</h2>

<p>一句话概括：</p>

<blockquote>
  <p><strong>FlClash = Clash.Meta 内核 + Flutter 跨平台界面</strong></p>
</blockquote>

<p>
  它不像传统客户端那样每个平台各写一套代码，而是利用 Google 的 Flutter 框架，在 Android、iOS、Windows、macOS 和 Linux 上实现了统一的 UI 与交互逻辑。这意味着无论你在哪个设备上打开 FlClash，看到的界面、操作方式、配置文件格式都是一模一样的，大幅降低了多设备用户的学习成本。
</p>

<p>
  它的后台引擎是 <strong>Clash.Meta 内核</strong>，这是原版 Clash 最活跃的社区分支，支持 VLESS、Hysteria2、TUIC 等新兴协议，以及 Proxy Provider 动态更新、WireGuard 出站等高级特性。因此，FlClash 不仅能满足日常分流需求，还能承载对协议前沿性有要求的硬核用户。
</p>

<pre>
机场提供节点与订阅
      ↓
订阅链接导入
      ↓
FlClash (Clash.Meta 内核解析)
      ↓
规则引擎匹配
      ↓
按策略分流至最优节点
      ↓
目标网站
</pre>

<hr>

<h2>2. 为什么选择 FlClash？</h2>

<p>在 Clash 客户端百花齐放的今天，FlClash 凭借独特的定位吸引了一大批用户：</p>

<h3>2.1 真正的全平台一致体验</h3>

<p>
  在手机上用过 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Android">Clash for Android</a>，在电脑上用 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Windows">Clash for Windows</a> 的用户都知道，不同客户端的界面和操作逻辑差异巨大，切换设备时总需要重新适应。FlClash 彻底解决了这个痛点——同一套代码、同一种设计语言，你在手机上学会的操作，电脑上完全一样。
</p>

<h3>2.2 支持最新协议</h3>

<p>FlClash 内置 Clash.Meta 内核，原生支持：</p>

<ul>
  <li>VLESS</li>
  <li>Hysteria / Hysteria2</li>
  <li>TUIC</li>
  <li>Shadowsocks (SS)</li>
  <li>VMess</li>
  <li>Trojan</li>
</ul>

<p>这意味着那些只提供 VLESS+Reality 或 Hysteria2 的新锐机场，FlClash 可以直接接入，不需要额外更换内核或客户端。</p>

<h3>2.3 界面现代，操作直觉化</h3>

<p>FlClash 采用了 Material Design 3 设计语言，卡片式布局、流畅动画、深色/浅色主题自适应，整体手感接近主流 Android/iOS 应用，比传统 Electron 客户端更加轻快顺滑。</p>

<h3>2.4 强大的订阅与配置管理</h3>

<p>
  FlClash 支持订阅链接自动更新、多机场共存、配置文件导入导出，还内置了规则编辑器，让你可以在手机或电脑上直接修改 YAML，无需来回传文件。更支持 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 配置标准</a>，与生态内其他客户端完全互通。
</p>

<h3>2.5 开源与活跃维护</h3>

<p>
  FlClash 是完全开源的项目，代码托管在 GitHub，由社区开发者持续维护。版本更新活跃，问题修复及时，隐私与安全有保障。
</p>

<hr>

<h2>3. 下载与安装</h2>

<p>FlClash 覆盖了桌面和移动两端，下载渠道统一：</p>

<ul>
  <li><strong>GitHub 官方 Releases 页面</strong>（推荐）</li>
  <li>部分平台的应用商店（如 Google Play、App Store 可能上架测试版本）</li>
</ul>

<p>各平台安装方式：</p>

<h3>Android</h3>
<ol>
  <li>下载 <code>.apk</code> 文件。</li>
  <li>在设置中允许「安装未知来源应用」。</li>
  <li>点击安装即可。</li>
</ol>

<h3>iOS</h3>
<ol>
  <li>通过 TestFlight 或侧载工具（如 AltStore）安装 <code>.ipa</code> 文件。</li>
  <li>由于系统限制，iOS 端的 VPN 接管需要按提示信任描述文件。</li>
</ol>

<h3>Windows</h3>
<ol>
  <li>下载 <code>.msix</code> 或 <code>.exe</code> 安装包。</li>
  <li>运行安装程序，按向导完成。</li>
  <li>桌面生成 FlClash 图标，双击启动。</li>
</ol>

<h3>macOS</h3>
<ol>
  <li>下载 <code>.dmg</code> 文件。</li>
  <li>拖入 Applications 文件夹。</li>
  <li>首次打开时需要在「系统设置 - 隐私与安全性」中允许运行。</li>
</ol>

<h3>Linux</h3>
<ol>
  <li>下载 <code>.AppImage</code> 或 <code>.deb/.rpm</code>。</li>
  <li>赋予执行权限后运行，或通过包管理器安装。</li>
</ol>

<p align="center">
<img width="984" height="592" alt="image" src="https://github.com/user-attachments/assets/8b1143e3-4c03-4344-9123-1a418c5617ed" /><br>
  <em>▲ 无论哪个平台，启动后的主界面都高度一致</em>
</p>

<hr>

<h2>4. 导入机场订阅</h2>

<p>机场提供的订阅链接是 FlClash 获取节点的入口，通常格式如下：</p>

<pre><code>https://your-airport.com/api/v1/client/subscribe?token=xxxx</code></pre>

<p>在 FlClash 中导入订阅非常简单：</p>

<ol>
  <li>打开 FlClash，进入 <strong>配置（Profiles）</strong> 页面。</li>
  <li>点击右下角的「+」按钮，选择 <strong>从 URL 导入</strong>。</li>
  <li>粘贴订阅链接，可自定义一个名称（如「主机场」）。</li>
  <li>点击下载，FlClash 会自动拉取并解析节点信息。</li>
</ol>

<p align="center">
<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/59709031-020a-4426-b92c-28130c2f76b7" /><br>
  <em>▲ 下载成功后，节点和规则即刻就绪</em>
</p>

<blockquote>
  <p>
    如果订阅链接下载失败，可先阅读 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    中的订阅排错章节，了解常见问题和解决方法。
  </p>
</blockquote>

<hr>

<h2>5. 界面与核心功能</h2>

<p>FlClash 的界面设计追求简洁直观，底部导航栏包含几个核心标签：</p>

<h3>5.1 主页（Home）</h3>

<p>展示当前连接状态、流量速率、总上传/下载量，以及快速开关代理的按钮。你可以在这里一键切换 <strong>全局 / 规则 / 直连</strong> 模式，无需深入菜单。</p>

<p align="center">
<img width="986" height="592" alt="image" src="https://github.com/user-attachments/assets/5f20b3a5-50fa-4dd9-a333-fef8e6e9f2c7" /><br>
  <em>▲ 卡片式设计，核心信息一目了然</em>
</p>

<h3>5.2 代理（Proxies）</h3>

<p>列出所有节点和策略组。策略组的图标明确标示了类型——手动选择、自动测速（闪电图标）、故障转移。点击任意策略组即可切换节点，延迟数值实时显示，帮助快速决策。</p>

<h3>5.3 规则（Rules）</h3>

<p>展示当前配置中的所有分流规则，支持按类型（域名、IP、进程等）分类查看。你可以临时修改某条规则的目标策略组，立即观察效果，而无需编辑配置文件。</p>

<h3>5.4 日志（Logs）</h3>

<p>实时滚动显示 DNS 查询、连接建立、规则匹配过程。日志信息按颜色分级，红色代表连接被拒绝或超时，点击条目可复制或搜索相关资料。</p>

<h3>5.5 设置（Settings）</h3>

<p>包含内核管理、网络设置、外观选项等：</p>
<ul>
  <li><strong>内核切换</strong>：可在 Clash.Meta 和 Clash Premium 之间选择（若内置多内核）。</li>
  <li><strong>TUN 模式</strong>：用于接管系统级流量，让不支持代理的应用也走规则。</li>
  <li><strong>DNS 设置</strong>：配置 DoH/DoT 等加密 DNS，防止泄露。</li>
  <li><strong>主题切换</strong>：深色/浅色/随系统。</li>
</ul>

<hr>

<h2>6. 代理模式详解</h2>

<p>FlClash 提供三种经典代理模式，与 Clash 生态保持统一：</p>

<table>
  <tr>
    <th>模式</th>
    <th>行为</th>
    <th>适用场景</th>
  </tr>
  <tr>
    <td>规则（Rule）</td>
    <td>按配置文件中的规则智能分流</td>
    <td>日常使用，推荐</td>
  </tr>
  <tr>
    <td>全局（Global）</td>
    <td>所有流量走代理</td>
    <td>测试、需要全局境外 IP</td>
  </tr>
  <tr>
    <td>直连（Direct）</td>
    <td>所有流量不走代理</td>
    <td>临时关闭代理、内网访问</td>
  </tr>
</table>

<p>大部分时间，你只需要保持 <strong>规则模式</strong>。FlClash 会根据你导入的规则集自动将国内流量直连、国外流量走代理，实现零手动切换。</p>

<hr>

<h2>7. 配置文件：一切皆可定制</h2>

<p>FlClash 使用的配置文件格式与 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Windows">Clash for Windows</a> 
  完全兼容，是一个标准的 YAML 文件。
</p>

<p>你可以在 FlClash 内置的编辑器中直接查看和修改配置：</p>

<pre><code class="language-yaml">proxies:
  - name: "日本-Hysteria"
    type: hysteria2
    server: jp.example.com
    port: 443
    password: your-password

proxy-groups:
  - name: "流媒体"
    type: select
    proxies:
      - "日本-Hysteria"
      - "美国-VLESS"

rules:
  - GEOSITE,netflix,流媒体
  - GEOSITE,youtube,流媒体
  - GEOIP,CN,DIRECT
  - MATCH,代理选择
</code></pre>

<p>进阶用户可以通过修改配置实现：</p>
<ul>
  <li>为 Netflix、Disney+ 指定专门的流媒体解锁节点。</li>
  <li>使用 Proxy Provider 从机场动态拉取节点并自动归类。</li>
  <li>设置 WireGuard 出站，将代理流量再转发到其他网络。</li>
</ul>

<blockquote>
  <p>
    如果你对配置文件语法不熟悉，建议先参考 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    中的配置详解，再在 FlClash 上实践。
  </p>
</blockquote>

<hr>

<h2>8. FlClash 与其他客户端的协同</h2>

<p>FlClash 虽然是一个独立的客户端，但它完美融入 Clash 生态，可以和其他客户端实现配置互通：</p>

<ul>
  <li>
    桌面端：
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Windows">Clash for Windows</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX">ClashX</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX-Pro">ClashX Pro</a>
  </li>
  <li>
    移动端：
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Android">Clash for Android</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Meta-for-Android">Clash Meta for Android</a>
  </li>
  <li>
    其他：
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Nyanpasu">Clash Nyanpasu</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge">Clash Verge</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Party">Clash Party</a>
  </li>
</ul>

<p>
  你可以在电脑上用 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
  精细打磨一份规则配置，然后导出文件，通过云盘或二维码发送给 FlClash 手机端导入，两端立刻拥有完全相同的分流体验。这正是 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-%E5%8F%91%E5%B1%95%E5%8F%B2">Clash 发展史</a> 
  中“一次配置，全平台共享”理念的完美体现。
</p>

<hr>

<h2>9. 常见问题与排错</h2>

<h3>9.1 导入订阅后看不到节点</h3>
<ul>
  <li>确认订阅链接是否直接返回 YAML 或 Base64 编码的节点文本，FlClash 会自动识别。</li>
  <li>检查机场是否限制了 API 请求频率或 User-Agent，可在 FlClash 订阅设置中自定义 User-Agent。</li>
</ul>

<h3>9.2 开启代理后部分应用无法联网</h3>
<ul>
  <li>在 Android/iOS 上，确保 FlClash 拥有 VPN 权限且未被系统后台限制。</li>
  <li>如果开启了 TUN 模式，部分应用可能因为 DNS 问题无法解析，尝试在设置中切换 DNS 服务器。</li>
  <li>查看 <strong>日志</strong> 页面，搜索对应域名，看规则是否将其引向了错误的策略组。</li>
</ul>

<h3>9.3 耗电或资源占用较高</h3>
<ul>
  <li>Clash.Meta 内核本身已经比较轻量，但在低端设备上长时间运行仍可能消耗电量和内存。</li>
  <li>可在设置中开启“仅在需要时连接”或降低日志级别来减少开销。</li>
  <li>如果不使用代理时，建议断开连接。</li>
</ul>

<h3>9.4 iOS 端如何安装？</h3>
<ul>
  <li>FlClash 的 iOS 版本可能通过 TestFlight 分发，名额有限。</li>
  <li>也可以通过侧载工具（如 AltStore、SideStore）安装 IPA 文件，需要每周重签一次。</li>
</ul>

<hr>

<h2>10. FlClash 与其他客户端的对比</h2>

<p>为了帮你快速定位，这里将 FlClash 与同生态内其他主流客户端做个简明对比：</p>

<table>
  <tr>
    <th></th>
    <th>FlClash</th>
    <th>Clash Verge Rev</th>
    <th>Clash for Windows</th>
    <th>Clash for Android</th>
  </tr>
  <tr>
    <td>平台覆盖</td>
    <td>Android/iOS/Windows/macOS/Linux</td>
    <td>Windows/macOS/Linux</td>
    <td>Windows</td>
    <td>Android</td>
  </tr>
  <tr>
    <td>内核</td>
    <td>Clash.Meta</td>
    <td>Clash.Meta</td>
    <td>Clash Premium / Meta</td>
    <td>Clash Premium</td>
  </tr>
  <tr>
    <td>界面框架</td>
    <td>Flutter（跨平台一致）</td>
    <td>Tauri（轻量）</td>
    <td>Electron</td>
    <td>原生 Android</td>
  </tr>
  <tr>
    <td>新协议支持</td>
    <td>VLESS, Hysteria2, TUIC</td>
    <td>VLESS, Hysteria2, TUIC</td>
    <td>需切换 Meta 内核</td>
    <td>需换 Meta 版客户端</td>
  </tr>
  <tr>
    <td>多端配置同步</td>
    <td>原生跨平台，体验一致</td>
    <td>需导出配置手动同步</td>
    <td>需导出配置手动同步</td>
    <td>需导出配置手动同步</td>
  </tr>
</table>

<p>
  总的来说，如果你需要覆盖手机和电脑且追求统一体验，FlClash 是绝佳选择；如果主力是桌面端，也可以考虑 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a>。两个客户端的配置文件通用，随时可以切换。
</p>

<hr>

<h2>总结</h2>

<blockquote>
  <p><strong>FlClash 是一个内核先进、界面一致、覆盖全平台的 Clash 客户端。它以 Clash.Meta 为引擎，用 Flutter 统一了所有设备的操作体验，让“一次配置、多端同步”变得前所未有的简单。</strong></p>
</blockquote>

<p>只需记住三条核心操作：</p>

<pre>
下载安装 → 导入机场订阅 → 开启规则模式
</pre>

<p>你就已经拿到了通往自由网络的钥匙。剩下的，就是尽情享受智能分流带来的便利，并随时在手机、平板、电脑之间无缝切换——FlClash 已经帮你铺平了道路。</p>

<p align="right">
  <em>—— 下一篇推荐：<a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev 使用指南</a>，探索桌面端最现代的分流体验。</em>
</p>

<hr>

<p align="center" style="color: gray; font-size: 0.9em;">
  本文档由 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows">Clashforwinodws/Clash-for-Winodows</a> 
  社区维护<br>
  页面地址：
  <a href="https://clashforwinodws.github.io/Clash-for-Winodows/">https://clashforwinodws.github.io/Clash-for-Winodows/</a>
</p>