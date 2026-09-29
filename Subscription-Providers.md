<!-- 
  本文为 Subscription Providers 详解 
  仓库地址：https://github.com/Clashforwinodws/Clash-for-Winodows
  GitHub Pages：https://clashforwinodws.github.io/Clash-for-Winodows/
  所有内部链接均指向完整的 Wiki URL
-->
<h1 align="center">Subscription Providers</h1>

<p align="center">
 <img width="3324" height="1958" alt="image" src="https://github.com/user-attachments/assets/3f0aa95d-c65f-408d-ad64-578adf51b210" /><br>
  <em>你每天点击“更新订阅”的那条链接背后，究竟是谁在运转这一切？</em>
</p>

<hr>

<p>
  在 Clash、V2Ray、Sing-Box 的世界里，<strong>订阅</strong>（Subscription）是连接用户与节点的唯一桥梁。而 <strong>Subscription Providers（订阅提供商）</strong>就是这座桥梁的建造者与维护者。他们在后台搭服务器、买线路、写规则、做负载均衡，最终把一切打包成一条链接，交到你手里。很多用户每天都在点击“更新订阅”，却从未想过这条链接背后涉及多少技术和运营细节。本文将从订阅的生成机制、提供商的类型、评估标准、安全边界等角度，把订阅提供商这个角色彻底讲清楚。
</p>

<blockquote>
  <p>
    如果你是第一次接触这些概念，建议先阅读 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/%E4%BB%80%E4%B9%88%E6%98%AF%E6%9C%BA%E5%9C%BA">什么是“机场”？</a> 
    建立基础。理解了机场的定位之后，本文会带你继续深入，看清订阅提供商在整条链路中扮演的具体角色。
  </p>
</blockquote>

<hr>

<h2>1. 订阅提供商到底是什么？</h2>

<p>最直接的定义：</p>

<blockquote>
  <p><strong>Subscription Provider = 生成并维护订阅链接的一方，负责把节点、规则、策略组打包成客户端可识别的格式</strong></p>
</blockquote>

<p>
  很多新手会把“机场”和“订阅提供商”混为一谈，但严格来说，两者侧重不同。机场强调的是<strong>服务</strong>——它拥有服务器、提供代理能力、按流量或时长收费。而订阅提供商强调的是<strong>交付</strong>——它负责把机场的节点信息转换并组织成一条可被 Clash、V2Ray、Sing-Box 等客户端解析的订阅链接。
</p>

<p>
  在大多数情况下，这两者是同一个主体：机场自己就充当了订阅提供商。但也存在一些独立角色——比如只做订阅转换的中间服务、只负责托管规则集的开源项目、以及只提供订阅模板的社区贡献者。这些不同角色共同构成了完整的订阅生态。
</p>

<p>一个典型的订阅生成流程：</p>

<pre>
机场后台数据库
      ↓
节点信息（IP、端口、协议、密钥）
      ↓
订阅生成引擎（选择模板、注入规则、格式化）
      ↓
输出为 Clash YAML / V2Ray Base64 / Surge 配置
      ↓
托管在 HTTPS 链接上，附带 token 鉴权
      ↓
用户在客户端中导入这条链接
</pre>

<hr>

<h2>2. 订阅提供商的核心职责</h2>

<p>一个合格的订阅提供商，远不只是“把节点列出来”这么简单。它需要在以下方面持续工作：</p>

<h3>2.1 节点组织与分组</h3>

<p>
  同一个机场可能有上百个节点，分布在不同的国家和地区，使用不同的协议。订阅提供商需要将这些节点合理地分组，例如按地区（香港、日本、美国）、按用途（流媒体、AI、游戏）、按协议类型（SS、VMess、Hysteria2），并生成对应的策略组。这些策略组最终会出现在你客户端的“代理”页面上，方便你切换。
</p>

<h3>2.2 规则注入与模板选择</h3>

<p>
  订阅提供商通常会在订阅中内置一套分流规则。这些规则决定了哪些域名走代理、哪些直连、哪些被拒绝。不同的提供商有不同的模板风格：有的极简，只区分国内和国外；有的精细，会为 Netflix、OpenAI、Telegram 等分别指定策略组。你在 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
  或 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Windows">Clash for Windows</a> 
  中导入订阅后看到的规则，就是提供商模板的产物。
</p>

<h3>2.3 订阅鉴权与安全</h3>

<p>
  订阅链接不是随便谁都能访问的。它通常包含一个 <code>token</code> 参数，用于识别用户身份。提供商需要保证：
</p>
<ul>
  <li>token 足够复杂，防止被暴力枚举。</li>
  <li>链接不泄露到公开渠道，避免被盗用。</li>
  <li>必要时可以重置 token，让旧的链接失效。</li>
  <li>订阅接口支持 HTTPS，防止中间人窃听。</li>
</ul>

<h3>2.4 自动更新与缓存策略</h3>

<p>
  当机场增加、删除或更换节点时，订阅内容也需要同步更新。提供商通常会设置一套缓存机制：在客户端请求订阅时，如果缓存没过期，就直接返回缓存内容；如果过期或用户强制刷新，则重新生成。这与你在客户端中看到的“订阅缓存”行为直接相关，详情可以参考 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/How-Subscription-Cache-Works">订阅缓存是如何工作的？</a>。
</p>

<h3>2.5 多格式兼容</h3>

<p>
  不同的客户端支持的订阅格式不同。一家成熟的订阅提供商通常会根据请求中的 <code>flag</code> 或 <code>target</code> 参数，动态输出不同格式：
</p>

<table>
  <tr>
    <th>参数</th>
    <th>输出格式</th>
    <th>适用客户端</th>
  </tr>
  <tr>
    <td><code>flag=clash</code></td>
    <td>Clash YAML</td>
    <td>
      <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a>、
      <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Meta-for-Android">Clash Meta for Android</a>
    </td>
  </tr>
  <tr>
    <td><code>flag=meta</code></td>
    <td>Clash.Meta YAML（含新协议）</td>
    <td>
      <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash</a>、
      <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Mihomo-Party">Mihomo Party</a>
    </td>
  </tr>
  <tr>
    <td><code>target=v2ray</code></td>
    <td>V2Ray Base64 订阅</td>
    <td>
      <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/v2rayN">v2rayN</a>、
      <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/v2rayNG">v2rayNG</a>
    </td>
  </tr>
  <tr>
    <td><code>target=surge</code></td>
    <td>Surge 配置</td>
    <td>
      <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Surge">Surge</a>、
      <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Surfboard">Surfboard</a>
    </td>
  </tr>
  <tr>
    <td><code>target=singbox</code></td>
    <td>Sing-Box JSON</td>
    <td>
      <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Sing-Box">Sing-Box</a>、
      <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Hiddify-Next">Hiddify Next</a>
    </td>
  </tr>
</table>

<p>
  这就是为什么你在不同客户端导入同一条订阅链接时，可能会得到格式不同但节点相同的结果——提供商在后台根据你的客户端类型做了自动适配。
</p>

<hr>

<h2>3. 订阅提供商的常见类型</h2>

<p>根据运营模式和服务范围，订阅提供商大致可以分为以下几类：</p>

<h3>3.1 自营型机场</h3>

<p>
  这是最常见的形式。机场自己购买服务器、搭建节点、维护线路，同时自己生成订阅。用户直接向机场付费，获得订阅链接。这种模式下，服务质量完全取决于机场的运营能力，用户与提供商的关系最直接。
</p>

<h3>3.2 聚合型订阅服务</h3>

<p>
  这类提供商本身不拥有节点，而是从多个机场采购或收集节点，再打包成一个统一的订阅。它们的优势是节点数量多、来源广；劣势是稳定性难以保证，因为节点质量参差不齐，且可能随时失效。对于新手来说，这类服务风险较高。
</p>

<h3>3.3 订阅转换服务</h3>

<p>
  这是一种纯粹的技术工具。它接收你提供的原始订阅链接，将其转换为另一种格式后返回。例如，把一个 V2Ray 订阅转换成 Clash YAML，或者给一个不含规则的订阅注入一套完整的规则集。这类服务本身不存储节点，但会处理你的订阅内容，因此选择时需要注意隐私问题。
</p>

<h3>3.4 规则集与配置模板托管</h3>

<p>
  这类提供商不涉及节点，只提供规则集（Rule Set）或完整配置模板。例如，社区中广泛使用的 GeoSite 规则集、广告拦截规则集、以及各种“懒人配置”模板。你在 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX-Pro">ClashX Pro</a> 
  或 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Party">Clash Party</a> 
  中引用的远程规则，往往就来自这类托管服务。
</p>

<h3>3.5 自建订阅</h3>

<p>
  严格来说，使用 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Sing-Box">Sing-Box</a> 
  或 Xray 自建节点的用户，也可以通过脚本生成自己的订阅链接。这种情况下，用户自己就是订阅提供商。虽然维护成本高，但完全掌控节点信息和隐私。
</p>

<hr>

<h2>4. 如何评估一个订阅提供商？</h2>

<p>面对市面上众多的选择，以下几个维度可以帮助你做出判断：</p>

<h3>4.1 节点质量与线路稳定性</h3>

<p>
  不要只看节点数量。一个拥有 200 个节点的提供商，如果其中 150 个长期超时，实际价值远不如一个只有 20 个高质量节点的提供商。评估时可以关注：
</p>
<ul>
  <li>节点延迟是否稳定，是否有大量节点显示超时。</li>
  <li>高峰期（晚 8-11 点）是否频繁断流。</li>
  <li>是否提供 IPLC/IEPL 专线，这类线路通常更稳定。</li>
</ul>

<h3>4.2 订阅更新频率</h3>

<p>
  好的提供商会定期更新节点，替换失效的服务器，调整分组。你可以在客户端中观察订阅的更新时间，如果长期不变，可能意味着提供商缺乏维护。
</p>

<h3>4.3 规则模板的合理性</h3>

<p>
  订阅中内置的规则直接影响你的使用体验。一个合理的规则模板应该：
</p>
<ul>
  <li>让国内网站直连，避免无谓的代理消耗。</li>
  <li>为流媒体、AI 服务等指定合适的策略组。</li>
  <li>不包含过于激进或明显错误的规则。</li>
  <li>允许用户通过自定义规则覆盖。</li>
</ul>

<p>
  如果你对规则有更高要求，可以在导入订阅后，在 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
  中自行修改或叠加规则。具体的规则语法请参考 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a>。
</p>

<h3>4.4 隐私与安全政策</h3>

<p>
  订阅提供商能够看到你的订阅请求，理论上也能记录你的访问 IP 和时间。选择提供商时，应关注：
</p>
<ul>
  <li>订阅链接是否强制使用 HTTPS。</li>
  <li>是否提供 token 重置功能。</li>
  <li>是否有明确的隐私政策说明数据收集范围。</li>
  <li>是否支持匿名支付方式。</li>
</ul>

<h3>4.5 客户支持与公告渠道</h3>

<p>
  稳定的提供商通常会有 Telegram 群组、公告频道或工单系统。当节点出现问题时，你能及时获得通知和补偿方案。如果一个提供商完全没有公开的联系方式，风险会比较高。
</p>

<hr>

<h2>5. 订阅提供商与客户端的协作关系</h2>

<p>
  订阅提供商和客户端之间是一种“约定接口”的关系。提供商按照 Clash 或 V2Ray 的标准格式生成订阅，客户端按照同样的标准解析。只要双方都遵守标准，任意组合都可以正常工作。
</p>

<p>这意味着：</p>
<ul>
  <li>同一份订阅可以导入 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Meta-for-Android">Clash Meta for Android</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash</a> 
    等多个客户端。</li>
  <li>更换客户端不需要更换提供商，反之亦然。</li>
  <li>你可以在电脑上用 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Mi">Clash Mi</a> 
    日常使用，在手机上用 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/karing">karing</a>，两者共享同一条订阅。</li>
  <li>如果你使用 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Sing-Box">Sing-Box</a> 
    作为核心，可以通过订阅转换服务把 Clash 订阅转为 Sing-Box 格式。</li>
</ul>

<p>
  正是这种标准化的接口，让整个 Clash 生态能够繁荣发展。你在本 Wiki 中看到的每一款客户端，都可以和任意一家遵守标准的提供商配合使用。这也是 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-%E5%8F%91%E5%B1%95%E5%8F%B2">Clash 发展史</a> 
  中反复强调的“配置自由”的根基。
</p>

<hr>

<h2>6. 订阅链接的构成与安全</h2>

<p>一条典型的订阅链接长这样：</p>

<pre><code>https://provider.example.com/api/v1/client/subscribe?token=a1b2c3d4e5f6&flag=clash
</code></pre>

<p>它由几个部分组成：</p>

<table>
  <tr>
    <th>部分</th>
    <th>作用</th>
  </tr>
  <tr>
    <td><code>https://provider.example.com</code></td>
    <td>提供商的订阅服务器地址</td>
  </tr>
  <tr>
    <td><code>/api/v1/client/subscribe</code></td>
    <td>订阅接口路径</td>
  </tr>
  <tr>
    <td><code>token=a1b2c3d4e5f6</code></td>
    <td>你的身份凭证，独一无二</td>
  </tr>
  <tr>
    <td><code>flag=clash</code></td>
    <td>请求的格式类型</td>
  </tr>
</table>

<p>
  其中 <code>token</code> 是最关键的部分。它相当于你的账号密码，一旦泄露，任何人都可以用你的订阅、消耗你的流量。因此：
</p>
<ul>
  <li>不要将订阅链接发到公开群组或论坛。</li>
  <li>不要截图订阅链接分享到社交媒体。</li>
  <li>如果怀疑 token 泄露，立即在提供商后台重置。</li>
  <li>部分提供商支持为不同设备生成不同的 token，便于管理和撤销。</li>
</ul>

<blockquote>
  <p>
    关于订阅缓存与 token 的更多细节，可以阅读 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/How-Subscription-Cache-Works">订阅缓存是如何工作的？</a>。
  </p>
</blockquote>

<hr>

<h2>7. 从提供商到客户端：完整链路回顾</h2>

<p>把本文的所有环节串起来，你就得到了一个完整的订阅生命周期：</p>

<pre>
提供商购买服务器、搭建节点
      ↓
节点信息录入后台数据库
      ↓
订阅生成引擎按模板打包为 Clash YAML
      ↓
托管在 HTTPS 接口上，附带用户 token
      ↓
用户在 Clash Verge Rev 中粘贴链接
      ↓
客户端发起请求，提供商验证 token 并返回订阅
      ↓
客户端解析节点与规则，缓存到本地
      ↓
用户点击连接，流量经节点发出
      ↓
节点变更时，提供商更新订阅，客户端定时拉取
</pre>

<p>
  这条链路上的每一环都可能出问题：服务器故障、token 过期、订阅格式变更、客户端缓存不更新……当你在 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Windows">Clash for Windows</a> 
  或 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX-Pro">ClashX Pro</a> 
  中遇到订阅相关报错时，回到这张图，逐个环节排查，往往能快速定位问题。
</p>

<hr>

<h2>8. 获取本 Wiki 涉及的客户端</h2>

<p>
  本文提到的所有客户端——Clash Verge Rev、Clash Meta for Android、FlClash、karing、Sing-Box、v2rayN、v2rayNG 等——都可以在我们的官方发布页找到最新版本：
</p>

<p align="center">
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/releases" target="_blank">
    <strong>📦 Clashforwinodws 官方 Releases 页面</strong>
  </a>
</p>

<p style="text-align: center; color: gray;">
  ▲ 该页面汇总了本 Wiki 涉及的多款客户端安装包。选择一个适合你系统的客户端，再配合任意一家订阅提供商的标准订阅链接，即可开始使用。
</p>

<hr>

<h2>9. 常见问题速答</h2>

<h3>9.1 我可以同时使用多个订阅提供商吗？</h3>
<p>
  可以。大多数客户端支持添加多个订阅链接，例如 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
  的订阅管理页面可以同时保存多份配置。你可以在策略组中混合使用不同提供商的节点。
</p>

<h3>9.2 提供商会看到我的浏览记录吗？</h3>
<p>
  提供商能够看到你的网络流量经过了它的服务器，理论上具备记录能力。选择信誉良好、隐私政策明确的提供商可以降低风险。对于极度敏感的操作，建议使用自建节点。
</p>

<h3>9.3 订阅链接会过期吗？</h3>
<p>
  大多数提供商的订阅链接在你账号有效期内长期有效。但当你重置 token、更换套餐或账号到期时，旧链接可能失效。部分提供商会为订阅链接设置额外的有效期。
</p>

<h3>9.4 为什么不同客户端解析同一订阅得到的节点数量不同？</h3>
<p>
  这通常是因为订阅中包含了一些客户端不支持的协议（例如旧版 Clash 不支持 VLESS Reality）。提供商可能针对不同 <code>flag</code> 参数返回不同内容，或者客户端在解析时过滤掉了不支持的节点。使用 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Meta-for-Android">Clash Meta for Android</a> 
  或 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash</a> 
  这类支持 Meta 全协议的客户端，可以获得最完整的节点列表。
</p>

<h3>9.5 订阅转换服务安全吗？</h3>
<p>
  取决于服务方的实现。转换服务会接触到你订阅中的节点信息，包括服务器地址和密钥。建议优先选择开源、可自建的转换工具，或者使用客户端内置的转换能力（如 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Hiddify-Next">Hiddify Next</a> 
  的多核心自动适配）。
</p>

<hr>

<h2>总结</h2>

<blockquote>
  <p><strong>Subscription Providers 是整个代理生态的幕后基建者。它们把服务器、协议、规则、策略组打包成一条链接，让用户只需一次粘贴就能获得完整的网络能力。理解提供商的工作原理，不仅能帮你选出更靠谱的服务，还能在订阅出问题时快速定位故障环节——从 token 失效到格式不兼容，从缓存过期到节点下线，你都能心中有数。</strong></p>
</blockquote>

<p>三条核心要点：</p>

<pre>
提供商负责“打包”，客户端负责“解析”，标准是双方的共同语言
token 就是你的账号密码，保护好它等于保护好你的流量
节点数量不等于质量，线路稳定和规则合理才是硬指标
</pre>

<p>
  当你掌握了这些，你就不再是那个只会点击“更新订阅”的用户，而是一个能看懂整条链路、能判断服务质量、能在故障时自主排查的进阶玩家。这，就是从新手走向成熟的第一步。
</p>

<p align="right">
  <em>—— 推荐继续阅读：<a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/How-Subscription-Cache-Works">订阅缓存是如何工作的？</a>、<a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a>，从缓存机制和配置语法两个维度继续深入。</em>
</p>

<hr>

<p align="center" style="color: gray; font-size: 0.9em;">
  本文档由 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows">Clashforwinodws/Clash-for-Winodows</a> 
  社区维护<br>
  页面地址：
  <a href="https://clashforwinodws.github.io/Clash-for-Winodows/">https://clashforwinodws.github.io/Clash-for-Winodows/</a>
</p>