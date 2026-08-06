<!-- 
  本文为 Surge 使用指南 
  仓库地址：https://github.com/Clashforwinodws/Clash-for-Winodows
  GitHub Pages：https://clashforwinodws.github.io/Clash-for-Winodows/
  所有内部链接均指向完整的 Wiki URL
-->
<h1 align="center">Surge 使用指南</h1>

<p align="center">
<img width="1024" height="538" alt="image" src="https://github.com/user-attachments/assets/a664c0d3-e037-4ca6-a6b8-41520de85edf" /><br>
  <em>Apple 生态上的性能怪兽——用极致的规则引擎与模块化设计，重新定义代理上限</em>
</p>

<hr>

<p>
  <strong>Surge</strong> 是 macOS 与 iOS 平台上一款老牌、专业、闭源的网络代理与调试工具。它并非 Clash 生态的一员，却深刻影响了包括 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-%E5%8F%91%E5%B1%95%E5%8F%B2">Clash 发展史</a> 
  在内的诸多现代代理客户端的规则语法与设计理念。相比我们在本 Wiki 中介绍的各类 Clash 客户端，Surge 更像是一个“全栈网络工具箱”——除了常规的机场订阅与智能分流，它还提供了强大的抓包分析、网络请求重写、MitM 解密、本地 DNS 映射以及高度可定制的模块化配置，是开发者、网络工程师和重度代理用户手中的终极武器。
</p>

<blockquote>
  <p>
    如果你对代理世界还比较陌生，建议先阅读 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/%E4%BB%80%E4%B9%88%E6%98%AF%E6%9C%BA%E5%9C%BA">什么是“机场”？</a> 
    和 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    建立基础。等你习惯了代理的基本操作，Surge 就是那架<strong>同时拥有战斗机引擎与实验室显微镜的超级飞行器</strong>。
  </p>
</blockquote>

<hr>

<h2>1. Surge 是什么？</h2>

<p>一个多维度的定义：</p>

<blockquote>
  <p><strong>Surge = 高性能代理核心 + 完整的网络调试套件 + 模块化配置 + 仅限 Apple 平台的独占体验</strong></p>
</blockquote>

<p>
  它自身不提供任何代理节点，你需要导入<strong>机场订阅链接</strong>或者手动添加服务器才能让流量通过它转发。但与 Clash 系列客户端不同，Surge 的功能边界远远超出“分流上网”。它可以作为中间人（MitM）解密 HTTPS 流量，允许你编写规则重写请求与响应（比如自动给 API 返回的 JSON 注入字段，或屏蔽特定广告），还能充当本地的 DNS 服务器，实现域名劫持、广告过滤和私有 DNS 解析。在 macOS 上，Surge 甚至可以将自身作为网关，接管整个局域网的流量，让所有设备都享受同一套规则。
</p>

<p>它的工作范围异常宽广：</p>

<pre>
机场订阅 / 自建节点
      ↓
导入 Surge
      ↓
代理引擎 + 规则系统
      ↓
按需分流、重写、MitM、DNS 干预
      ↓
纯净、高速、可调试的网络环境
</pre>

<hr>

<h2>2. 为什么选择 Surge？</h2>

<p>Surge 的定价不算低廉，且仅限 Apple 平台，但它依然拥有大量忠实用户。理由如下：</p>

<h3>2.1 无与伦比的性能</h3>

<p>
  同样是接管系统流量，Surge 在 macOS 上的 TUN 实现和 iOS 上的 Network Extension 都经过了极致的优化。在千兆宽带上，它仍能保持极低的 CPU 占用，几乎不增加网络延迟。对于追求“代理后测速依然跑满带宽”的用户来说，Surge 是少数能做到这一点的选择。即便是我们在本 Wiki 中推崇的 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
  或 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Mihomo-Party">Mihomo Party</a>，在纯转发性能上也很难超越经过多年打磨的 Surge。
</p>

<h3>2.2 强大的规则与模块系统</h3>

<p>
  Surge 的规则语法是许多后来者模仿的对象。它支持域名、域名后缀、IP 段、GeoIP、规则集（Rule-Set）、进程名等海量匹配条件，并且通过<strong>模块（Module）</strong>系统将规则片段化——你可以像安装插件一样，一键加载“YouTube 去广告模块”“GitHub 加速模块”“AI 分流模块”，无需修改主配置。这个设计后来被 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX-Pro">ClashX Pro</a> 
  的“配置片段”和 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
  的“混合配置”所借鉴。
</p>

<h3>2.3 抓包与调试，开发者的瑞士军刀</h3>

<p>
  Surge 内置了完整的 MitM 代理和网络抓包器。连接成功后，你可以像使用 Charles 或 Wireshark 那样，查看每一个 HTTP/HTTPS 请求的头部、Body、响应时间，甚至修改后再发送。对于需要调试接口、分析应用网络行为的开发者而言，Surge 是唯一一个将“代理”和“抓包”无缝融合的工具。
</p>

<h3>2.4 iOS 上的最佳代理体验</h3>

<p>
  在 iOS 端，由于系统限制，很多代理客户端只能实现基础的 VPN 接管。Surge 却充分利用了 Network Extension 的各项能力，做到了精细的分应用代理、按需连接（On-Demand）、始终在线（Always-On）以及出色的电池续航。相比之下，我们在 iOS 上推荐的 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash</a> 
  和 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Hiddify-Next">Hiddify Next</a> 
  虽已非常优秀，但 Surge 在 iOS 上的成熟度和稳定性仍然处于独一档。
</p>

<h3>2.5 活跃的社区与模板生态</h3>

<p>
  尽管 Surge 本身是闭源的，但它拥有一个高度活跃的用户社区。你可以在 GitHub 上找到成千上万个共享的 Surge 配置模板、规则集和模块，覆盖了从流媒体解锁到广告拦截再到 AI 服务分流的所有场景。许多模板甚至比 Clash 生态中的现成配置还要精细。
</p>

<hr>

<h2>3. 下载与安装</h2>

<p>
  Surge 不在本 Wiki 维护的 GitHub Releases 中直接提供，因为它是一款通过 Apple 官方渠道分发的商业软件。你可以通过以下方式获取：
</p>

<ul>
  <li><strong>macOS</strong>：访问 <strong>Mac App Store</strong> 搜索“Surge”购买并下载，或从 Surge 官网 <code>nssurge.com</code> 下载试用版。</li>
  <li><strong>iOS</strong>：在 <strong>App Store</strong> 中搜索“Surge”购买安装。注意区分与“Surge 5”的版本号，选择当前最新大版本即可。</li>
</ul>

<p>
  如果你在寻找 Surge 的配置模板、规则集或相关辅助工具，我们依然推荐你收藏本 Wiki 的 Releases 页面，那里汇集了各类客户端的便携版与最新资源包：
</p>

<p align="center">
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/releases" target="_blank">
    <strong>📦 Clashforwinodws 官方 Releases 页面</strong>
  </a>
</p>

<p style="text-align: center; color: gray;">
  ▲ 该页面包含了本文提及的多款 Clash 客户端最新版本，你可以下载后与 Surge 配合使用，或在无法使用 Surge 的设备上作为替代方案。
</p>

<p>安装完成后，Surge 会驻留在 macOS 菜单栏或 iOS 的 VPN 设置中。首次启动它会引导你完成“允许 VPN 配置”和“安装 MitM 证书”等必要步骤。</p>

<p align="center">
<img width="471" height="1024" alt="image" src="https://github.com/user-attachments/assets/eecaffaf-8581-48da-8271-25dfc220ab35" /><br>
  <em>▲ Surge 的仪表板，信息密度极高但条理清晰</em>
</p>

<hr>

<h2>4. 导入机场订阅</h2>

<p>Surge 支持多种订阅格式，最常见的是它自家的“Surge 托管配置”以及通用的 Clash 订阅。一个典型的机场订阅链接可能长这样：</p>

<pre><code>https://your-airport.com/sub?target=surge&token=xxxx</code></pre>

<p>在 Surge 中操作：</p>

<ol>
  <li>打开 Surge，切换到 <strong>配置</strong> 标签页。</li>
  <li>点击左上角的“+”按钮，选择 <strong>URL 导入</strong>。</li>
  <li>粘贴机场提供的订阅链接，Surge 会自动识别格式并下载。</li>
  <li>下载完成后，点击该配置旁边的勾选按钮将其设为当前使用。</li>
</ol>

<p align="center">
<img width="471" height="1024" alt="image" src="https://github.com/user-attachments/assets/ad50f972-ec4f-4950-b0ae-db6658712ba6" /><br>
  <em>▲ Surge 的配置管理支持多份托管链接，并可设置自动更新策略</em>
</p>

<blockquote>
  <p>
    如果机场没有直接提供 Surge 格式的订阅，你仍可以使用通用 Clash 订阅。Surge 会尝试解析其中的节点信息。若遇到格式不兼容的情况，请查阅 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    中的订阅转换部分，使用在线工具将 Clash 订阅转为 Surge 格式。
  </p>
</blockquote>

<hr>

<h2>5. 界面与核心功能</h2>

<p>Surge 的界面在最近的版本中趋向于现代化的卡片式布局，但核心功能区的深度令人敬畏：</p>

<h3>5.1 仪表板</h3>
<p>顶部是代理开关、当前出口节点、实时速率和流量统计。下方依次排列着“规则”“策略组”“DNS”“模块”等快捷入口。所有的网络活动都以图表形式实时呈现。</p>

<h3>5.2 策略组与节点</h3>
<p>与 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Windows">Clash for Windows</a> 
  类似，Surge 的策略组支持手动选择、自动测速（URL-Test）、故障转移（Fallback）等。但独特的是，Surge 允许策略组之间嵌套，并且可以为每个策略组单独设置延迟测试 URL 和测试间隔，精细度极高。</p>

<h3>5.3 规则编辑器</h3>
<p>Surge 的规则编辑是纯文本模式，但内置了语法高亮、自动补全和实时错误提示。它支持 <code>DOMAIN</code>、<code>DOMAIN-SUFFIX</code>、<code>DOMAIN-KEYWORD</code>、<code>IP-CIDR</code>、<code>GEOIP</code>、<code>RULE-SET</code> 等大量匹配类型。规则集（Rule-Set）可以从远程 URL 动态加载，这是 Clash 中 Proxy Provider 和 Rule Provider 的灵感来源。</p>

<h3>5.4 抓包器（MitM）</h3>
<p>这是 Surge 独有的杀手锏。开启 MitM 并安装证书后，你可以查看、搜索、甚至重写任何经过 Surge 的 HTTPS 流量。对于需要拦截和修改 API 请求的场景（如去广告、破解内购检测、自动化测试），Surge 提供了一个可视化的流量列表和重写规则编辑器。</p>

<h3>5.5 模块中心</h3>
<p>模块是 Surge 的插件系统。社区贡献了海量模块：从“哔哩哔哩港澳台解锁”到“OpenAI 分流”，再到“京东淘宝历史价格”，你只需点击导入，无需理解底层规则即可让功能生效。模块之间可以排序、启用或禁用，完全独立于主配置。</p>

<h3>5.6 DNS 与网关</h3>
<p>Surge 可以作为本地 DNS 服务器运行，支持 DoH、DoT、DNS over QUIC，并可以设置域名映射和黑名单。在 macOS 上开启“增强模式”后，Surge 会将自身提升为系统网关，接管整个局域网的流量，让连上同一 Wi-Fi 的手机、游戏机也受规则保护。</p>

<hr>

<h2>6. 代理模式详解</h2>

<table>
  <tr>
    <th>模式</th>
    <th>行为</th>
    <th>适用场景</th>
  </tr>
  <tr>
    <td>配置模式</td>
    <td>严格按当前配置文件中的规则执行分流</td>
    <td>日常使用，最推荐</td>
  </tr>
  <tr>
    <td>全局模式</td>
    <td>所有流量走同一个出口</td>
    <td>临时测试节点</td>
  </tr>
  <tr>
    <td>直连模式</td>
    <td>完全关闭代理</td>
    <td>内网调试</td>
  </tr>
  <tr>
    <td><strong>增强模式</strong></td>
    <td>Surge 成为虚拟网关，接管所有非代理应用的流量</td>
    <td>需要让终端、虚拟机等走规则时</td>
  </tr>
</table>

<p>绝大多数情况下，保持 <strong>配置模式</strong> 即可。需要深度接管时再临时开启增强模式，Surge 会自动处理路由和 DNS，几乎不需要额外配置。</p>

<hr>

<h2>7. 配置文件与 Clash 生态的互通</h2>

<p>
  Surge 的配置语法是 Clash 规则语法的重要源头。两者在很多地方非常相似，但又各有扩展。以下是一个包含 Reality 节点和重写模块的 Surge 配置片段：
</p>

<pre><code class="language-ini">[General]
loglevel = notify
dns-server = system, 223.5.5.5, https://dns.alidns.com/dns-query

[Proxy]
JP-Reality = vless, jp.example.com, 443, username=your-uuid, tls=true, servername=www.apple.com, reality=true, public-key=xxxx, short-id=yyyy, flow=xtls-rprx-vision, client-fingerprint=chrome

[Proxy Group]
手动选择 = select, JP-Reality, DIRECT

[Rule]
DOMAIN-SUFFIX,openai.com,手动选择
GEOIP,CN,DIRECT
FINAL,手动选择

[URL Rewrite]
^https://api.example.com/v1/user -&gt; local://modified-user.json
</code></pre>

<p>
  可以看到，Surge 配置使用的是 INI 风格的分段格式，而不是 YAML。不过，核心的分流逻辑是互通的。很多社区工具支持 <strong>Surge ↔ Clash 配置互转</strong>，因此你在 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
  上调试好的规则，完全可以转换后导入 Surge 使用。
</p>

<blockquote>
  <p>
    想深入了解配置细节？请参考 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    中关于规则语法的通用讲解，这些知识在 Surge 中同样适用。
  </p>
</blockquote>

<hr>

<h2>8. Surge 与本 Wiki 中其他客户端的协同</h2>

<p>
  Surge 虽然是封闭商业软件，但它与 Clash 生态并非割裂，反而可以形成强力互补：
</p>

<ul>
  <li>你可以在 iPhone 上用 Surge 作为主力代理，享受其极致性能和抓包能力；同时在 Windows 电脑上使用 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Windows">Clash for Windows</a> 
    或 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a>，通过同一份机场订阅保持节点同步。</li>
  <li>在 macOS 上，你可以用 Surge 的网关功能为局域网内的其他设备提供代理，而这些设备本身可能运行着 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Android">Clash for Android</a> 
    或 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/v2rayN">v2rayN</a>，从而让非 Apple 设备也享受到 Surge 级别的网络调度。</li>
  <li>社区中有大量 Clash 规则集可以直接转换为 Surge 的 Rule-Set，反之亦然。比如 Mihomo Party 中的团队策略组，就可以导出为 Surge 的策略组格式，方便团队中的 iPhone 用户导入。</li>
</ul>

<p>
  这种跨工具、跨平台的配合，正是 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-%E5%8F%91%E5%B1%95%E5%8F%B2">Clash 发展史</a> 
  中所展现的生态繁荣——没有一个工具能包揽一切，但所有工具都可以围绕统一的标准协同工作。
</p>

<hr>

<h2>9. 常见问题与排错</h2>

<h3>9.1 开启 Surge 后部分应用无法联网</h3>
<ul>
  <li>检查规则是否将这些应用误导向了失效节点或 DIRECT。可以在 Surge 的“最近请求”列表中查看被拒绝的请求，并针对性地调整规则。</li>
  <li>确保 MitM 证书已安装并受信任，否则很多 HTTPS 连接会因证书错误而失败。</li>
</ul>

<h3>9.2 iOS 上 Surge 耗电较快</h3>
<ul>
  <li>检查是否开启了“始终在线”（Always-On）。如果不需要全天候代理，关闭该选项可显著提升续航。</li>
  <li>减少不必要的重写模块和 MitM 范围，这些会增加 CPU 负载。</li>
</ul>

<h3>9.3 机场订阅无法更新或节点超时</h3>
<ul>
  <li>在 Surge 的“配置”页面手动下拉更新。</li>
  <li>确认订阅链接在 Safari 中可以正常打开。部分机场会限制 Surge 的 User-Agent，可以在高级设置中自定义 UA。</li>
</ul>

<h3>9.4 如何把 Surge 配置分享给朋友？</h3>
<ul>
  <li>Surge 支持导出 <code>.conf</code> 文件或生成分享链接。但注意，配置文件中包含节点信息和密钥，请谨慎分享。推荐只导出规则和模块部分，节点让朋友自行导入。</li>
</ul>

<hr>

<h2>10. Surge 与同类优质客户端的对比</h2>

<table>
  <tr>
    <th></th>
    <th>Surge</th>
    <th>Clash Verge Rev</th>
    <th>ClashX Pro</th>
  </tr>
  <tr>
    <td>平台</td>
    <td>macOS / iOS</td>
    <td>Win / Mac / Linux</td>
    <td>macOS</td>
  </tr>
  <tr>
    <td>核心</td>
    <td>自研闭源引擎</td>
    <td>mihomo 内核</td>
    <td>Clash.Meta 内核</td>
  </tr>
  <tr>
    <td>抓包与重写</td>
    <td>✅ 内置完整 MitM 与重写器</td>
    <td>❌ 无</td>
    <td>❌ 无（需借助外部工具）</td>
  </tr>
  <tr>
    <td>模块系统</td>
    <td>✅ 社区模块即插即用</td>
    <td>通过混合配置间接支持</td>
    <td>通过配置文件片段支持</td>
  </tr>
  <tr>
    <td>性能</td>
    <td>极高，千兆几乎无损耗</td>
    <td>高</td>
    <td>高</td>
  </tr>
  <tr>
    <td>价格</td>
    <td>付费（买断制）</td>
    <td>免费开源</td>
    <td>免费开源</td>
  </tr>
  <tr>
    <td>适合用户</td>
    <td>追求极致性能、需抓包调试、愿意付费的 Apple 生态用户</td>
    <td>全平台通用、喜欢开源与轻量的用户</td>
    <td>macOS 上需要原生菜单栏与 Meta 协议支持的用户</td>
  </tr>
</table>

<p>
  如果你已经深度使用 Surge，本 Wiki 中的 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
  和 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Mihomo-Party">Mihomo Party</a> 
  可以作为你在其他平台上的完美补充。反之，如果你是 Clash 老用户，但手上有 Mac 或 iPhone，Surge 则值得你为它的性能与调试能力投入一笔预算。
</p>

<hr>

<h2>总结</h2>

<blockquote>
  <p><strong>Surge 是 Apple 平台上无可争议的代理之王。它不只是一款“翻墙工具”，而是集代理、分流、抓包、重写、DNS 管理于一体的网络中枢。它的出现，拉高了整个代理客户端领域的标准，也催生了 Clash 生态中无数客户端在规则和模块化上的追赶。</strong></p>
</blockquote>

<p>入门 Surge 的核心步骤：</p>

<pre>
从 App Store 下载 → 导入机场订阅（或转换 Clash 配置） → 开启“配置模式”并根据需要加载社区模块
</pre>

<p>
  一旦你习惯了 Surge 带来的完全掌控感，再回头看其他工具，你会发现，自己对“代理”二字的理解，已经站在了另一个高度。
</p>

<p align="right">
  <em>—— 想继续探索 Clash 生态？请阅读 <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev 使用指南</a> 或 <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Mihomo-Party">Mihomo Party 使用指南</a>，看看开源世界如何以不同方式诠释同样的理想。</em>
</p>

<hr>

<p align="center" style="color: gray; font-size: 0.9em;">
  本文档由 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows">Clashforwinodws/Clash-for-Winodows</a> 
  社区维护<br>
  页面地址：
  <a href="https://clashforwinodws.github.io/Clash-for-Winodows/">https://clashforwinodws.github.io/Clash-for-Winodows/</a>
</p>