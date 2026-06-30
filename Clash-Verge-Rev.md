<!-- 
  本文为 Clash Verge Rev 使用指南 
  仓库地址：https://github.com/Clashforwinodws/Clash-for-Winodows
  GitHub Pages：https://clashforwinodws.github.io/Clash-for-Winodows/
  所有内部链接均指向完整的 Wiki URL
-->
<h1 align="center">Clash Verge Rev 使用指南</h1>

<p align="center">
<img width="1024" height="576" alt="image" src="https://github.com/user-attachments/assets/65214c3c-53f3-4b9e-a1af-e8d2fc115b64" /><br>
  <em>轻量、现代、强大——下一代 Clash 桌面客户端的标杆</em>
</p>

<hr>

<p>
  <strong>Clash Verge Rev</strong>（以下简称 CVR）是 Clash Verge 的社区复兴版本，基于 Tauri 框架构建，默认搭载 <strong>Clash.Meta 内核</strong>。它继承了原版 Clash Verge 的简洁基因，同时在性能、协议支持、配置管理上进行了全面革新。如果你正在 Windows、macOS 或 Linux 上寻找一个内存占用小、启动快、又能无缝对接最新代理协议的客户端，CVR 就是那个绕不开的选择。
</p>

<blockquote>
  <p>
    如果你是代理新手，建议先阅读 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/%E4%BB%80%E4%B9%88%E6%98%AF%E6%9C%BA%E5%9C%BA">什么是“机场”？</a> 
    搞懂基础概念。一旦理解了机场与客户端的协作关系，Clash Verge Rev 就是你桌面上的<strong>航空管制塔台</strong>——所有航线、所有航班，一目了然。
  </p>
</blockquote>

<hr>

<h2>1. Clash Verge Rev 是什么？</h2>

<p>最精炼的定义：</p>

<blockquote>
  <p><strong>Clash Verge Rev = Tauri 轻量壳 + Clash.Meta 高性能内核 + 现代化配置面板</strong></p>
</blockquote>

<p>
  它由社区在 Clash Verge 项目的基础上继续维护和迭代而来，解决了原版长期不更新的问题，并引入了一系列关键升级。CVR 本身不提供任何代理节点，它的全部能量都来自于你导入的<strong>机场订阅</strong>和<strong>规则配置</strong>。一旦完成导入，它就会成为你桌面上那个安静的、从不失误的网络调度员。
</p>

<p>它的核心工作流程如下：</p>

<pre>
机场订阅/手动节点
      ↓
导入 Clash Verge Rev
      ↓
Clash.Meta 内核解析配置
      ↓
规则引擎按需分流
      ↓
流量从最优节点发出
      ↓
目标服务器
</pre>

<hr>

<h2>2. 为什么选择 Clash Verge Rev？</h2>

<p>市面上的 Clash 桌面客户端不止一个，但 CVR 在多个维度上建立了自己的优势：</p>

<h3>2.1 极致轻量，资源友好</h3>

<p>
  与使用 Electron 框架的 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Windows">Clash for Windows</a> 
  不同，CVR 基于 <strong>Tauri</strong> 构建，这意味着它的安装包更小、内存占用更低、启动速度更快。对于追求系统整洁、不喜欢后台臃肿进程的用户来说，CVR 几乎不带来额外负担。
</p>

<h3>2.2 原生支持最新协议</h3>

<p>CVR 内置 <strong>Clash.Meta 内核</strong>，开箱即支持：</p>

<ul>
  <li>VLESS + XTLS / Reality</li>
  <li>Hysteria / Hysteria2</li>
  <li>TUIC</li>
  <li>Shadowsocks (SS) 及 2022 加密</li>
  <li>VMess / Trojan</li>
</ul>

<p>这意味着无论是传统机场还是主打新协议的新锐机场，CVR 都能直接接入，无需手动替换内核。</p>

<h3>2.3 可视化配置，告别纯文本恐惧</h3>

<p>
  CVR 提供了强大的<strong>可视化规则编辑界面</strong>，你可以用图形化的方式调整策略组、修改规则、管理节点，而不必直接面对密密麻麻的 YAML 代码。当然，如果你习惯手写配置，它同样内置了支持语法高亮的文本编辑器。
</p>

<h3>2.4 订阅管理更智能</h3>

<p>支持多机场共存、订阅自动更新、节点延迟实时测速，还可以为每个机场单独设置更新间隔和 User-Agent，避免被机场限制拦截。</p>

<h3>2.5 跨平台统一体验</h3>

<p>
  无论你用的是 Windows、macOS 还是 Linux，CVR 提供完全一致的操作界面和功能。配合 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash</a> 
  等移动端客户端，你可以轻松实现桌面端配置向手机端的迁移，达成全平台规则同步。
</p>

<h3>2.6 社区活跃，迭代迅速</h3>

<p>
  CVR 由积极的社区开发者维护，版本更新频率高，对安全问题和新协议的支持跟进极快。如果你是那种希望工具始终保持“最新”的用户，CVR 很难让你失望。
</p>

<hr>

<h2>3. 下载与安装</h2>

<p>CVR 提供 Windows、macOS、Linux 三平台的安装包，均可在 <strong>GitHub Releases</strong> 页面找到：</p>

<ul>
  <li><strong>Windows</strong>：<code>.exe</code> 安装包或便携版 <code>.zip</code></li>
  <li><strong>macOS</strong>：<code>.dmg</code> 文件（Apple Silicon 和 Intel 版本分开）</li>
  <li><strong>Linux</strong>：<code>.AppImage</code>、<code>.deb</code> 或 <code>.rpm</code></li>
</ul>

<p>安装步骤：</p>

<ol>
  <li>从 GitHub Releases 下载对应系统的安装包。</li>
  <li>Windows 下运行安装程序；macOS 下将应用拖入 Applications 文件夹；Linux 下赋予 AppImage 执行权限或使用包管理器安装。</li>
  <li>首次启动时，macOS 需要在「系统设置 - 隐私与安全性」中允许运行，Windows 防火墙需允许网络访问。</li>
</ol>

<p align="center">
<img width="800" height="636" alt="image" src="https://github.com/user-attachments/assets/501008c7-9b73-41af-af01-81efea056fe2" /><br>
  <em>▲ 启动后，一个清爽的深色界面便呈现在你眼前</em>
</p>

<hr>

<h2>4. 导入机场订阅</h2>

<p>机场提供的订阅链接依旧是这一切的起点，常见的格式如下：</p>

<pre><code>https://your-airport.com/sub?token=abc123&flag=clash</code></pre>

<p>在 Clash Verge Rev 中操作：</p>

<ol>
  <li>点击左侧导航栏的 <strong>订阅</strong> 图标。</li>
  <li>在输入框内粘贴订阅链接，可以自定义一个名称（如「主用机场」）。</li>
  <li>点击 <strong>确定</strong>，CVR 会立即从链接拉取最新节点和规则。</li>
  <li>拉取成功后，点击右上角 <strong>更新全部订阅</strong> 可一键刷新所有机场。</li>
</ol>

<p align="center">
<img width="798" height="634" alt="image" src="https://github.com/user-attachments/assets/39fb0390-35ed-4a30-877b-c2f058d17b52" /><br>
  <em>▲ 多机场共存时，每个机场独立管理，互不影响</em>
</p>

<blockquote>
  <p>
    如果导入时遇到 403 或 404 等错误，可以先查看 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    中的订阅排错部分，里面详细解释了常见问题和 User-Agent 设置方法。
  </p>
</blockquote>

<hr>

<h2>5. 界面与核心功能</h2>

<p>CVR 的左侧菜单栏是它的操作中枢，每一项都经过精心设计：</p>

<h3>5.1 总览（Overview）</h3>

<p>系统开关的中心。你可以在这里：</p>

<ul>
  <li>开启/关闭 <strong>系统代理</strong>。</li>
  <li>切换 <strong>TUN 模式</strong>（接管系统级流量）。</li>
  <li>实时查看上传/下载速度、总流量。</li>
  <li>一键切换代理模式：规则、全局、直连。</li>
</ul>

<p align="center">
<img width="880" height="700" alt="image" src="https://github.com/user-attachments/assets/9f3fed10-85b0-4780-8415-6af329dbfd2b" /><br>
  <em>▲ 日常使用只需看这一页即可掌控全局</em>
</p>

<h3>5.2 代理（Proxies）</h3>

<p>展示所有节点及其策略组。策略组的类型被清晰标示：</p>
<ul>
  <li>⚡ <strong>自动测速</strong>：自动选择延迟最低的节点。</li>
  <li>🔗 <strong>手动选择</strong>：你点哪个就用哪个。</li>
  <li>⏬ <strong>故障转移</strong>：节点失联时自动切换备用节点。</li>
</ul>

<p>右键点击策略组或节点可以测速、编辑、复制信息，所有操作直观顺畅。</p>

<h3>5.3 规则（Rules）</h3>

<p>可视化规则编辑器的所在地。你可以按域名、IP、进程名等条件新增规则，并指定目标策略组，所见即所得。修改完成后点击保存，无需重启即可生效。</p>

<h3>5.4 日志（Logs）</h3>

<p>实时显示连接详情，包括 DNS 解析、规则匹配结果、连接是否成功。当你发现某个网站访问异常时，来这里搜索域名就能看到流量被送到了哪里。</p>

<h3>5.5 连接（Connections）</h3>

<p>列出所有当前活跃的网络连接，支持按速度、占用流量排序，也可以手动关闭某个连接。这对于排查“谁在偷偷跑流量”非常有用。</p>

<h3>5.6 设置（Settings）</h3>

<p>内核管理、语言切换、主题（深色/浅色/跟随系统）、开机自启、DNS 配置、以及其他高级选项都集中于此。</p>

<hr>

<h2>6. 代理模式详解</h2>

<p>CVR 继承并标准化了 Clash 的三种经典模式：</p>

<table>
  <tr>
    <th>模式</th>
    <th>行为</th>
    <th>适用场景</th>
  </tr>
  <tr>
    <td>规则（Rule）</td>
    <td>严格按照配置的规则分流，国内 IP/域名直连，国外走代理</td>
    <td>日常使用，推荐</td>
  </tr>
  <tr>
    <td>全局（Global）</td>
    <td>所有流量强行通过代理服务器</td>
    <td>测试节点、全局匿名需求</td>
  </tr>
  <tr>
    <td>直连（Direct）</td>
    <td>所有流量不走代理，直接连接</td>
    <td>临时关闭代理、访问内网资源</td>
  </tr>
</table>

<p>绝大多数情况下，保持 <strong>规则模式</strong> 就能在速度、流量、隐私之间取得完美平衡。CVR 自带的规则模板已经足够应对日常场景，你也可以从社区导入更精细的规则集。</p>

<hr>

<h2>7. 配置文件：专业玩家的玩具箱</h2>

<p>
  CVR 使用的配置文件与 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Windows">Clash for Windows</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash</a> 
  完全兼容，是标准的 YAML 格式。在 CVR 中，你可以通过右键点击订阅配置，选择「编辑」来查看完整内容。
</p>

<p>一个典型的配置结构：</p>

<pre><code class="language-yaml">port: 7890
socks-port: 7891
mode: rule
log-level: info

proxies:
  - name: "新加坡-Hysteria2"
    type: hysteria2
    server: sg.example.com
    port: 443
    password: "your-password"

proxy-groups:
  - name: "流媒体解锁"
    type: select
    proxies:
      - "新加坡-Hysteria2"
      - "美国-VLESS"

rules:
  - GEOSITE,netflix,流媒体解锁
  - GEOSITE,disney,流媒体解锁
  - GEOIP,CN,DIRECT
  - MATCH,自动测速组
</code></pre>

<p>借助 CVR 的图形界面，你完全可以不必手写这些代码；但如果你想实现更复杂的逻辑，比如：</p>
<ul>
  <li>给 Netflix 指定特定解锁节点；</li>
  <li>用 Proxy Provider 动态拉取并自动归类节点；</li>
  <li>设置 WireGuard 出站进行二次转发；</li>
</ul>

<p>
  那么直接编辑配置文件会是最灵活的方式。修改后的配置可以在 CVR 中立即重载，无需重启应用。
</p>

<blockquote>
  <p>
    如果你对 YAML 配置语法不熟悉，建议先阅读 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    中的配置详解，那里有从零开始的语法教学。
  </p>
</blockquote>

<hr>

<h2>8. Clash Verge Rev 与其他客户端的协同</h2>

<p>Clash 生态的一个巨大优势就是配置文件的通用性。你在 CVR 中精心调校的规则和策略组，可以毫无障碍地迁移到其他客户端：</p>

<ul>
  <li>
    桌面端其他选择：
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Windows">Clash for Windows</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX">ClashX</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX-Pro">ClashX Pro</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge">Clash Verge</a>
  </li>
  <li>
    移动端：
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Android">Clash for Android</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Meta-for-Android">Clash Meta for Android</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash</a>
  </li>
  <li>
    特殊用途客户端：
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Nyanpasu">Clash Nyanpasu</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Party">Clash Party</a>
  </li>
</ul>

<p>
  举个例子：你可以在 CVR 里把规则打磨到完美，然后导出配置文件，通过二维码或云盘发送给手机上的 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash</a>，手机端立刻拥有和桌面完全一致的分流体验。整个生态围绕着一套标准运转，让 “一次配置，处处使用” 不再是口号——这也是 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-%E5%8F%91%E5%B1%95%E5%8F%B2">Clash 发展史</a> 
  中最具生命力的设计理念。
</p>

<hr>

<h2>9. 常见问题与排错</h2>

<h3>9.1 开启系统代理后浏览器仍然无法访问外网</h3>
<ul>
  <li>检查 <strong>代理</strong> 页面中是否选中了可用节点，节点延迟是否正常。</li>
  <li>尝试切换到 <strong>全局模式</strong>，如果能上说明规则配置有问题，可以去 <strong>规则</strong> 页面排查。</li>
  <li>确认 Windows 的「代理设置」没有被其他软件（如游戏加速器）篡改。</li>
</ul>

<h3>9.2 部分应用（如 UWP、命令行）不走代理</h3>
<ul>
  <li>这类应用通常会绕过系统代理，需要开启 CVR 的 <strong>TUN 模式</strong> 来强制接管所有流量。</li>
  <li>在 <strong>总览</strong> 页面中开启 TUN 模式后，所有网络请求都会被内核处理。</li>
</ul>

<h3>9.3 订阅下载失败</h3>
<ul>
  <li>检查订阅链接是否完整、是否包含 <code>token=</code> 参数。</li>
  <li>在浏览器中直接打开链接，看是否能返回节点文本。</li>
  <li>在 CVR 的订阅编辑界面，可以设置自定义 <strong>User-Agent</strong> 来绕过机场对客户端的限制。</li>
</ul>

<h3>9.4 配置重载后部分规则失效</h3>
<ul>
  <li>YAML 缩进错误是最大的元凶，确保所有子项空格对齐。</li>
  <li>使用 CVR 内置的 <strong>配置校验</strong> 功能，可以快速定位语法错误。</li>
</ul>

<h3>9.5 TUN 模式导致某些局域网设备无法访问</h3>
<ul>
  <li>TUN 模式会创建虚拟网卡，可能影响局域网共享。在 <strong>设置</strong> 中调整 TUN 的绕过策略，或对局域网 IP 段添加直连规则即可。</li>
</ul>

<hr>

<h2>10. Clash Verge Rev 与同类桌面客户端的对比</h2>

<p>为了让你更清晰地做出选择，这里将 CVR 与另外两款主流桌面客户端进行横向比较：</p>

<table>
  <tr>
    <th></th>
    <th>Clash Verge Rev</th>
    <th>Clash for Windows</th>
    <th>FlClash (桌面端)</th>
  </tr>
  <tr>
    <td>界面框架</td>
    <td>Tauri（轻量，内存占用低）</td>
    <td>Electron（较重）</td>
    <td>Flutter（跨平台一致）</td>
  </tr>
  <tr>
    <td>默认内核</td>
    <td>Clash.Meta</td>
    <td>Clash Premium（可切换）</td>
    <td>Clash.Meta</td>
  </tr>
  <tr>
    <td>新协议支持</td>
    <td>VLESS, Hysteria2, TUIC 原生</td>
    <td>需手动更换 Meta 内核</td>
    <td>VLESS, Hysteria2, TUIC 原生</td>
  </tr>
  <tr>
    <td>配置编辑</td>
    <td>可视化 + 文本编辑器</td>
    <td>文本编辑器为主</td>
    <td>可视化 + 文本编辑器</td>
  </tr>
  <tr>
    <td>适用平台</td>
    <td>Win / Mac / Linux</td>
    <td>仅 Windows</td>
    <td>Win / Mac / Linux</td>
  </tr>
  <tr>
    <td>维护状态</td>
    <td>社区活跃，更新频繁</td>
    <td>稳定但更新较慢</td>
    <td>社区活跃，更新频繁</td>
  </tr>
</table>

<p>
  总体来看，如果你追求在 Windows/macOS/Linux 上获得原生般轻量的体验，同时需要最新的协议支持和可视化操作，<strong>Clash Verge Rev</strong> 是目前最均衡的选择。当然，如果你已经习惯了 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Windows">Clash for Windows</a> 
  的操作逻辑并且对协议要求不高，它也依然能胜任工作。两者配置互通，随时可以切换。
</p>

<hr>

<h2>总结</h2>

<blockquote>
  <p><strong>Clash Verge Rev 是桌面端代理工具的轻量级新贵，它以 Tauri 的轻盈、Clash.Meta 的强悍、以及可视化编辑的易用，重新定义了“好用”的标准。</strong></p>
</blockquote>

<p>掌握了以下三步，你就掌握了 CVR 的全部入门技能：</p>

<pre>
下载安装 → 导入机场订阅 → 开启系统代理（规则模式）
</pre>

<p>
  一旦完成这些，剩下的就是享受智能分流带来的无感切换。如果你渴望更进一步，去探索 TUN 模式、手写复杂规则、或者与手机端联动，这本 Wiki 中的其他客户端指南会是你最好的伴侣。
</p>

<p align="right">
  <em>—— 下一篇推荐：<a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash 使用指南</a>，看跨平台客户端如何让配置在手机和电脑间自由流动。</em>
</p>

<hr>

<p align="center" style="color: gray; font-size: 0.9em;">
  本文档由 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows">Clashforwinodws/Clash-for-Winodows</a> 
  社区维护<br>
  页面地址：
  <a href="https://clashforwinodws.github.io/Clash-for-Winodows/">https://clashforwinodws.github.io/Clash-for-Winodows/</a>
</p>