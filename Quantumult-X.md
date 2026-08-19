<!-- 
  本文为 Quantumult X 使用指南 
  仓库地址：https://github.com/Clashforwinodws/Clash-for-Winodows
  GitHub Pages：https://clashforwinodws.github.io/Clash-for-Winodows/
  所有内部链接均指向完整的 Wiki URL
-->
<h1 align="center">Quantumult X 使用指南</h1>

<p align="center">
 <img width="738" height="387" alt="image" src="https://github.com/user-attachments/assets/7c6db0c8-e31e-49f0-83f6-a0db8c65ead2" /><br>
  <em>iOS 上的全能网络工具箱——代理、重写、脚本，一个 App 全搞定</em>
</p>

<hr>

<p>
  <strong>Quantumult X</strong> 是 iOS 平台上最具性价比的专业级网络工具。它常被拿来与 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Surge">Surge</a> 
  比较，但价格更为亲民，功能却丝毫不缩水：除了稳定的代理分流，它还内置了强大的 HTTPS 解密（MitM）、请求/响应重写、JavaScript 脚本引擎，以及灵活的远程资源解析器。对于已经熟悉 Clash 生态、但又希望在 iPhone 或 iPad 上拥有更多“折腾空间”的用户来说，Quantumult X 是从 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Android">Clash for Android</a> 
  平滑迁移到 iOS 后的理想归宿。
</p>

<blockquote>
  <p>
    如果你是第一次接触代理工具，请先阅读 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/%E4%BB%80%E4%B9%88%E6%98%AF%E6%9C%BA%E5%9C%BA">什么是“机场”？</a> 
    和 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    打好基础。当你理解了节点、订阅和规则之后，Quantumult X 就是你手掌心里那台<strong>既能开车又能修车的移动工作站</strong>。
  </p>
</blockquote>

<hr>

<h2>1. Quantumult X 是什么？</h2>

<p>一个多面手的定义：</p>

<blockquote>
  <p><strong>Quantumult X = 高性能代理核心 + 强大的重写与脚本能力 + 仅限 iOS 平台的独占体验</strong></p>
</blockquote>

<p>
  它自身不提供代理节点，你需要导入<strong>机场订阅链接</strong>、手动添加服务器，或使用它独特的“资源解析器”自动转换 Clash 订阅。与 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Meta-for-Android">Clash Meta for Android</a> 
  不同的是，Quantumult X 的定位不仅仅是一个分流器——它允许你通过 JavaScript 脚本在流量经过时动态修改请求和响应，实现去广告、自动签到、Cookie 获取等高级玩法。这种“代理 + 中间人 + 脚本”的组合，让它在 iOS 上几乎没有对手。
</p>

<p>它的能力范围异常宽广：</p>

<pre>
机场订阅 / 手动节点 / Clash 订阅
      ↓
导入 Quantumult X
      ↓
代理引擎 + 规则系统
      ↓
按需分流、重写请求、运行脚本
      ↓
干净、高效、可定制的网络环境
</pre>

<hr>

<h2>2. 为什么选择 Quantumult X？</h2>

<p>在 iOS 这个相对封闭的平台上，Quantumult X 凭借以下特质脱颖而出：</p>

<h3>2.1 强大的重写与脚本引擎</h3>

<p>
  与 Surge 类似，Quantumult X 支持 MitM 解密 HTTPS 流量，并提供了极为灵活的<strong>重写（Rewrite）</strong>和<strong>脚本（Script）</strong>功能。你可以轻松实现：
</p>
<ul>
  <li>屏蔽应用内广告（例如 YouTube、微博、知乎的常见广告规则）</li>
  <li>自动获取 Cookie 并用于签到（如京东、哔哩哔哩）</li>
  <li>修改 API 响应，解锁部分应用的会员功能（在合法与合规的前提下）</li>
  <li>实现精准的分流逻辑，让特定域名走特定策略组</li>
</ul>

<p>这些能力在 Clash 生态的移动端客户端（如 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash</a>）中基本是缺失的，而这正是 Quantumult X 的核心价值所在。</p>

<h3>2.2 资源解析器：Clash 订阅无缝转换</h3>

<p>
  Quantumult X 原生并不直接支持 Clash YAML 订阅，但它独创的<strong>资源解析器（Resource Parser）</strong>可以从远程加载一段 JavaScript 代码，将 Clash 订阅自动转换成 Quantumult X 可识别的节点格式。这意味着你之前积累的所有机场 Clash 订阅，都可以原封不动地导入 Quantumult X，无需手动逐个节点搬运。
</p>

<h3>2.3 策略组设计灵活，可精细控制</h3>

<p>
  与 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Windows">Clash for Windows</a> 
  的策略组类似，Quantumult X 支持手动选择、自动测速、故障转移等策略组类型，并且允许策略组之间互相嵌套。配合“规则集”功能，你可以为不同类别的流量（如流媒体、AI 服务、广告拦截）建立独立的规则集合，维护起来非常清晰。
</p>

<h3>2.4 iOS 专属的稳定与省电</h3>

<p>
  Quantumult X 针对 iOS 的 Network Extension 做了深度优化，在 iPhone 上长时间保持连接时，耗电量控制得相当出色。它支持按需连接（On-Demand）、始终在线（Always-On），以及与快捷指令（Shortcuts）的联动，可以自动化你的代理行为。
</p>

<h3>2.5 相对实惠的价格与活跃社区</h3>

<p>
  相比 Surge 的高昂价格，Quantumult X 的买断制价格更为亲民，且它拥有一个极其活跃的社区。网上有海量的规则集、脚本和配置模板，你可以直接导入使用，无需从零开始。
</p>

<hr>

<h2>3. 下载与安装</h2>

<p>
  Quantumult X 是一款通过 Apple App Store 分发的付费应用。由于它不在我们维护的 GitHub Releases 中，你需要直接在 App Store 搜索并购买。以下是官方获取方式：
</p>

<ul>
  <li><strong>App Store</strong>：在 iPhone 或 iPad 上打开 App Store，搜索 “Quantumult X”，点击购买并下载。注意认准开发者为 “Cross Utility Ltd.”。</li>
</ul>

<p>
  如果你在寻找与 Quantumult X 配合使用的其他客户端（例如在 Windows 或 Android 上使用相同的机场节点），我们推荐你收藏本 Wiki 的资源页面：
</p>

<p align="center">
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/releases" target="_blank">
    <strong>📦 Clashforwinodws 官方 Releases 页面</strong>
  </a>
</p>

<p style="text-align: center; color: gray;">
  ▲ 该页面包含了本 Wiki 提及的多款 Clash 客户端最新版本。你可以在其他设备上使用 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
  或 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/v2rayNG">v2rayNG</a> 等工具，与 Quantumult X 共享同一份机场订阅。
</p>

<p>安装完成后，Quantumult X 会请求添加 VPN 配置，请点击“允许”。如果后续需要使用重写或脚本功能，还需要安装并信任 MitM 证书。</p>

<p align="center">
<img width="473" height="1024" alt="image" src="https://github.com/user-attachments/assets/50ed8768-8e1e-40eb-b4ce-61be463dabc2" /><br>
  <em>▲ Quantumult X 的仪表板，信息密度高且布局清晰</em>
</p>

<hr>

<h2>4. 导入机场订阅</h2>

<p>Quantumult X 支持多种导入方式，最常见的是使用其“资源解析器”来兼容 Clash 订阅。假设你有一个 Clash 订阅链接：</p>

<pre><code>https://your-airport.com/sub?token=xxxx&flag=clash</code></pre>

<p>导入步骤如下：</p>

<ol>
  <li>打开 Quantumult X，点击底部导航栏的 <strong>设置</strong> 图标。</li>
  <li>在“订阅”一栏中，点击“节点”，然后选择右上角的“+”号。</li>
  <li>粘贴你的 Clash 订阅链接，并在“资源解析器”一栏填入一个可用的解析器地址（社区中公开的解析器很多，例如 <code>https://raw.githubusercontent.com/KOP-XIAO/QuantumultX/master/Scripts/resource-parser.js</code>）。</li>
  <li>保存后，Quantumult X 会自动下载并解析节点，完成后即可在“节点”列表中看到它们。</li>
</ol>

<p align="center">
<img width="473" height="1024" alt="image" src="https://github.com/user-attachments/assets/9c0da5bc-212d-4ed3-a1f7-99b36aaa45ec" /><br>
  <em>▲ 使用资源解析器，Clash 订阅可以无缝转换为 Quantumult X 节点</em>
</p>

<blockquote>
  <p>
    如果你没有 Clash 订阅，而是机场直接提供 Quantumult X 格式的订阅链接（通常以 <code>quantumult x</code> 为 target），则无需解析器，直接导入即可。更多关于订阅转换的细节，请参阅 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    中的相关章节。
  </p>
</blockquote>

<hr>

<h2>5. 界面与核心功能</h2>

<p>Quantumult X 的界面分为几个主要标签页，底部导航是它的功能中枢。</p>

<h3>5.1 仪表板</h3>
<p>顶部是连接开关、当前节点和实时速率。下方以卡片形式展示“节点”“策略组”“规则”“重写”“脚本”等模块的概况。所有模块的启用状态一目了然，点击即可进入详细设置。</p>

<h3>5.2 节点与策略组</h3>
<p>节点列表中，每个节点显示名称、类型和延迟。策略组则支持“手动选择”“自动测速”“故障转移”等，与 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
  的逻辑非常相似。你可以将策略组嵌套，比如“流媒体”组里包含“香港节点”和“美国节点”两个子组。</p>

<h3>5.3 规则与重写</h3>
<p>规则页面管理分流规则，支持 <code>DOMAIN</code>、<code>DOMAIN-SUFFIX</code>、<code>IP-CIDR</code>、<code>GEOIP</code> 等多种匹配方式。重写页面则承载 URL 重写规则，用于修改请求或响应。你可以从社区导入现成的重写规则集，轻松实现去广告或解锁功能。</p>

<h3>5.4 脚本</h3>
<p>脚本功能是 Quantumult X 的灵魂。它允许你在请求前或响应后执行 JavaScript，实现动态修改。例如，自动获取 Cookie、修改响应体、模拟登录等。社区中有海量脚本，覆盖了签到、比价、去广告等场景。</p>

<h3>5.5 设置</h3>
<p>这里集中管理 MitM 证书、DNS、按需连接、始终在线、以及各种高级选项。开启 MitM 后，Quantumult X 才能解密 HTTPS 流量并执行重写和脚本。</p>

<hr>

<h2>6. 代理模式详解</h2>

<table>
  <tr>
    <th>模式</th>
    <th>行为</th>
    <th>适用场景</th>
  </tr>
  <tr>
    <td>规则模式</td>
    <td>严格按照配置中的规则分流</td>
    <td>日常使用，推荐</td>
  </tr>
  <tr>
    <td>全局模式</td>
    <td>所有流量走同一个出口</td>
    <td>测试或临时统一 IP</td>
  </tr>
  <tr>
    <td>直连模式</td>
    <td>完全关闭代理</td>
    <td>暂停代理</td>
  </tr>
</table>

<p>Quantumult X 没有独立的“增强模式”或“TUN 模式”，因为它在 iOS 上默认就使用 Network Extension 接管了全部流量。因此，规则模式就是最全面的控制方式。日常使用中，保持 <strong>规则模式</strong> 即可。</p>

<hr>

<h2>7. 配置文件与 Clash 生态的互通</h2>

<p>
  Quantumult X 的配置语法与 Clash YAML 不同，它使用类似 INI 的分段格式，并大量使用“资源解析器”来兼容 Clash。以下是一个包含 VLESS 节点和分流规则的配置片段，用于展示其结构：
</p>

<pre><code class="language-ini">[server_local]
sh-01 = vmess, example.com, 443, username=your-uuid, ws=true, ws-path=/path, tls=true, tls-verification=true

[policy]
static=香港, sh-01, image=https://raw.githubusercontent.com/example/icon.png
available=自动测速, 香港, 日本, img-url=https://raw.githubusercontent.com/example/speed.png

[filter_local]
host-suffix, openai.com, proxy
host-suffix, apple.com, direct
geoip, cn, direct
final, proxy
</code></pre>

<p>
  实际上，大多数用户并不需要手写 Quantumult X 配置。社区提供了大量的“懒人配置”，以及能够自动生成配置的远程资源。你只需导入一个主配置链接，它会自动拉取节点、规则、重写和脚本。
</p>

<blockquote>
  <p>
    想要深入了解配置和规则语法？请参考 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    中关于规则逻辑的通用讲解，这些思维在 Quantumult X 中同样适用。
  </p>
</blockquote>

<hr>

<h2>8. Quantumult X 与本 Wiki 中其他客户端的协同</h2>

<p>
  Quantumult X 虽然是一款 iOS 独占工具，但它与 Clash 生态的配合却非常自然：
</p>

<ul>
  <li>在 iPhone 上用 Quantumult X 享受脚本和重写带来的便利，同时在其他设备（如 Windows 或 Android）上使用 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
    或 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/v2rayNG">v2rayNG</a>，通过同一份机场订阅保持节点同步。</li>
  <li>你可以将 Quantumult X 中验证有效的分流规则和重写脚本，分享给使用 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX-Pro">ClashX Pro</a> 
    的 Mac 用户（需转换格式），反之亦然。</li>
  <li>如果你同时使用 Surge 和 Quantumult X，社区中有许多双平台的规则集可以通用，只需少量修改。</li>
</ul>

<p>
  其他可搭配的客户端还包括 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Sing-Box">Sing-Box</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Hiddify-Next">Hiddify Next</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/karing">karing</a> 等。
  这种跨生态的协作，正是 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-%E5%8F%91%E5%B1%95%E5%8F%B2">Clash 发展史</a> 
  中开放精神的体现。
</p>

<hr>

<h2>9. 常见问题与排错</h2>

<h3>9.1 订阅导入后节点列表为空</h3>
<ul>
  <li>确认订阅链接在浏览器中能正常打开。</li>
  <li>检查资源解析器地址是否可用，尝试更换其他公开解析器。</li>
  <li>如果是 Clash 订阅，确保链接带有 <code>flag=clash</code> 参数，或使用通用的 V2Ray 格式订阅。</li>
</ul>

<h3>9.2 开启 MitM 后部分应用提示网络异常</h3>
<ul>
  <li>确认 MitM 证书已安装并在“设置 - 通用 - 关于本机 - 证书信任设置”中启用完全信任。</li>
  <li>部分应用会检测 MitM，此时需要在 MitM 设置中将该应用的域名加入“跳过”列表。</li>
</ul>

<h3>9.3 重写或脚本不生效</h3>
<ul>
  <li>检查对应规则是否在“重写”或“脚本”页面中启用。</li>
  <li>确认脚本文件的来源和语法无误，可以尝试重新下载或更新脚本。</li>
</ul>

<h3>9.4 如何与其他设备共享节点？</h3>
<ul>
  <li>你可以将 Quantumult X 中的节点手动导出为二维码或链接，然后在其他客户端导入。不过更简单的方法是直接使用同一个机场订阅链接，在所有设备上分别导入。</li>
</ul>

<hr>

<h2>10. Quantumult X 与 iOS 上其他优质客户端的对比</h2>

<table>
  <tr>
    <th></th>
    <th>Quantumult X</th>
    <th>Surge</th>
    <th>FlClash (iOS)</th>
  </tr>
  <tr>
    <td>价格</td>
    <td>买断制，相对便宜</td>
    <td>买断制，价格较高</td>
    <td>免费开源</td>
  </tr>
  <tr>
    <td>脚本与重写</td>
    <td>✅ 强大，社区脚本丰富</td>
    <td>✅ 更强大，但门槛更高</td>
    <td>❌ 仅基础代理，无脚本</td>
  </tr>
  <tr>
    <td>Clash 订阅兼容</td>
    <td>需资源解析器</td>
    <td>需转换</td>
    <td>原生支持</td>
  </tr>
  <tr>
    <td>协议支持</td>
    <td>SS, VMess, Trojan, VLESS（通过解析）等</td>
    <td>极广，含 Reality 等</td>
    <td>Clash.Meta 全协议</td>
  </tr>
  <tr>
    <td>适合用户</td>
    <td>喜欢折腾脚本、追求性价比的 iOS 用户</td>
    <td>追求极致性能和调试能力的专业用户</td>
    <td>需要简单代理、Clash 规则一致的 iOS 用户</td>
  </tr>
</table>

<p>
  如果你在 iOS 上既想要强大的代理，又渴望脚本和重写的可玩性，Quantumult X 是目前最均衡的选择。如果你只需要纯粹的分流代理，并且希望与桌面端 Clash 配置保持一致，那么 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash</a> 的 iOS 版本也值得一试。
</p>

<hr>

<h2>总结</h2>

<blockquote>
  <p><strong>Quantumult X 是 iOS 平台上不可多得的全能网络工具。它将代理、分流、重写和脚本融为一体，让一部 iPhone 就能完成从日常上网到高级调试的全部任务。对于 Clash 用户来说，它是在移动端继续发挥“折腾精神”的最佳载体。</strong></p>
</blockquote>

<p>开始使用 Quantumult X 的核心路径：</p>

<pre>
从 App Store 下载 → 导入 Clash 订阅（使用资源解析器） → 加载社区规则与脚本 → 开启规则模式
</pre>

<p>
  完成这些之后，你的 iPhone 就拥有了一个既聪明又强大的网络中枢。如果想在更多平台上延续这种能力，本 Wiki 中的其他客户端指南已经为你铺好了道路。
</p>

<p align="right">
  <em>—— 下一篇推荐：<a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Surge">Surge 使用指南</a>，看另一款 iOS/macOS 上的性能怪兽如何定义专业代理的高度。</em>
</p>

<hr>

<p align="center" style="color: gray; font-size: 0.9em;">
  本文档由 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows">Clashforwinodws/Clash-for-Winodows</a> 
  社区维护<br>
  页面地址：
  <a href="https://clashforwinodws.github.io/Clash-for-Winodows/">https://clashforwinodws.github.io/Clash-for-Winodows/</a>
</p>