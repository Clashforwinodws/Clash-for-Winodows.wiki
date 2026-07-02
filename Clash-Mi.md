<!-- 
  本文为 Clash Mi 使用指南 
  仓库地址：https://github.com/Clashforwinodws/Clash-for-Winodows
  GitHub Pages：https://clashforwinodws.github.io/Clash-for-Winodows/
  所有内部链接均指向完整的 Wiki URL
-->
<h1 align="center">Clash Mi 使用指南</h1>

<p align="center">
<img width="1200" height="630" alt="image" src="https://github.com/user-attachments/assets/4ac51322-fcbf-4a9b-8353-0c0d0fc4617f" /><br>
  <em>化繁为简，回归本质——Clash.Meta 内核上最纯净的代理窗口</em>
</p>

<hr>

<p>
  <strong>Clash Mi</strong> 是一款将“少即是多”发挥到极致的跨平台代理客户端。它完全围绕 <strong>Clash.Meta 内核</strong>构建，却剔除了所有可能分散你注意力的元素——没有复杂的仪表板，没有密集的菜单，没有闪烁的图表。在 Clash Mi 里，代理只关乎三件事：<strong>连上、选对节点、忘记它的存在</strong>。如果你对每天面对密密麻麻的配置面板感到疲惫，那么 Clash Mi 刚好是你一直在找的那个安静伙伴。
</p>

<blockquote>
  <p>
    对代理生态完全陌生的读者，建议先阅读 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/%E4%BB%80%E4%B9%88%E6%98%AF%E6%9C%BA%E5%9C%BA">什么是“机场”？</a> 
    扫清基础概念。一旦你理解了机场、节点和订阅的关系，Clash Mi 就会成为你手边那只<strong>最不显眼，却最可靠的领航员</strong>。
  </p>
</blockquote>

<hr>

<h2>1. Clash Mi 是什么？</h2>

<p>一个精要的定义：</p>

<blockquote>
  <p><strong>Clash Mi = 完全体 Clash.Meta 内核 + 一个仅有开关和节点名的迷你界面</strong></p>
</blockquote>

<p>
  它自身不包含任何代理服务器，必须通过<strong>机场订阅链接</strong>或手动填入节点来获取“航线”。它和其他功能强大的兄弟客户端（如 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash</a>）共享同一个内核，却选择了一条完全不同的呈现道路：把所有技术细节收纳在抽屉里，只把最需要的一线信息放在你眼前。
</p>

<p>它的运行逻辑直接到不需要解释：</p>

<pre>
机场订阅/手动节点
      ↓
导入 Clash Mi
      ↓
Clash.Meta 内核解析
      ↓
规则引擎自动分流
      ↓
流量直连或走代理
      ↓
互联网
</pre>

<hr>

<h2>2. 为什么选择 Clash Mi？</h2>

<p>在代理客户端争相堆叠功能的当下，Clash Mi 靠几个“减法哲学”牢牢抓住了自己的用户群：</p>

<h3>2.1 极简主窗口，一瞥即知</h3>

<p>
  打开 Clash Mi，你看到的不是铺满选项的控制台，而是一个小到可以浮在桌面角落的窗口。上面只有：<strong>一个代理开关</strong>、<strong>当前节点的名字</strong>、<strong>实时的上传/下载速率</strong>。所有信息在零点几秒内就能被大脑处理完毕，然后你就可以继续专注于真正重要的事。
</p>

<h3>2.2 不妥协的 Clash.Meta 全协议支持</h3>

<p>
  虽然界面被大幅简化，内核却是完整且未阉割的 Clash.Meta。它开箱即支持所有你听过的以及没听过的新协议：
</p>
<ul>
  <li>VLESS + XTLS / Reality</li>
  <li>Hysteria / Hysteria2</li>
  <li>TUIC</li>
  <li>Shadowsocks 2022 新版加密</li>
  <li>VMess、Trojan 等</li>
</ul>

<p>不论你的机场是否已经切换到 Reality 或 Hysteria2，Clash Mi 都能毫无压力地接入，不会因为界面简陋而丢下任何前沿协议。</p>

<h3>2.3 智能默认规则，无需折腾</h3>

<p>
  Clash Mi 内置了一套经过广泛验证的默认分流规则：国内主流网站和服务自动直连，海外流量自动走代理，苹果和微软的系统服务也做了特别优化以避免登录异常。导入订阅之后，你几乎不需要打开任何设置菜单，就能享受稳定流畅的智能分流。
</p>

<h3>2.4 跨平台且轻量</h3>

<p>
  Clash Mi 提供 Windows、macOS 和 Linux 的原生体验，安装包小、内存占用极低，在配置不高的机器甚至是虚拟机里都能安静运行，不会成为系统的负担。
</p>

<h3>2.5 托盘模式，隐身工作</h3>

<p>
  关闭主窗口后，Clash Mi 会收缩到系统托盘区。托盘图标会根据代理状态变色（绿色代表代理中，灰色代表直连），右键菜单可以直接切换节点或更改模式。它就像一个尽职的管家，你不需要知道它在做什么，它却一直把网络打理得井井有条。
</p>

<hr>

<h2>3. 下载与安装</h2>

<p>
  Clash Mi 的安装包统一通过 GitHub 官方发布，确保你拿到的是最新且未经篡改的版本。你可以在以下地址找到所有平台的安装文件：
</p>

<p align="center">
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/releases" target="_blank">
    <strong>https://github.com/Clashforwinodws/Clash-for-Winodows/releases</strong>
  </a>
</p>

<p style="text-align: center; color: gray;">
  ▲ 该 Releases 页面同时包含了 Windows、macOS 和 Linux 的安装包，请根据系统选择对应的文件。
</p>

<p>各平台安装建议：</p>

<ul>
  <li><strong>Windows</strong>：下载 <code>.exe</code> 安装包，双击运行，按向导完成。</li>
  <li><strong>macOS</strong>：下载 <code>.dmg</code> 文件，拖入“应用程序”文件夹，首次打开需在「系统设置 - 隐私与安全性」中允许运行。</li>
  <li><strong>Linux</strong>：下载 <code>.AppImage</code> 或 <code>.deb</code> 文件，AppImage 需先在属性中勾选“允许作为程序执行”后再运行。</li>
</ul>

<p align="center">
<img width="386" height="693" alt="image" src="https://github.com/user-attachments/assets/0d2fca69-869c-42e8-938c-f6a62882382f" /><br>
  <em>▲ 安装启动后，呈现给你的是一个毫无侵略性的迷你界面</em>
</p>

<hr>

<h2>4. 导入机场订阅</h2>

<p>机场提供的订阅链接是将远程节点装入 Clash Mi 的标准途径，格式通常如下：</p>

<pre><code>https://your-airport.com/sub?token=xxxx&flag=clash</code></pre>

<p>在 Clash Mi 中完成导入只需几秒：</p>

<ol>
  <li>点击主窗口右上角的齿轮图标，进入 <strong>设置</strong>。</li>
  <li>切换到 <strong>订阅管理</strong> 标签，点击“添加”。</li>
  <li>粘贴订阅链接，取一个名字，保存。</li>
  <li>返回主界面，点击节点名称区域即可在下拉列表中看到所有节点。</li>
</ol>

<p align="center">
<img width="386" height="693" alt="image" src="https://github.com/user-attachments/assets/98eaa479-03c1-453c-a29c-44ceb25ac9a5" /><br>
  <em>▲ 订阅设置完成后，节点会自动定期更新，你几乎不用再打开这个界面</em>
</p>

<blockquote>
  <p>
    如果链接导入失败，不妨查阅 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    中的订阅排错部分，关于 User-Agent 限制和格式问题的解决方案已经整理好了。
  </p>
</blockquote>

<hr>

<h2>5. 界面与核心功能</h2>

<p>Clash Mi 的功能点被严格划分：主窗口只做一件事——代理控制；设置抽屉管理所有配置，平时完全不可见。</p>

<h3>5.1 主窗口</h3>

<p>整个窗口只有四个元素：</p>
<ul>
  <li><strong>代理开关</strong>：一键启用或关闭系统代理，状态一目了然。</li>
  <li><strong>当前节点名</strong>：显示正在使用的节点，点击弹出快速切换列表。</li>
  <li><strong>实时速率</strong>：上传/下载的瞬时速度，让你感知网络活跃度。</li>
  <li><strong>齿轮图标</strong>：通向设置抽屉的唯一切口。</li>
</ul>

<p align="center">
<img width="386" height="693" alt="image" src="https://github.com/user-attachments/assets/92e50d9c-b957-4e4b-9642-65b6a10c7506" /><br>
  <em>▲ 日常使用中，这就是你与代理的全部交互</em>
</p>

<h3>5.2 节点快速切换</h3>

<p>
  点击主窗口上的节点名称，一个不带任何装饰的列表会悬停出现。节点按延迟从低到高排列，右侧标注实时毫秒数。轻点其中一个，列表自动消失，新节点瞬间生效。整个切换过程不超过两秒，没有转圈等待，没有确认弹窗。
</p>

<h3>5.3 设置抽屉</h3>

<p>
  点击齿轮后，设置面板会从右侧滑入。这里收纳了所有进阶选项：
</p>
<ul>
  <li><strong>订阅管理</strong>：添加、刷新、删除机场订阅链接。</li>
  <li><strong>代理模式</strong>：在规则、全局、直连之间切换。</li>
  <li><strong>TUN 模式</strong>：开启系统级虚拟网卡，强制接管那些不听话的应用程序流量。</li>
  <li><strong>DNS 配置</strong>：自定义 DoH 或 DoT 加密 DNS，防止泄露。</li>
  <li><strong>配置编辑器</strong>：内置 YAML 编辑器，支持语法高亮，供需要手写规则的用户使用。</li>
  <li><strong>外观</strong>：浅色/深色主题，或跟随系统自动切换。</li>
</ul>

<h3>5.4 系统托盘</h3>

<p>
  关闭主窗口并不会退出 Clash Mi，它会安静地待在系统托盘里。右键点击托盘图标可以：
</p>
<ul>
  <li>切换代理模式</li>
  <li>打开主窗口</li>
  <li>直接退出程序</li>
</ul>

<p>托盘图标的颜色是你判断代理状态的快捷信号：绿色代表代理开启，灰色代表当前未使用代理。</p>

<hr>

<h2>6. 代理模式详解</h2>

<p>尽管追求简洁，Clash Mi 仍然提供了完整的三种代理模式：</p>

<table>
  <tr>
    <th>模式</th>
    <th>行为</th>
    <th>适用场景</th>
  </tr>
  <tr>
    <td>规则（Rule）</td>
    <td>按配置文件中的规则智能分流</td>
    <td>日常使用，最推荐</td>
  </tr>
  <tr>
    <td>全局（Global）</td>
    <td>所有流量无差别走代理</td>
    <td>需要统一境外 IP 时</td>
  </tr>
  <tr>
    <td>直连（Direct）</td>
    <td>所有流量不走代理</td>
    <td>临时关闭代理，内网调试</td>
  </tr>
</table>

<p>
  绝大多数时间，你只需保持在 <strong>规则模式</strong>。Clash Mi 内置的默认规则已经妥善处理了国内直连和海外代理的平衡，你甚至不需要知道具体的规则内容——它就是这样默默工作着。
</p>

<hr>

<h2>7. 配置文件：完整 Clash.Meta 能力的入口</h2>

<p>
  Clash Mi 虽然在前端极简化，但它背后驱动的 YAML 配置文件和其他 Meta 客户端（如 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX-Pro">ClashX Pro</a>）完全一致。你可以把自己在别的客户端上写好的规则直接复制过来使用，反之亦然。
</p>

<p>一个简洁但可用的配置示例：</p>

<pre><code class="language-yaml">port: 7890
socks-port: 7891
mode: rule
log-level: info

proxies:
  - name: "香港 01"
    type: vmess
    server: hk1.example.com
    port: 443
    uuid: your-uuid
    alterId: 0
    cipher: auto

proxy-groups:
  - name: "默认代理"
    type: select
    proxies:
      - "香港 01"

rules:
  - DOMAIN-SUFFIX,google.com,默认代理
  - DOMAIN-SUFFIX,github.com,默认代理
  - GEOIP,CN,DIRECT
  - MATCH,默认代理
</code></pre>

<p>
  如果你需要更高级的 Proxy Provider 动态节点加载、WireGuard 出站或者自定义 DNS 策略，可以直接在设置中的 YAML 编辑器里写入。Clash Mi 的内核会完整执行这些指令，区别只是它们不会以图形按钮的形式出现——但能力丝毫不减。
</p>

<blockquote>
  <p>
    配置语言的学习可以从 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    起步，那里有从零开始的语法讲解。
  </p>
</blockquote>

<hr>

<h2>8. Clash Mi 与其他客户端的协同</h2>

<p>
  Clash 生态最大的魅力就是配置文件的通用性。Clash Mi 虽以极简为美，但从未孤立自己：
</p>

<ul>
  <li>
    功能全面型：
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Windows">Clash for Windows</a>
  </li>
  <li>
    macOS 专属：
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX">ClashX</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX-Pro">ClashX Pro</a>
  </li>
  <li>
    个性与协作：
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Nyanpasu">Clash Nyanpasu</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Party">Clash Party</a>
  </li>
  <li>
    移动端伙伴：
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Meta-for-Android">Clash Meta for Android</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Android">Clash for Android</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash</a>
  </li>
  <li>
    其他风格：
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge">Clash Verge</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashN">ClashN</a>
  </li>
</ul>

<p>
  一种很自然的用法是：在 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
  里完成复杂的规则打磨和节点测试，然后把这份完美的配置导出，导入到 Clash Mi 中作为日常静默运行的基础。这样你既享受了调试时的全面控制，又在日常里得到了零打扰的体验。这种在不同客户端间自由穿梭的能力，正是 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-%E5%8F%91%E5%B1%95%E5%8F%B2">Clash 发展史</a> 
  中最让人感到自由的部分。
</p>

<hr>

<h2>9. 常见问题与排错</h2>

<h3>9.1 打开开关后浏览器无法访问网站</h3>
<ul>
  <li>点击主窗口的节点名，确认已选中有效节点且延迟显示正常。</li>
  <li>尝试在设置中切换到 <strong>全局模式</strong>。如果此时能上网，说明规则可能不匹配当前环境，可以检查或重置配置文件。</li>
  <li>确认系统的网络代理设置没有被其他 VPN 软件篡改。</li>
</ul>

<h3>9.2 终端或部分应用不走代理</h3>
<ul>
  <li>这通常因为这些应用绕过了系统代理。在设置中开启 <strong>TUN 模式</strong>，让 Clash Mi 在系统层面创建虚拟网卡来接管全部流量。</li>
  <li>开启 TUN 后若局域网共享出现问题，可以在配置文件中添加局域网 IP 段的直连规则。</li>
</ul>

<h3>9.3 想要的功能在界面上找不到</h3>
<ul>
  <li>Clash Mi 有意隐藏了部分高级功能的图形入口。这些功能（如 Proxy Provider、WireGuard 出站）可通过在设置里的 YAML 编辑器中手动书写来启用，内核会完整支持。</li>
  <li>如果你更习惯图形化管理这些高级功能，可以搭配 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
    来编辑配置，再用 Clash Mi 来运行。</li>
</ul>

<h3>9.4 订阅更新后节点列表没有变化</h3>
<ul>
  <li>进入设置 → 订阅管理，手动点击订阅项旁边的刷新按钮。</li>
  <li>检查机场的订阅链接是否已经过期，可以用浏览器直接访问验证。</li>
</ul>

<hr>

<h2>10. Clash Mi 与同类简洁客户端的对比</h2>

<p>Clash 生态中有几种不同方向的“简洁”，Clash Mi 属于最克制的那一类：</p>

<table>
  <tr>
    <th></th>
    <th>Clash Mi</th>
    <th>ClashX</th>
    <th>Clash Verge Rev</th>
  </tr>
  <tr>
    <td>设计哲学</td>
    <td>极致精简，主窗口只有开关和节点</td>
    <td>macOS 菜单栏原生集成</td>
    <td>现代简洁，但保留完整仪表板</td>
  </tr>
  <tr>
    <td>可见元素</td>
    <td>仅开关、节点名、速率</td>
    <td>菜单栏图标 + 下拉菜单</td>
    <td>完整面板：速率图、节点、日志</td>
  </tr>
  <tr>
    <td>默认内核</td>
    <td>Clash.Meta</td>
    <td>Clash Premium（可手动替换）</td>
    <td>Clash.Meta</td>
  </tr>
  <tr>
    <td>高级功能入口</td>
    <td>主要通过 YAML 编辑器</td>
    <td>菜单项 + 配置文件</td>
    <td>完整图形界面</td>
  </tr>
  <tr>
    <td>理想用户</td>
    <td>希望工具完全隐形的极简主义者</td>
    <td>macOS 用户，喜欢原生菜单栏</td>
    <td>希望在简洁和功能间取得平衡的用户</td>
  </tr>
</table>

<p>
  如果“最好的工具就是让你感受不到它的存在”这句话深得你心，那么 Clash Mi 会是一次非常舒适的选择。而如果你偶尔需要更丰富的调试手段，也完全不必二选一：可以随时把配置文件拖进 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
  进行深度查看和修改，再切回 Clash Mi 继续享受安静。
</p>

<hr>

<h2>总结</h2>

<blockquote>
  <p><strong>Clash Mi 证明了在代理工具的世界里，“少”也可以等同于“强”。它把 Clash.Meta 的完整力量装进一个几乎隐形的容器里，让你在极简的体验中，依然拥有所有前沿协议和完整分流逻辑的支撑。代理，原来可以这么简单。</strong></p>
</blockquote>

<p>上手 Clash Mi 只有最短的路径：</p>

<pre>
从 Releases 下载安装 → 导入机场订阅 → 主开关保持开启
</pre>

<p>
  做完这些，你就已经拥有了一个聪明且不打扰的网络环境。而如果你想探索更多的配置魔法，本 Wiki 中其他十几款客户端指南将带你进入一个更加广阔和自由的 Clash 宇宙。
</p>

<p align="right">
  <em>—— 下一篇推荐：<a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashN">ClashN 使用指南</a>，看 Windows 平台上如何以另一种风格完成同样高效的代理管理。</em>
</p>

<hr>

<p align="center" style="color: gray; font-size: 0.9em;">
  本文档由 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows">Clashforwinodws/Clash-for-Winodows</a> 
  社区维护<br>
  页面地址：
  <a href="https://clashforwinodws.github.io/Clash-for-Winodows/">https://clashforwinodws.github.io/Clash-for-Winodows/</a>
</p>