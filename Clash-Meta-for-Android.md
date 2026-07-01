<!-- 
  本文为 Clash Meta for Android 使用指南 
  仓库地址：https://github.com/Clashforwinodws/Clash-for-Winodows
  GitHub Pages：https://clashforwinodws.github.io/Clash-for-Winodows/
  所有内部链接均指向完整的 Wiki URL
-->
<h1 align="center">Clash Meta for Android 使用指南</h1>

<p align="center">
<img width="738" height="402" alt="image" src="https://github.com/user-attachments/assets/f6dc47b2-e075-40d6-b704-3d068ee398d4" /><br>
  <em>用最新的内核，跑最快的协议——把未来机场的潜力在手机上全部释放</em>
</p>

<hr>

<p>
  <strong>Clash Meta for Android</strong>（简称 CMA）是 Android 平台上基于 <strong>Clash.Meta 内核</strong>的代理客户端。你可以把它理解为 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Android">Clash for Android</a> 
  的“增强版”，在保留原版全部常用功能的基础上，原生支持 VLESS、Hysteria2、TUIC 等新一代代理协议，并引入了 Proxy Provider 动态节点加载、WireGuard 出站等高级特性。如果你用的机场已经迈入了新协议时代，CMA 就是手机端最契合的选择。
</p>

<blockquote>
  <p>
    如果这是你第一次接触代理工具，强烈建议先阅读 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/%E4%BB%80%E4%B9%88%E6%98%AF%E6%9C%BA%E5%9C%BA">什么是“机场”？</a> 
    了解代理生态的基本逻辑。等你明白机场与客户端的关系之后，Clash Meta for Android 就等同于你随身携带的<strong>超音速航班调度室</strong>。
  </p>
</blockquote>

<hr>

<h2>1. Clash Meta for Android 是什么？</h2>

<p>核心定义非常简单：</p>

<blockquote>
  <p><strong>Clash Meta for Android = Clash.Meta 内核 + Android 原生控制界面</strong></p>
</blockquote>

<p>
  它自身依然不提供任何代理节点，必须通过<strong>机场订阅链接</strong>或手动添加来获得服务器信息。它和 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Android">Clash for Android</a> 
  的最大区别在于“心脏”——后者搭载的是原版 Clash Premium 内核，而 CMA 搭载的 Clash.Meta 内核是社区活跃维护的分支，对新兴协议和高级分流功能有着更快的响应速度。
</p>

<p>它的工作流程同样保持着 Clash 一脉相承的智能分流模式：</p>

<pre>
机场节点数据
      ↓
订阅链接导入
      ↓
Clash.Meta 内核解析
      ↓
规则引擎分流决策
      ↓
流量匹配最优节点
      ↓
目标网站
</pre>

<hr>

<h2>2. 为什么选择 Clash Meta for Android？</h2>

<p>在原版 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Android">Clash for Android</a> 
  已经足够好用的前提下，为什么还要选择 CMA？答案藏在以下几个升级点上：
</p>

<h3>2.1 原生支持新一代代理协议</h3>

<p>这是 CMA 最核心的竞争力。Clash.Meta 内核开箱即支持：</p>

<ul>
  <li><strong>VLESS</strong> + XTLS / Reality（目前安全性最强、伪装最好的协议之一）</li>
  <li><strong>Hysteria / Hysteria2</strong>（基于 QUIC 的高速协议，弱网环境下表现优异）</li>
  <li><strong>TUIC</strong>（轻量级 UDP 代理协议）</li>
  <li>Shadowsocks 2022 新版加密</li>
  <li>VMess、Trojan 等传统协议当然也全部支持</li>
</ul>

<p>越来越多的机场开始提供 VLESS+Reality 或 Hysteria2 节点，如果用原版 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Android">Clash for Android</a>，这些节点会显示“不支持”。而 CMA 可以直接将它们纳入规则系统，无缝使用。
</p>

<h3>2.2 Proxy Provider：动态节点管理</h3>

<p>Proxy Provider 是 Clash.Meta 引入的一项强大功能，允许从外部 URL 动态拉取节点列表。例如：</p>

<pre><code class="language-yaml">proxy-providers:
  机场A:
    type: http
    url: "https://airport-a.com/proxy-provider"
    path: ./providers/provider-a.yaml
    interval: 3600
    health-check:
      enable: true
      url: https://www.gstatic.com/generate_204
      interval: 300
</code></pre>

<p>这意味着你可以把不同机场的节点拆分管理，某个机场更新节点后，CMA 会自动拉取并注入到策略组中，无需重新下载整个配置文件。</p>

<h3>2.3 WireGuard 出站</h3>

<p>CMA 支持将 WireGuard 作为出站协议。如果你有一台自己的 WireGuard 服务器，或者机场提供了 WireGuard 出口，可以直接在配置中定义，让流量先经过代理节点，再通过 WireGuard 转发出去，实现双重加密或特定网络环境穿透。</p>

<h3>2.4 更丰富的规则匹配能力</h3>

<p>Clash.Meta 内核扩展了规则匹配语法，新增了 <code>GEOSITE</code>、<code>PROCESS-NAME</code>（Android 上同样支持按应用包名匹配）、以及更细粒度的 DNS 控制。你可以写下这样的规则：</p>

<pre><code class="language-yaml">rules:
  - GEOSITE,openai,美国节点
  - PROCESS-NAME,com.twitter.android,日本节点
  - GEOSITE,netflix,流媒体解锁
  - GEOIP,CN,DIRECT
  - MATCH,默认节点
</code></pre>

<h3>2.5 持续的社区更新</h3>

<p>
  Clash.Meta 内核是目前 Clash 生态中维护最活跃的分支，新协议和功能迭代迅速。CMA 作为其官方推荐的 Android 前端，能够第一时间跟上内核的演进。如果你不想被过时的协议支持所限制，CMA 是更面向未来的选择。
</p>

<hr>

<h2>3. 下载与安装</h2>

<p>Clash Meta for Android 同样以 APK 文件分发，获取渠道如下：</p>

<ul>
  <li><strong>GitHub 官方 Releases 页面</strong>（首选，确保安全）</li>
  <li>部分机场提供的定制版（可能内置规则，但需核对完整性）</li>
  <li>可信的第三方应用市场</li>
</ul>

<p>安装步骤与原版一致：</p>

<ol>
  <li>在 Android 设置中开启“安装未知来源应用”。</li>
  <li>下载 <code>.apk</code> 文件。</li>
  <li>点击安装，桌面会出现 CMA 的应用图标。</li>
</ol>

<p align="center">
<img width="945" height="1024" alt="image" src="https://github.com/user-attachments/assets/3e521c19-afaa-49f4-936b-b5eb63d03ed5" /><br>
  <em>▲ 图标通常与原版 Clash for Android 类似，注意辨别版本号</em>
</p>

<p>初次启动时，应用会请求 VPN 权限，这是接管网络流量所必需的，请点击“允许”。</p>

<hr>

<h2>4. 导入机场订阅</h2>

<p>机场提供的订阅链接是 CMA 获取节点数据的主要方式，格式通常如下：</p>

<pre><code>https://your-airport.com/api/v1/client/subscribe?token=xxx&flag=meta</code></pre>

<p>在 CMA 中：</p>

<ol>
  <li>打开应用，进入 <strong>配置</strong> 页面。</li>
  <li>点击右下角“+”，选择 <strong>从 URL 导入</strong>。</li>
  <li>粘贴订阅链接，自定义一个名称（例如“主机场-Meta”）。</li>
  <li>点击保存，CMA 将自动下载并解析节点。</li>
</ol>

<p align="center">
<img width="945" height="1024" alt="image" src="https://github.com/user-attachments/assets/f350abfd-5dca-456c-b60b-2f9ff47b4873" /><br>
  <em>▲ 下载完成后，节点会自动按协议类型分组显示</em>
</p>

<blockquote>
  <p>
    如果订阅链接下载失败，可以查阅 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    中的订阅排错章节，里面有详细的错误码和 User-Agent 设置方法。
  </p>
</blockquote>

<hr>

<h2>5. 界面与核心功能</h2>

<p>CMA 的界面布局与原版高度相似，但在细节上针对 Meta 内核做了扩展。主界面底部的标签页包含：</p>

<h3>5.1 代理</h3>

<p>展示所有节点和策略组。与原版不同的是，CMA 会明确标示出每个节点使用的协议类型（VLESS、Hysteria2 等），并支持对 Proxy Provider 来源的节点进行单独刷新。</p>

<ul>
  <li>点击节点测速，延迟数值实时显示。</li>
  <li>长按查看节点详细信息，包括协议、加密方式、传输层设置。</li>
  <li>策略组支持手动选择、自动测速、故障转移，图标一目了然。</li>
</ul>

<p align="center">
<img width="945" height="1024" alt="image" src="https://github.com/user-attachments/assets/d666f4a4-d03d-4524-aee3-f899c0b7773e" /><br>
  <em>▲ 不同协议节点可能带有不同的标识颜色</em>
</p>

<h3>5.2 规则</h3>

<p>显示当前配置的所有分流规则和策略组。你可以临时调整某条规则的匹配行为，例如将“YouTube”从香港节点切换到日本节点，立即生效，无需重新加载配置。</p>

<h3>5.3 日志</h3>

<p>实时展示连接建立的完整过程。CMA 的日志系统比原版更详细，会打印出 DNS 查询、规则匹配、以及 Proxy Provider 的健康检查结果。当连接异常时，日志是首要的定位工具。</p>

<h3>5.4 设置</h3>

<p>包含 CMA 的核心控制项：</p>

<ul>
  <li><strong>代理模式</strong>：规则 / 全局 / 直连。</li>
  <li><strong>TUN 模式</strong>：强制接管所有系统流量，让不支持代理的应用也能走规则（需要 root 或特定系统版本）。</li>
  <li><strong>DNS 设置</strong>：支持 DoH、DoT，可自定义 DNS 服务器，防止 DNS 泄露。</li>
  <li><strong>内核管理</strong>：部分版本支持在 Clash.Meta 稳定版和测试版之间切换。</li>
  <li><strong>备份与恢复</strong>：可以将当前配置、规则、订阅导出为备份文件。</li>
</ul>

<hr>

<h2>6. 代理模式详解</h2>

<p>CMA 继承了 Clash 的三种经典代理模式，行为一致，但得益于 Meta 内核更强的处理能力，在规则模式下的匹配速度和稳定性都有提升：</p>

<table>
  <tr>
    <th>模式</th>
    <th>行为</th>
    <th>适用场景</th>
  </tr>
  <tr>
    <td>规则</td>
    <td>按配置文件中的规则智能分流</td>
    <td>日常使用，强烈推荐</td>
  </tr>
  <tr>
    <td>全局</td>
    <td>所有流量走代理</td>
    <td>节点测试、全局境外访问</td>
  </tr>
  <tr>
    <td>直连</td>
    <td>所有流量不走代理</td>
    <td>暂停代理、内网调试</td>
  </tr>
</table>

<p>对于 CMA 用户，<strong>规则模式</strong>依然是日常使用的最优解。你可以配合强大的 <code>GEOSITE</code> 规则集，精准控制哪些网站走代理、哪些直连，实现零手动干预的无感体验。</p>

<hr>

<h2>7. 配置文件：Clash.Meta 的完全体</h2>

<p>
  CMA 使用的配置文件与 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash</a> 
  等基于 Meta 内核的客户端完全一致。你可以在应用中直接编辑这个 YAML 文件，解锁全部高级功能。
</p>

<p>一个典型的 CMA 配置结构：</p>

<pre><code class="language-yaml">port: 7890
socks-port: 7891
mode: rule
log-level: info

# 节点定义
proxies:
  - name: "日本-VLESS-Reality"
    type: vless
    server: jp.example.com
    port: 443
    uuid: your-uuid
    flow: xtls-rprx-vision
    servername: www.microsoft.com
    network: tcp
    reality-opts:
      public-key: xxxxx
      short-id: yyyyy

  - name: "新加坡-Hysteria2"
    type: hysteria2
    server: sg.example.com
    port: 443
    password: your-password

# 策略组
proxy-groups:
  - name: "自动选择"
    type: url-test
    proxies:
      - "日本-VLESS-Reality"
      - "新加坡-Hysteria2"
    url: "https://www.gstatic.com/generate_204"
    interval: 300

# 规则
rules:
  - GEOSITE,netflix,流媒体组
  - GEOSITE,openai,自动选择
  - GEOIP,CN,DIRECT
  - MATCH,自动选择
</code></pre>

<p>进阶用户可以借助 CMA 的配置编辑实现：</p>
<ul>
  <li>为 Netflix、Disney+ 单独配置流媒体解锁节点。</li>
  <li>使用 Proxy Provider 动态加载不同机场的节点，实现多机场智能混合。</li>
  <li>配置 WireGuard 出站，将代理流量再封装一层，适用于对 IP 纯净度要求极高的场景。</li>
  <li>利用 <code>PROCESS-NAME</code> 规则，按应用包名指定分流，例如让 Telegram 走专线、游戏直连。</li>
</ul>

<blockquote>
  <p>
    如果你是第一次接触 YAML 配置，可以先阅读 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    中关于配置文件的基础讲解，再结合 CMA 的实践逐步上手。
  </p>
</blockquote>

<hr>

<h2>8. Clash Meta for Android 与其他客户端的协同</h2>

<p>CMA 与整个 Clash 生态保持着完美的配置互通能力。你可以在不同设备上用同一套规则，享受一致的分流体验：</p>

<ul>
  <li>
    桌面端：
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Windows">Clash for Windows</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX">ClashX</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX-Pro">ClashX Pro</a>
  </li>
  <li>
    移动端：
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Android">Clash for Android</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash</a>
  </li>
  <li>
    特殊用途：
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge">Clash Verge</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Nyanpasu">Clash Nyanpasu</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Party">Clash Party</a>
  </li>
</ul>

<p>
  一个常见的玩法是：在电脑上用 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
  可视化编辑一份包含 VLESS、Hysteria2 节点的规则配置，调试通过后导出文件，传到手机给 CMA 使用。两端共享相同的 Meta 内核，配置文件 100% 兼容，真正实现“一次编写，全平台运行”。这也正是 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-%E5%8F%91%E5%B1%95%E5%8F%B2">Clash 发展史</a> 
  中 Clash.Meta 生态所推动的核心愿景。
</p>

<hr>

<h2>9. 常见问题与排错</h2>

<h3>9.1 VLESS / Hysteria2 节点显示“不支持”或无法连接</h3>
<ul>
  <li>确认你使用的是 Clash Meta for Android，而不是原版 Clash for Android。原版内核不支持这些新协议。</li>
  <li>检查节点信息是否填写完整，尤其是 Reality 的公钥、短 ID，以及 Hysteria2 的密码和服务器端口。</li>
  <li>查看 <strong>日志</strong> 页面搜索节点名称，看是否有 TLS 握手失败或认证错误的提示。</li>
</ul>

<h3>9.2 Proxy Provider 节点不更新</h3>
<ul>
  <li>确保 Provider 的 URL 可以正常访问，且返回格式符合 Clash 节点定义。</li>
  <li>在配置中检查 <code>interval</code> 参数，调整更新时间间隔。</li>
  <li>在 <strong>代理</strong> 页面下拉刷新，或手动触发 Provider 更新。</li>
</ul>

<h3>9.3 TUN 模式导致部分应用断网</h3>
<ul>
  <li>TUN 模式需要较高的系统权限，在部分 Android 机型上可能存在兼容性问题。</li>
  <li>尝试在 <strong>设置</strong> 中关闭 TUN 模式，使用传统 VPN 模式（默认），兼容性更广。</li>
</ul>

<h3>9.4 耗电和发热</h3>
<ul>
  <li>CMA 本身对资源的消耗已经较低，但如果长时间运行高强度的 Hysteria2 或 VLESS 连接，仍可能增加电量消耗。</li>
  <li>在不使用代理时，及时断开连接。可在设置中开启“闲置自动断开”功能。</li>
</ul>

<hr>

<h2>10. Clash Meta for Android 与原版 Clash for Android 的详细对比</h2>

<p>为了让选择更清晰，这里把两者的关键差异放在一张表里：</p>

<table>
  <tr>
    <th></th>
    <th>Clash Meta for Android</th>
    <th>Clash for Android (原版)</th>
  </tr>
  <tr>
    <td>内核</td>
    <td>Clash.Meta</td>
    <td>Clash Premium</td>
  </tr>
  <tr>
    <td>VLESS / Reality</td>
    <td>✅ 原生支持</td>
    <td>❌ 不支持</td>
  </tr>
  <tr>
    <td>Hysteria / Hysteria2</td>
    <td>✅ 原生支持</td>
    <td>❌ 不支持</td>
  </tr>
  <tr>
    <td>TUIC</td>
    <td>✅ 支持</td>
    <td>❌ 不支持</td>
  </tr>
  <tr>
    <td>Proxy Provider</td>
    <td>✅ 支持动态节点加载</td>
    <td>❌ 不支持</td>
  </tr>
  <tr>
    <td>WireGuard 出站</td>
    <td>✅ 支持</td>
    <td>❌ 不支持</td>
  </tr>
  <tr>
    <td>规则增强</td>
    <td>GEOSITE、PROCESS-NAME 等</td>
    <td>基础规则集</td>
  </tr>
  <tr>
    <td>配置文件兼容性</td>
    <td>与 Meta 生态客户端互通</td>
    <td>与原版生态客户端互通</td>
  </tr>
  <tr>
    <td>适用人群</td>
    <td>使用新协议机场、追求高级功能的用户</td>
    <td>使用传统协议机场、追求稳定的用户</td>
  </tr>
</table>

<p>
  总结下来：如果你的机场节点中包含了 VLESS、Hysteria2 等类型，或者你需要 Proxy Provider 和 WireGuard 这类高级能力，<strong>Clash Meta for Android</strong> 是必选项。如果机场只提供传统的 SS/Vmess/Trojan，原版 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Android">Clash for Android</a> 
  依然能很好地完成任务。两者的操作逻辑几乎一样，切换成本极低。
</p>

<hr>

<h2>总结</h2>

<blockquote>
  <p><strong>Clash Meta for Android 是面向未来的手机端代理客户端。它以 Clash.Meta 为引擎，原生拥抱 VLESS、Hysteria2 等新协议，并带来 Proxy Provider 和 WireGuard 等进阶玩法，让 Android 设备始终站在代理技术的前沿。</strong></p>
</blockquote>

<p>入门的操作线依然简单：</p>

<pre>
下载 APK → 导入订阅 → 开启规则模式
</pre>

<p>
  完成这三步，你就能立即体验到新协议带来的速度与稳定提升。如果希望进一步发掘 CMA 的全部潜能，可以配合桌面端的 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
  或 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash</a> 
  共同调试配置文件，打造专属于你的全平台分流方案。
</p>

<p align="right">
  <em>—— 下一篇推荐：<a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Nyanpasu">Clash Nyanpasu 使用指南</a>，看另一款 Meta 客户端如何在桌面端玩出花样。</em>
</p>

<hr>

<p align="center" style="color: gray; font-size: 0.9em;">
  本文档由 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows">Clashforwinodws/Clash-for-Winodows</a> 
  社区维护<br>
  页面地址：
  <a href="https://clashforwinodws.github.io/Clash-for-Winodows/">https://clashforwinodws.github.io/Clash-for-Winodows/</a>
</p>