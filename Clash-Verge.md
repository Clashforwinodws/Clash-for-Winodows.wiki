<!-- 
  本文为 Clash Verge 使用指南 
  仓库地址：https://github.com/Clashforwinodws/Clash-for-Winodows
  GitHub Pages：https://clashforwinodws.github.io/Clash-for-Winodows/
  所有内部链接均指向完整的 Wiki URL
-->
<h1 align="center">Clash Verge 使用指南</h1>

<p align="center">
<img width="1024" height="445" alt="image" src="https://github.com/user-attachments/assets/c1d421eb-18e2-48b5-ac01-a7cf2d089a0e" /><br>
  <em>一个干净、轻盈、跨平台的 Clash 桌面客户端，让规则引擎为你而转</em>
</p>

<hr>

<p>
  <strong>Clash Verge</strong> 是一款基于 Tauri 框架构建的跨平台 Clash 图形客户端，覆盖 Windows、macOS 和 Linux。它把 Clash 内核的强大分流能力装进了一个简洁到几乎没有存在感的壳里——极低的内存占用、快速的启动、以及清爽的操作面板，让你几乎忘记后台还有一位高效调度员在默默工作。
</p>

<blockquote>
  <p>
    如果你对代理工具的基础概念还很陌生，请先阅读 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/%E4%BB%80%E4%B9%88%E6%98%AF%E6%9C%BA%E5%9C%BA">什么是“机场”？</a> 
    了解机场、节点、订阅链接的关系。掌握这些之后，Clash Verge 就是你桌面上那架<strong>隐形的飞行调度仪</strong>。
  </p>
</blockquote>

<hr>

<h2>1. Clash Verge 是什么？</h2>

<p>一句话解释：</p>

<blockquote>
  <p><strong>Clash Verge = Tauri 轻量外壳 + Clash 内核 + 直观的配置面板</strong></p>
</blockquote>

<p>
  它本身仍然不提供代理服务，你需要通过<strong>机场订阅链接</strong>或者手动填入节点来给它“喂”航线。一旦节点就位，Clash Verge 就会读取配置文件，根据你设定的规则，把不同应用的流量导向不同节点：国内直连、国外走代理、AI 应用走专属高速线，全部在后台自动完成。
</p>

<p>它的工作方式与其他 Clash 客户端一脉相承：</p>

<pre>
机场节点与规则
      ↓
订阅链接导入
      ↓
Clash 内核解析
      ↓
规则引擎分流
      ↓
流量发往目标节点
      ↓
互联网
</pre>

<hr>

<h2>2. 为什么选择 Clash Verge？</h2>

<p>在桌面端代理工具中，Clash Verge 以“恰到好处的轻量”和“开箱即用的跨平台”获得了大量用户的喜爱：</p>

<h3>2.1 极致轻量，不打扰系统</h3>

<p>
  相比使用 Electron 的 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Windows">Clash for Windows</a>，Clash Verge 基于 <strong>Tauri</strong> 构建。安装包体积更小，后台运行时内存占用极低，启动几乎瞬间完成。对于追求系统清爽、讨厌浏览器内核级臃肿的用户来说，它几乎完美。
</p>

<h3>2.2 原生跨平台，体验一致</h3>

<p>
  无论你用的是 Windows、macOS 还是 Linux，Clash Verge 都提供完全相同的界面和操作逻辑。配合 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash</a> 
  等移动端客户端，你甚至可以在不同设备间复制粘贴配置文件，实现全平台统一规则。
</p>

<h3>2.3 可切换内核，灵活度高</h3>

<p>
  Clash Verge 默认搭载 Clash Premium 内核，但也支持手动替换为 <strong>Clash.Meta 内核</strong>，从而解锁 VLESS、Hysteria2 等新协议。这让它既兼容传统机场，又能通过一个小修改来接入新锐服务商。
</p>

<h3>2.4 配置管理直观</h3>

<p>支持订阅链接自动更新、多机场共存、配置文件的导入导出。内置的文本编辑器带有 YAML 语法高亮，修改规则不再怕缩进错误。</p>

<h3>2.5 开源与社区基础</h3>

<p>
  Clash Verge 是完全开源的项目，曾有活跃的社区贡献。虽然原版目前已处于停止维护状态，但它的社区复兴版本 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
  接过了火炬，继续提供更新和协议支持。对原版用户来说，迁移到 Rev 几乎零成本。
</p>

<hr>

<h2>3. 下载与安装</h2>

<p>Clash Verge 提供 Windows、macOS、Linux 的安装包，均可从 <strong>GitHub Releases</strong> 页面获取：</p>

<ul>
  <li><strong>Windows</strong>：<code>.exe</code> 安装包 或 <code>.msi</code> 安装程序</li>
  <li><strong>macOS</strong>：<code>.dmg</code> 文件（区分 Intel 和 Apple Silicon）</li>
  <li><strong>Linux</strong>：<code>.AppImage</code>、<code>.deb</code>、<code>.rpm</code></li>
</ul>

<p>安装过程极为简单：</p>

<ol>
  <li>下载对应系统的安装包。</li>
  <li>Windows 双击运行；macOS 拖入“应用程序”文件夹；Linux 下赋予执行权限后运行或用包管理器安装。</li>
  <li>首次启动时，macOS 需在「系统设置 - 隐私与安全性」中信任运行，Windows 防火墙需允许网络访问。</li>
</ol>

<p align="center">
<img width="800" height="649" alt="image" src="https://github.com/user-attachments/assets/0ce19297-a663-4ba2-a03b-15ac408fa975" /><br>
  <em>▲ 启动后，你看到的将是一个极其精简的控制面板</em>
</p>

<hr>

<h2>4. 导入机场订阅</h2>

<p>机场订阅是这一切的“燃料”。它通常是一条这样的 URL：</p>

<pre><code>https://your-airport.com/sub?token=abc123&flag=clash</code></pre>

<p>在 Clash Verge 中操作：</p>

<ol>
  <li>点击左侧导航栏的 <strong>订阅</strong> 图标。</li>
  <li>在输入框中粘贴订阅链接，可自定义名称。</li>
  <li>点击 <strong>确定</strong>，应用会立即下载并解析节点。</li>
  <li>随后在 <strong>代理</strong> 页面即可看到全部节点和策略组。</li>
</ol>

<p align="center">
<img width="700" height="400" alt="image" src="https://github.com/user-attachments/assets/9416e92e-d8a7-4c11-9306-e23482cab590" /><br>
  <em>▲ 订阅配置支持设置更新间隔，自动与机场保持同步</em>
</p>

<blockquote>
  <p>
    如果导入报错，不妨先看一下 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    中的订阅排错部分，那里解释了常见的 HTTP 403、链接格式等问题。
  </p>
</blockquote>

<hr>

<h2>5. 界面与核心功能</h2>

<p>Clash Verge 的左侧菜单是整个客户端的指挥中枢，每一项都指向一个核心功能模块：</p>

<h3>5.1 总览</h3>

<p>系统代理的总开关所在地。你可以：</p>
<ul>
  <li>一键开启/关闭 <strong>系统代理</strong>。</li>
  <li>实时查看上传/下载速率、总流量。</li>
  <li>快速切换代理模式：规则、全局、直连。</li>
</ul>

<p align="center">
<img width="800" height="649" alt="image" src="https://github.com/user-attachments/assets/908f0f16-47b1-4d45-a578-6df88d4155c9" /><br>
  <em>▲ 大部分时候，你只需要打开它，选择“规则”，然后忘记它的存在</em>
</p>

<h3>5.2 代理</h3>

<p>节点和策略组的完整列表。每个策略组的类型都清晰标注：手动选择、自动测速（闪电图标）、故障转移。右键点击节点可以测速、查看详情、手动指定策略组成员。</p>

<h3>5.3 规则</h3>

<p>展示当前配置中的分流规则。你可以在图形界面中临时调整策略组选择，也可以进入编辑器直接修改 YAML 代码。</p>

<h3>5.4 日志</h3>

<p>实时滚动显示每一条连接的 DNS 解析、规则匹配、连接结果。当你发现某个网站无法访问时，来这里搜一下域名，立刻知道流量被送到了哪里。</p>

<h3>5.5 连接</h3>

<p>活跃连接列表，支持按速率排序，可以手动终止某个连接。这在排查“什么东西偷偷跑了大量流量”时格外好用。</p>

<h3>5.6 设置</h3>

<p>包含语言、主题（深色/浅色）、内核切换、开机自启、DNS 配置等。你还可以在此处导入/导出完整的配置文件，用于备份或迁移到其他设备。</p>

<hr>

<h2>6. 代理模式详解</h2>

<p>Clash Verge 支持三种经典模式，适用于不同场景：</p>

<table>
  <tr>
    <th>模式</th>
    <th>行为</th>
    <th>适用场景</th>
  </tr>
  <tr>
    <td>规则（Rule）</td>
    <td>按照配置文件内的规则智能分流</td>
    <td>日常使用，推荐</td>
  </tr>
  <tr>
    <td>全局（Global）</td>
    <td>所有流量强行通过代理</td>
    <td>测试节点连通性、全局境外 IP 需求</td>
  </tr>
  <tr>
    <td>直连（Direct）</td>
    <td>所有流量不走代理</td>
    <td>临时关闭代理、内网环境</td>
  </tr>
</table>

<p>
  日常状态下，请保持 <strong>规则模式</strong>。它能让国内网站直连以保障速度，海外服务走代理以保证可达性，你几乎察觉不到代理的存在。
</p>

<hr>

<h2>7. 配置文件：规则的心脏</h2>

<p>
  Clash Verge 使用的 YAML 配置文件与 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Windows">Clash for Windows</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
  完全互通。你可以在内置编辑器中直接查看和修改。
</p>

<p>一个典型的配置结构如下：</p>

<pre><code class="language-yaml">port: 7890
socks-port: 7891
mode: rule
log-level: info

proxies:
  - name: "香港 01"
    type: ss
    server: hk1.example.com
    port: 443
    cipher: aes-256-gcm
    password: "xxxx"

proxy-groups:
  - name: "代理选择"
    type: select
    proxies:
      - "香港 01"
      - "日本 02"
      - "自动测速"

rules:
  - DOMAIN-SUFFIX,openai.com,代理选择
  - GEOIP,CN,DIRECT
  - MATCH,代理选择
</code></pre>

<p>进阶用户可以直接编辑这个文件来实现：</p>
<ul>
  <li>为流媒体（Netflix、Disney+）指定专门的解锁节点。</li>
  <li>为特定进程（如游戏）设置直连规则。</li>
  <li>调整 DNS 配置，使用加密 DNS 防止泄露。</li>
</ul>

<blockquote>
  <p>
    配置文件的语法有一定学习门槛，建议结合 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    逐步掌握。如果遇到缩进错误，Clash Verge 的编辑器会给出提示。
  </p>
</blockquote>

<hr>

<h2>8. Clash Verge 与其他客户端的协同</h2>

<p>得益于 Clash 生态的配置通用标准，你可以在不同客户端之间无缝迁移配置：</p>

<ul>
  <li>
    桌面端其他选择：
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Windows">Clash for Windows</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX">ClashX</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX-Pro">ClashX Pro</a>
  </li>
  <li>
    移动端：
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Android">Clash for Android</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Meta-for-Android">Clash Meta for Android</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash</a>
  </li>
  <li>
    特殊版本：
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Nyanpasu">Clash Nyanpasu</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Party">Clash Party</a>
  </li>
</ul>

<p>
  典型的多端工作流：在 Clash Verge 中精心调整规则，导出配置文件，通过云盘或二维码传输给手机上的 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash</a>，即可让手机拥有完全相同的分流体验。这种一次编写、全平台共享的能力，正是 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-%E5%8F%91%E5%B1%95%E5%8F%B2">Clash 发展史</a> 
  中客户端的共同目标。
</p>

<hr>

<h2>9. 常见问题与排错</h2>

<h3>9.1 开启系统代理后浏览器无法访问网站</h3>
<ul>
  <li>检查 <strong>代理</strong> 页面是否选中了有效节点，延迟是否正常。</li>
  <li>尝试切换到 <strong>全局模式</strong>。如果能上网，说明规则有问题，去 <strong>规则</strong> 页面或日志里排查。</li>
  <li>确认 Windows/macOS 的系统代理设置没有被其他 VPN 软件篡改。</li>
</ul>

<h3>9.2 部分应用（如命令行、UWP）不走代理</h3>
<ul>
  <li>这类应用往往不遵循系统代理设置。Clash Verge 本身未内置 TUN 模式，但可以通过替换为 Clash.Meta 内核并使用 TUN 配置来实现系统级流量接管。</li>
  <li>如果必须使用 TUN 模式，建议直接迁移至 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a>，它原生支持 TUN 模式。</li>
</ul>

<h3>9.3 订阅更新失败</h3>
<ul>
  <li>检查订阅链接是否完整，是否包含 <code>token=</code> 参数。</li>
  <li>在浏览器中直接访问该链接，看能否返回节点文本。</li>
  <li>部分机场对 User-Agent 有限制，可在 Clash Verge 订阅设置中自定义 User-Agent。</li>
</ul>

<h3>9.4 想用 VLESS 或 Hysteria2 节点但不被识别</h3>
<ul>
  <li>Clash Verge 原版默认使用 Clash Premium 内核，不支持这些新协议。</li>
  <li>你可以手动下载 Clash.Meta 内核，替换安装目录下的核心文件，但建议直接使用 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a>，它默认搭载 Meta 内核且长期更新。</li>
</ul>

<hr>

<h2>10. Clash Verge 与 Clash Verge Rev 的关系</h2>

<p>
  <strong>Clash Verge Rev</strong> 是 Clash Verge 的社区复兴版本。在原版停止维护后，社区开发者接手代码库，继续发布更新、适配新协议、修复 Bug。两者的关系可以这样理解：
</p>

<table>
  <tr>
    <th></th>
    <th>Clash Verge (原版)</th>
    <th>Clash Verge Rev</th>
  </tr>
  <tr>
    <td>维护状态</td>
    <td>已停止更新</td>
    <td>活跃维护中</td>
  </tr>
  <tr>
    <td>默认内核</td>
    <td>Clash Premium</td>
    <td>Clash.Meta</td>
  </tr>
  <tr>
    <td>VLESS / Hysteria2</td>
    <td>需手动换内核</td>
    <td>原生支持</td>
  </tr>
  <tr>
    <td>TUN 模式</td>
    <td>需配置</td>
    <td>原生支持</td>
  </tr>
  <tr>
    <td>配置文件</td>
    <td>YAML，兼容 Meta 配置</td>
    <td>YAML，完全兼容</td>
  </tr>
  <tr>
    <td>界面</td>
    <td>Tauri，轻量</td>
    <td>Tauri，更现代的 UI 微调</td>
  </tr>
</table>

<p>
  对于新用户，我们更推荐直接使用 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a>。如果你已经安装了原版 Clash Verge，也无需卸载，两份配置完全互通，随时可以将原版的配置导出，再导入 Rev 继续使用。
</p>

<hr>

<h2>总结</h2>

<blockquote>
  <p><strong>Clash Verge 用最轻量的方式，将 Clash 的强大规则引擎带到了桌面。它曾是跨平台 Clash 客户端的优雅典范，而现在，它的精神在 Clash Verge Rev 中延续。</strong></p>
</blockquote>

<p>无论你选择继续使用原版，还是迁移至 Rev，操作的底线始终不变：</p>

<pre>
下载安装 → 导入机场订阅 → 开启系统代理（规则模式）
</pre>

<p>
  只要完成这三步，你就拥有了一个几乎无感的智能分流网络。至于更深的定制和跨设备联动，这本 Wiki 中的其他客户端指南已经为你铺好了路。
</p>

<p align="right">
  <em>—— 下一篇推荐：<a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev 使用指南</a>，看复兴版本如何把轻量和强大融合到极致。</em>
</p>

<hr>

<p align="center" style="color: gray; font-size: 0.9em;">
  本文档由 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows">Clashforwinodws/Clash-for-Winodows</a> 
  社区维护<br>
  页面地址：
  <a href="https://clashforwinodws.github.io/Clash-for-Winodows/">https://clashforwinodws.github.io/Clash-for-Winodows/</a>
</p>