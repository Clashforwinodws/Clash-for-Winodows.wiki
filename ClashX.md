<!-- 
  本文为 ClashX 使用指南 
  仓库地址：https://github.com/Clashforwinodws/Clash-for-Winodows
  GitHub Pages：https://clashforwinodws.github.io/Clash-for-Winodows/
  所有内部链接均指向完整的 Wiki URL
-->
<h1 align="center">ClashX 使用指南</h1>

<p align="center">
  <img width="1200" height="630" alt="image" src="https://github.com/user-attachments/assets/5a8513bb-a932-4088-af0d-3cf964888a01" /><br>
  <em>macOS 上的原生级代理伴侣，让苹果生态优雅地连接世界</em>
</p>

<hr>

<p>
  <strong>ClashX</strong> 是 macOS 平台上历史最悠久、用户基数最大的 Clash 图形客户端之一。它把 Clash 核心的规则引擎深度嵌入到 macOS 的菜单栏中，以一个不起眼的小图标安静运行，却能为你的 Mac 提供全功能、可定制的智能分流。无论你是在 Safari 中浏览网页，还是在终端里运行 <code>git clone</code>，ClashX 都能根据你设定的规则，自动选择最优的机场节点。
</p>

<blockquote>
  <p>
    如果你是第一次接触代理工具，建议先阅读 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/%E4%BB%80%E4%B9%88%E6%98%AF%E6%9C%BA%E5%9C%BA">什么是“机场”？</a> 
    打好基础。搞清楚机场和客户端的分工之后，ClashX 就是你 Mac 菜单栏上那枚<strong>静默的导航罗盘</strong>。
  </p>
</blockquote>

<hr>

<h2>1. ClashX 是什么？</h2>

<p>简单定义：</p>

<blockquote>
  <p><strong>ClashX = Clash 内核 + macOS 原生菜单栏应用</strong></p>
</blockquote>

<p>
  与其他平台的 Clash 客户端不同，ClashX 几乎完全融入 macOS 的设计语言。它没有独立的窗口控制台，所有操作都通过菜单栏图标的下拉菜单完成。它本身依然是代理的“调度员”，不提供任何节点，你需要导入<strong>机场订阅链接</strong>或手动添加服务器信息，才能让分流规则运转起来。
</p>

<p>它的运行流程清晰直接：</p>

<pre>
机场订阅 / 手动节点
      ↓
导入 ClashX
      ↓
Clash 内核解析配置
      ↓
规则引擎匹配流量
      ↓
数据从目标节点进出
      ↓
互联网
</pre>

<hr>

<h2>2. 为什么选择 ClashX？</h2>

<p>在 macOS 上，代理客户端的选择相对集中，ClashX 凭借以下特质赢得了 Mac 用户的长期信赖：</p>

<h3>2.1 原生菜单栏体验</h3>

<p>
  ClashX 没有复杂的窗口界面，它安静地驻留在右上角菜单栏。点击图标即可切换节点、更改代理模式、管理配置，所有操作不超过两次点击。对于追求“用完即走”、不喜欢桌面铺满窗口的 macOS 用户来说，这种交互方式恰到好处。
</p>

<h3>2.2 完整的规则引擎</h3>

<p>
  尽管界面极简，ClashX 的规则能力丝毫没有打折。你可以在配置文件中编写复杂的域名匹配、IP 归属地判断、进程名分流规则，让每个应用都走最合适的路线。它也支持从机场订阅中自动加载规则集，让你不用手写一行代码。
</p>

<h3>2.3 广泛的协议兼容</h3>

<p>ClashX 默认使用 Clash Premium 内核，支持：</p>
<ul>
  <li>Shadowsocks (SS)</li>
  <li>VMess</li>
  <li>Trojan</li>
  <li>Snell（Surge 专用协议，部分版本支持）</li>
</ul>

<p>
  对于需要 VLESS、Hysteria2 等新协议的用户，ClashX 也可以通过替换为 Clash.Meta 内核来扩展支持，这一点与 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge">Clash Verge</a> 
  等客户端相似。
</p>

<h3>2.4 增强模式与菜单栏快捷操作</h3>

<p>
  ClashX 提供了“增强模式”（Enhanced Mode），可以在系统代理的基础上进一步接管部分不走系统代理的流量。菜单栏中的“设置为系统代理”“复制当前配置”等快捷选项，也让日常操作极其高效。
</p>

<h3>2.5 开源与 Apple Silicon 原生支持</h3>

<p>
  ClashX 是开源项目，社区持续提供更新，并较早适配了 Apple Silicon（M1/M2/M3 系列），在 ARM 架构的 Mac 上运行流畅，资源消耗低。
</p>

<hr>

<h2>3. 下载与安装</h2>

<p>ClashX 专为 macOS 设计，安装方式与常规 Mac 应用一致：</p>

<ul>
  <li><strong>GitHub 官方 Releases 页面</strong>（推荐）</li>
  <li>部分机场提供的定制版（带内置规则，注意安全性）</li>
  <li>Homebrew 安装：<code>brew install --cask clashx</code></li>
</ul>

<p>安装步骤：</p>

<ol>
  <li>下载 <code>.dmg</code> 文件，打开后将 ClashX 图标拖入「应用程序」文件夹。</li>
  <li>首次启动时，macOS 会弹出安全提示，前往「系统设置 - 隐私与安全性」中点击「仍要打开」。</li>
  <li>启动后，菜单栏右上角会出现 ClashX 的猫咪图标，点击即可展开菜单。</li>
</ol>

<p align="center">
<img width="1200" height="757" alt="image" src="https://github.com/user-attachments/assets/848d8ec1-8fab-4cb5-b6b0-1ddc609666b5" /><br>
  <em>▲ 菜单栏上的这个小猫，就是你管理代理的入口</em>
</p>

<hr>

<h2>4. 导入机场订阅</h2>

<p>机场提供的订阅链接依旧是核心，它通常是一个这样的 URL：</p>

<pre><code>https://your-airport.com/link/xxxxx?clash=1</code></pre>

<p>在 ClashX 中导入订阅非常简单：</p>

<ol>
  <li>点击菜单栏的 ClashX 图标。</li>
  <li>选择 <strong>配置 → 托管配置 → 管理</strong>。</li>
  <li>在弹出窗口中点击“添加”，粘贴订阅链接，填写名称（如“我的机场”）。</li>
  <li>点击确定，ClashX 会自动下载并解析节点，完成后将该配置设置为当前使用。</li>
</ol>

<p align="center">
<img width="1200" height="757" alt="image" src="https://github.com/user-attachments/assets/725c4b11-4e99-4508-81a9-b3795a6ba9ab" /><br>
  <em>▲ 托管配置支持设置自动更新间隔，省去手动刷新</em>
</p>

<blockquote>
  <p>
    如果导入失败，可以参照 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    中关于订阅链接排错的内容，里面涵盖了常见的 User-Agent 限制和格式问题。
  </p>
</blockquote>

<hr>

<h2>5. 界面与核心功能</h2>

<p>ClashX 将全部功能浓缩在菜单栏的这个小图标中，我们将逐一梳理它的每一个菜单项：</p>

<h3>5.1 出站模式（代理模式）</h3>

<p>ClashX 的三种模式以菜单项形式呈现：</p>
<ul>
  <li><strong>规则判断（Rule）</strong>：日常使用，按配置文件分流。</li>
  <li><strong>全局连接（Global）</strong>：所有流量走代理。</li>
  <li><strong>直接连接（Direct）</strong>：关闭代理，所有流量直连。</li>
</ul>

<h3>5.2 策略组与节点切换</h3>

<p>在菜单的 <strong>策略组</strong> 区域，会列出配置文件中定义的所有策略组。将鼠标悬停在某个策略组上，会展开该组下的所有节点，点击即可切换。整个过程无需打开任何窗口，极简高效。</p>

<p align="center">
<img width="1200" height="757" alt="image" src="https://github.com/user-attachments/assets/85b4e8b1-4205-4cbc-b118-c8b924cf76ca" /><br>
  <em>▲ 所有节点和策略组都可以在菜单中直接切换</em>
</p>

<h3>5.3 设置为系统代理</h3>

<p>这是 ClashX 的主开关。勾选后，系统网络设置中的 HTTP/HTTPS/SOCKS 代理会被自动配置，浏览器和大部分应用即会通过 ClashX 访问网络。取消勾选则恢复直连。</p>

<h3>5.4 增强模式</h3>

<p>部分应用（如终端工具、部分 Electron 应用）可能会绕过系统代理。开启“增强模式”后，ClashX 会尝试接管更多流量，让这些应用也纳入规则管理。</p>

<h3>5.5 配置管理</h3>

<p>你可以在 <strong>配置</strong> 菜单中快速切换不同的配置文件，或打开当前配置的所在目录，用文本编辑器直接修改 YAML。ClashX 会在检测到文件变动后自动重载。</p>

<h3>5.6 日志与连接</h3>

<p>在菜单中点击 <strong>日志</strong> 或 <strong>连接</strong>，会分别打开实时日志窗口和活跃连接面板，方便排查网络问题。</p>

<hr>

<h2>6. 代理模式详解</h2>

<p>ClashX 的三种出站模式与整个 Clash 生态保持统一：</p>

<table>
  <tr>
    <th>模式</th>
    <th>行为</th>
    <th>适用场景</th>
  </tr>
  <tr>
    <td>规则判断</td>
    <td>严格按配置文件规则分流</td>
    <td>日常使用，推荐</td>
  </tr>
  <tr>
    <td>全局连接</td>
    <td>所有流量走代理</td>
    <td>测试节点、需要全局境外 IP</td>
  </tr>
  <tr>
    <td>直接连接</td>
    <td>所有流量直连</td>
    <td>临时关闭代理、内网环境</td>
  </tr>
</table>

<p>对于绝大多数 Mac 用户，保持 <strong>规则判断</strong> 模式是平衡速度与可访问性的最佳选择。你可以继续在 App Store 下载应用、用 iCloud 同步文件，同时让浏览器和特定开发工具走代理，一切自动完成。</p>

<hr>

<h2>7. 配置文件：一切规则的源头</h2>

<p>
  ClashX 的配置文件与其他 Clash 客户端完全兼容。你可以从 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Windows">Clash for Windows</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
  等客户端中导出配置，直接给 ClashX 使用。
</p>

<p>一个精简的配置示例：</p>

<pre><code class="language-yaml">port: 7890
socks-port: 7891
mode: Rule
log-level: info

proxies:
  - name: "美国 01"
    type: vmess
    server: us1.example.com
    port: 443
    uuid: your-uuid
    alterId: 0
    cipher: auto

proxy-groups:
  - name: "手动选择"
    type: select
    proxies:
      - "美国 01"
      - "香港 02"

rules:
  - DOMAIN-SUFFIX,openai.com,手动选择
  - GEOIP,CN,DIRECT
  - MATCH,手动选择
</code></pre>

<p>你可以直接在 Finder 中找到配置文件，用 VS Code 或 TextEdit 编辑。修改保存后 ClashX 会自动重载，无需重启。进阶用户可以通过手写配置实现：</p>
<ul>
  <li>为 Apple 服务（iCloud、App Store）设置直连规则，避免代理干扰。</li>
  <li>为开发者工具（GitHub、Homebrew、npm）单独指定高速节点。</li>
  <li>利用 <code>DOMAIN-KEYWORD</code> 或 <code>GEOSITE</code> 批量匹配流媒体。</li>
</ul>

<blockquote>
  <p>
    如果你想深入学习配置语法，可以阅读 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    中的完整配置详解。
  </p>
</blockquote>

<hr>

<h2>8. ClashX 与其他客户端的协同</h2>

<p>ClashX 虽然专为 macOS 打造，但它与整个 Clash 生态保持着良好的配置互通：</p>

<ul>
  <li>
    桌面端：
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Windows">Clash for Windows</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX-Pro">ClashX Pro</a>
  </li>
  <li>
    移动端：
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Android">Clash for Android</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Meta-for-Android">Clash Meta for Android</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash</a>
  </li>
  <li>
    其他：
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge">Clash Verge</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Nyanpasu">Clash Nyanpasu</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Party">Clash Party</a>
  </li>
</ul>

<p>
  如果你同时使用 Mac 和 Windows，可以在 ClashX 中调好的配置文件复制到 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
  或 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Windows">Clash for Windows</a> 
  中使用。这种跨平台的配置通用性，是 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-%E5%8F%91%E5%B1%95%E5%8F%B2">Clash 发展史</a> 
  赋予每一个用户的自由。
</p>

<hr>

<h2>9. 常见问题与排错</h2>

<h3>9.1 勾选“设置为系统代理”后浏览器仍然不能访问外网</h3>
<ul>
  <li>确认菜单栏的策略组中已选择有效节点，且该节点延迟正常。</li>
  <li>尝试切换到 <strong>全局连接</strong> 模式，如果能上网说明规则配置有误，需检查 YAML 文件中的规则部分。</li>
  <li>检查 macOS 的「网络 → 高级 → 代理」设置，确保没有被其他软件覆盖。</li>
</ul>

<h3>9.2 终端中 <code>git clone</code> 或 <code>brew install</code> 不走代理</h3>
<ul>
  <li>终端应用默认不会遵循系统代理。开启 ClashX 的 <strong>增强模式</strong> 可尝试解决。</li>
  <li>或者在终端中手动设置环境变量：<code>export https_proxy=http://127.0.0.1:7890</code>。</li>
</ul>

<h3>9.3 订阅更新后节点没有变化</h3>
<ul>
  <li>检查机场订阅链接是否仍有效，在浏览器中打开测试。</li>
  <li>在 ClashX 菜单中手动选择 <strong>配置 → 托管配置 → 更新</strong> 强制刷新。</li>
</ul>

<h3>9.4 App Store 或 iCloud 无法连接</h3>
<ul>
  <li>苹果服务对网络环境比较敏感，建议在规则中添加 <code>DOMAIN-SUFFIX,apple.com,DIRECT</code> 和 <code>DOMAIN-SUFFIX,icloud.com,DIRECT</code> 让它们直连。</li>
</ul>

<hr>

<h2>10. ClashX 与 ClashX Pro 的对比</h2>

<p>
  <strong>ClashX Pro</strong> 是 ClashX 的增强版本，在保留菜单栏交互的同时，额外提供了更多高级功能。两者在界面上几乎一致，但内核和特性有区别：
</p>

<table>
  <tr>
    <th></th>
    <th>ClashX</th>
    <th>ClashX Pro</th>
  </tr>
  <tr>
    <td>默认内核</td>
    <td>Clash Premium</td>
    <td>Clash.Meta（增强模式 + 更多协议）</td>
  </tr>
  <tr>
    <td>VLESS / Hysteria2</td>
    <td>需手动替换内核</td>
    <td>原生支持</td>
  </tr>
  <tr>
    <td>TUN 模式</td>
    <td>增强模式（有限接管）</td>
    <td>完整的 TUN 虚拟网卡接管</td>
  </tr>
  <tr>
    <td>可视化面板</td>
    <td>无</td>
    <td>内置连接仪表板</td>
  </tr>
  <tr>
    <td>适用人群</td>
    <td>传统协议用户、追求极致轻量</td>
    <td>需要新协议、全系统接管的高级用户</td>
  </tr>
</table>

<p>
  如果你对增强模式和 TUN 有需求，或者机场提供了 VLESS/Hysteria2 节点，建议直接使用 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX-Pro">ClashX Pro</a>。它保持了 ClashX 的菜单栏习惯，同时将内核升级到了更强大的 Clash.Meta，免去手动替换的麻烦。
</p>

<hr>

<h2>总结</h2>

<blockquote>
  <p><strong>ClashX 是 macOS 上最经典的 Clash 客户端，以菜单栏的极简交互包裹着完整的规则引擎，让 Mac 用户可以优雅地管理代理流量。对于追求原生体验和基础协议的用户，它依然是一个可靠的选择。</strong></p>
</blockquote>

<p>入门操作只需三步：</p>

<pre>
下载安装 → 导入机场订阅 → 勾选“设置为系统代理”（规则判断模式）
</pre>

<p>
  完成这些后，ClashX 就会像 macOS 自带功能一样默默运行。如果你想深入掌握配置语法，或者尝试新协议，本 Wiki 中还有更多客户端指南等你探索。
</p>

<p align="right">
  <em>—— 下一篇推荐：<a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX-Pro">ClashX Pro 使用指南</a>，看 Pro 版本如何用更强劲的内核和完整的 TUN 模式，为 macOS 带来更彻底的代理体验。</em>
</p>

<hr>

<p align="center" style="color: gray; font-size: 0.9em;">
  本文档由 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows">Clashforwinodws/Clash-for-Winodows</a> 
  社区维护<br>
  页面地址：
  <a href="https://clashforwinodws.github.io/Clash-for-Winodows/">https://clashforwinodws.github.io/Clash-for-Winodows/</a>
</p>