<!-- 
  本文为 WinXray 使用指南 
  仓库地址：https://github.com/Clashforwinodws/Clash-for-Winodows
  GitHub Pages：https://clashforwinodws.github.io/Clash-for-Winodows/
  所有内部链接均指向完整的 Wiki URL
-->
<h1 align="center">WinXray 使用指南</h1>

<p align="center">
<img width="1024" height="538" alt="image" src="https://github.com/user-attachments/assets/b79b43f8-ac6d-4349-9bde-56cc81366283" /><br>
  <em>一个单文件，一个窗口，一次点击——把代理精简到不能再精简</em>
</p>

<hr>

<p>
  <strong>WinXray</strong> 是一款专为 Windows 打造的极简代理客户端。它只有一个可执行文件，没有安装包，没有复杂的依赖库，解压即用。在这个客户端普遍追求大而全的时代，WinXray 反其道而行——它把“打开、导入、连接”三件事压缩到了几乎零学习成本的程度，同时内置了 Xray 核心，能够连接 VLESS、VMess、Trojan、Shadowsocks 等主流节点。如果你只是想找一个小到可以放进 U 盘、快到你还没反应过来就已连上的工具，WinXray 几乎就是为此而生。
</p>

<blockquote>
  <p>
    对代理还不太了解？请先阅读 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/%E4%BB%80%E4%B9%88%E6%98%AF%E6%9C%BA%E5%9C%BA">什么是“机场”？</a> 
    和 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    打好基础。等你看懂了节点和订阅的关系，WinXray 就是你电脑桌面上那枚<strong>几乎感觉不到存在的一键开关</strong>。
  </p>
</blockquote>

<hr>

<h2>1. WinXray 是什么？</h2>

<p>最直白的解释：</p>

<blockquote>
  <p><strong>WinXray = 单文件绿色软件 + 内置 Xray 核心 + 极简到极致的一键代理</strong></p>
</blockquote>

<p>
  它自身不产生任何代理节点，必须通过<strong>机场订阅链接</strong>、手动粘贴节点或扫描二维码来获取服务器信息。和 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/v2rayN">v2rayN</a> 
  的“信息密集型控制台”不同，WinXray 的整个主界面就是一个节点列表外加一个连接按钮。没有策略组可视化编辑器，没有规则面板，没有日志分栏——它把所有这些都藏进了后台，只把用户最需要的那一个动作留在明处。
</p>

<p>它的运行流程简单到可以一行说完：</p>

<pre>
粘贴订阅链接 / 手动添加节点
      ↓
WinXray 自动解析
      ↓
点击连接
      ↓
Xray 核心接管系统代理
      ↓
所有流量从节点发出
</pre>

<hr>

<h2>2. 为什么选择 WinXray？</h2>

<p>在 Windows 代理工具已经多到内卷的今天，WinXray 依然有一批死忠用户，理由如下：</p>

<h3>2.1 极致轻量，单文件即用</h3>

<p>
  整个 WinXray 只有一个 <code>.exe</code> 文件，体积通常不超过 20MB（包含内核）。不需要安装，不需要 .NET Framework，不需要 Visual C++ 运行库。把它放在桌面、U 盘、甚至网络映射盘里，双击就能运行。相比 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Windows">Clash for Windows</a> 
  的 Electron 框架，WinXray 对系统资源的占用几乎可以忽略不计。
</p>

<h3>2.2 内置 Xray 核心，主流协议全支持</h3>

<p>
  WinXray 内置了 Xray-core，因此它天然支持：
</p>
<ul>
  <li>VLESS + XTLS-Vision + Reality</li>
  <li>VMess</li>
  <li>Trojan</li>
  <li>Shadowsocks</li>
  <li>Socks5 / HTTP 代理</li>
</ul>

<p>这意味着无论是机场的标准节点，还是你自己搭建的 Reality 服务器，WinXray 都能直接连接，不需要额外下载内核文件。</p>

<h3>2.3 智能判断，自动选择最优节点</h3>

<p>
  WinXray 有一个非常讨喜的功能：当你导入一批节点后，它会自动进行延迟测试，并把最快的节点排在最前面。连接时，如果你没有手动指定，它会优先选择延迟最低的那个。对于“懒得选节点”的用户来说，这个细节省去了大量试错时间。
</p>

<h3>2.4 完全绿色，隐私无忧</h3>

<p>
  WinXray 的所有配置都保存在程序目录下的一个配置文件中，不写注册表，不产生系统垃圾。用完直接删除文件夹，系统里不会留下任何痕迹。这一点对于需要在公用电脑上临时使用代理的用户尤其重要。
</p>

<h3>2.5 零门槛上手</h3>

<p>
  如果说 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Mi">Clash Mi</a> 
  已经把极简做到了 8 分，WinXray 就是把极简推到了 10 分。整个软件只有两个主要页面：“节点列表”和“设置”。设置页里也仅有一屏选项，没有任何需要阅读文档才能理解的术语。
</p>

<hr>

<h2>3. 下载与安装</h2>

<p>
  WinXray 的原版发布渠道主要是作者的 GitHub 仓库。不过，为了方便统一管理和获取，你可以在本 Wiki 维护的 Releases 页面找到它以及其他配套客户端的下载入口：
</p>

<p align="center">
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/releases" target="_blank">
    <strong>📦 Clashforwinodws 官方 Releases 页面</strong>
  </a>
</p>

<p style="text-align: center; color: gray;">
  ▲ 该页面汇集了本 Wiki 涉及的多款客户端资源。在其中找到以 <code>WinXray</code> 开头的压缩包（通常为 <code>.zip</code> 或 <code>.7z</code>），下载后解压即可使用。
</p>

<p>使用方式极其简单：</p>

<ol>
  <li>下载压缩包，解压到任意文件夹（建议使用英文路径）。</li>
  <li>进入文件夹，双击 <code>WinXray.exe</code>。</li>
  <li>程序启动后，主窗口会显示一个空的节点列表。</li>
</ol>

<p align="center">
 <img width="1020" height="683" alt="image" src="https://github.com/user-attachments/assets/64c7d179-97cc-4e98-8025-3a4516586335" /><br>
  <em>▲ 打开 WinXray，你看到的只有一个列表和一个按钮，没有任何多余的元素</em>
</p>

<hr>

<h2>4. 导入机场订阅</h2>

<p>机场提供的 V2Ray/Xray 订阅链接是 WinXray 获取节点的主要途径：</p>

<pre><code>https://your-airport.com/sub?target=v2ray&token=xxxx</code></pre>

<p>操作步骤：</p>

<ol>
  <li>打开 WinXray，点击窗口顶部的 <strong>“订阅”</strong> 标签。</li>
  <li>在输入框中粘贴订阅链接，点击 <strong>“添加”</strong> 或 <strong>“更新”</strong>。</li>
  <li>软件会自动下载并解析节点，完成后节点会出现在列表中。</li>
  <li>回到 <strong>“节点”</strong> 标签，你可以看到所有节点及其延迟。</li>
</ol>

<p align="center">
 <img width="1030" height="690" alt="image" src="https://github.com/user-attachments/assets/c6e9c315-da13-4070-8a76-70b09bb77616" /><br>
  <em>▲ 订阅页面可以添加多个链接，并支持一键全部更新</em>
</p>

<blockquote>
  <p>
    如果订阅下载失败，请参考 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    中的订阅排错章节，关于 User-Agent 和链接格式的问题在 WinXray 中同样适用。
  </p>
</blockquote>

<hr>

<h2>5. 界面与核心功能</h2>

<p>WinXray 的界面被刻意压缩到了两个标签页，每个页面都直指核心。</p>

<h3>5.1 节点列表</h3>
<p>这是主页面。每一行显示：节点名称、协议类型、服务器地址和延迟（自动测速后显示）。双击任意节点即可将它设为当前使用。右键点击节点可以：测速、编辑、复制分享链接、生成二维码、删除等。</p>

<p align="center">
<img width="1022" height="682" alt="image" src="https://github.com/user-attachments/assets/e7e1fcc2-f45a-40d5-be55-b3602c0c1a54" />><br>
  <em>▲ 节点按延迟自动排序，最快的永远在最上面</em>
</p>

<h3>5.2 订阅管理</h3>
<p>在这里添加、删除和更新订阅链接。支持多个订阅共存，每个订阅独立管理。更新时可以选择“通过代理更新”或“直连更新”，这在订阅地址本身被墙时非常实用。</p>

<h3>5.3 连接与断开</h3>
<p>主界面底部有一个硕大的连接按钮。点击后，WinXray 会立即将所选节点配置为系统代理，状态栏出现 VPN 标志。再次点击断开。没有模式切换，没有复杂的路由设置，一切从简。</p>

<h3>5.4 设置</h3>
<p>设置页非常克制，只包含：</p>
<ul>
  <li><strong>本地端口</strong>：HTTP/SOCKS5 代理端口，默认通常为 10808/10809。</li>
  <li><strong>开机自启</strong>：是否随 Windows 启动。</li>
  <li><strong>最小化到托盘</strong>：关闭窗口后驻留托盘。</li>
  <li><strong>自动更新订阅</strong>：设置定时更新间隔。</li>
  <li><strong>核心切换</strong>：部分版本支持在 Xray 和 V2Ray 核心之间选择。</li>
</ul>

<hr>

<h2>6. 代理模式详解</h2>

<p>与 Clash 系列客户端不同，WinXray 没有复杂的规则引擎，它只提供两种最基本的代理行为：</p>

<table>
  <tr>
    <th>模式</th>
    <th>行为</th>
    <th>适用场景</th>
  </tr>
  <tr>
    <td>全局代理</td>
    <td>所有流量走所选节点</td>
    <td>需要统一出口 IP、测试节点</td>
  </tr>
  <tr>
    <td>智能分流</td>
    <td>国内 IP 直连，境外 IP 走代理</td>
    <td>日常使用，推荐</td>
  </tr>
</table>

<p>
  WinXray 的“智能分流”基于内置的国内 IP 数据库，会自动判断流量归属地。虽然没有 Clash 那种按域名精细分流的能力，但对于绝大多数日常场景已经足够。如果你需要极其精细的按域名分流，推荐使用 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
  这类规则引擎更强大的客户端。
</p>

<hr>

<h2>7. 配置与兼容性</h2>

<p>
  WinXray 使用 Xray 核心的标准 JSON 配置格式，与 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/v2rayN">v2rayN</a> 
  的节点定义部分互通。你可以将 v2rayN 中导出的节点链接（vmess://、vless:// 等）直接粘贴到 WinXray 中导入。反过来，WinXray 的节点也可以导出为链接，在其他 V2Ray 生态客户端中使用。
</p>

<p>一个典型的 VLESS 节点链接示例：</p>

<pre><code>vless://your-uuid@server.example.com:443?encryption=none&security=reality&sni=www.google.com&pbk=xxxx&sid=yyyy#My-Node
</code></pre>

<p>
  在 WinXray 中，你可以直接从剪贴板导入这样的链接，无需手动填写任何字段。
</p>

<blockquote>
  <p>
    如果你对 Clash 配置语法更熟悉，想了解如何将 Clash 节点转换为 V2Ray 格式，请参阅 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    中的转换部分。
  </p>
</blockquote>

<hr>

<h2>8. WinXray 与其他客户端的协同</h2>

<p>
  WinXray 的轻巧使它在 Clash 生态之外的 V2Ray 世界里占据了一席之地，但这并不妨碍它与 Clash 客户端协同工作：
</p>

<ul>
  <li>你可以用 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/v2rayN">v2rayN</a> 
    做节点管理和批量测速，筛选出优质节点后，将节点链接导入 WinXray 作为日常轻量使用。</li>
  <li>在 Windows 上同时安装 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
    和 WinXray：前者负责复杂规则分流，后者作为备用快速连接器——当 Clash 配置出现问题时，WinXray 可以秒级启动接管网络。</li>
  <li>配合 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/v2rayNG">v2rayNG</a> 
    使用，WinXray 在电脑上生成的节点二维码，手机上的 v2rayNG 扫一下就能同步节点。</li>
</ul>

<p>
  其他可与 WinXray 配合的工具还包括 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Sing-Box">Sing-Box</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Hiddify-Next">Hiddify Next</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/karing">karing</a> 等。
  这种多工具共存、各取所长的自由，正是 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-%E5%8F%91%E5%B1%95%E5%8F%B2">Clash 发展史</a> 
  带给整个代理生态的活力。
</p>

<hr>

<h2>9. 常见问题与排错</h2>

<h3>9.1 点击连接后无法上网</h3>
<ul>
  <li>检查当前选中的节点延迟是否正常（列表中应有绿色延迟数字）。</li>
  <li>尝试切换到“全局代理”模式，排除智能分流规则的问题。</li>
  <li>确认 Windows 系统代理设置没有被其他软件（如浏览器插件、VPN）篡改。</li>
</ul>

<h3>9.2 订阅更新失败</h3>
<ul>
  <li>检查订阅链接是否能在浏览器中直接打开。</li>
  <li>尝试在订阅管理中切换“通过代理更新”和“直连更新”。</li>
  <li>部分机场对 User-Agent 有限制，WinXray 的订阅设置中可自定义 UA。</li>
</ul>

<h3>9.3 节点自动测速显示超时</h3>
<ul>
  <li>测速使用的是 TCP 连接测试，如果节点仅支持 UDP 或刚重启，可能出现误报。手动双击节点后尝试实际连接。</li>
  <li>部分节点需要正确的 SNI 和指纹设置，检查节点信息是否完整。</li>
</ul>

<h3>9.4 如何彻底清除 WinXray 的所有数据？</h3>
<ul>
  <li>WinXray 是绿色软件，所有数据都保存在程序目录下。直接删除整个文件夹即可，不会在系统里留下任何痕迹。</li>
</ul>

<hr>

<h2>10. WinXray 与 Windows 上其他轻量代理客户端的对比</h2>

<table>
  <tr>
    <th></th>
    <th>WinXray</th>
    <th>Clash Mi</th>
    <th>v2rayN</th>
  </tr>
  <tr>
    <td>文件体积</td>
    <td>极小（单文件，约 15-20MB）</td>
    <td>小（Tauri 应用）</td>
    <td>中等（含多内核）</td>
  </tr>
  <tr>
    <td>内核</td>
    <td>Xray 内置</td>
    <td>Clash.Meta</td>
    <td>V2Ray/Xray/Sing-Box/mihomo 多核</td>
  </tr>
  <tr>
    <td>协议支持</td>
    <td>VLESS, VMess, Trojan, SS 等</td>
    <td>VLESS, Hysteria2, TUIC 等 Meta 全协议</td>
    <td>极广（取决于所选内核）</td>
  </tr>
  <tr>
    <td>规则能力</td>
    <td>基础智能分流（国内/国外）</td>
    <td>完整 Clash 规则引擎</td>
    <td>路由规则 + PAC</td>
  </tr>
  <tr>
    <td>适合用户</td>
    <td>追求单文件便携、一键即连的极简主义者</td>
    <td>喜欢极简界面但需要完整 Clash 规则的用户</td>
    <td>需要深度控制、多类型节点混用的高级用户</td>
  </tr>
</table>

<p>
  如果你只是想要一个“打开就能用、用完就能走”的小工具，WinXray 不会让你失望。如果你需要更精细的按域名分流或者对 Hysteria2 等新协议有需求，那么 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Mi">Clash Mi</a> 
  或 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
  会是更合适的选择。
</p>

<hr>

<h2>总结</h2>

<blockquote>
  <p><strong>WinXray 是 Windows 代理工具中的“最小可行产品”——它只做一件事，就是让你用最少的时间、最少的点击、最少的资源，连上你想要的节点。它可能不够聪明，不够花哨，但它绝对够快、够轻、够可靠。</strong></p>
</blockquote>

<p>开始使用 WinXray 的路径短到只有三步：</p>

<pre>
下载解压 → 粘贴订阅链接 → 双击节点，点击连接
</pre>

<p>
  之后，它就会像 Windows 自带的小工具一样安静地待在托盘里。当你想探索更丰富的规则定制和协议支持时，本 Wiki 中的其他客户端指南会为你打开更大的世界。
</p>

<p align="right">
  <em>—— 下一篇推荐：<a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/v2rayNG">v2rayNG 使用指南</a>，看看 Android 端如何用同样纯粹的方式连接世界。</em>
</p>

<hr>

<p align="center" style="color: gray; font-size: 0.9em;">
  本文档由 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows">Clashforwinodws/Clash-for-Winodows</a> 
  社区维护<br>
  页面地址：
  <a href="https://clashforwinodws.github.io/Clash-for-Winodows/">https://clashforwinodws.github.io/Clash-for-Winodows/</a>
</p>