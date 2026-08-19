<!-- 
  本文为 V2rayU 使用指南 
  仓库地址：https://github.com/Clashforwinodws/Clash-for-Winodows
  GitHub Pages：https://clashforwinodws.github.io/Clash-for-Winodows/
  所有内部链接均指向完整的 Wiki URL
-->
<h1 align="center">V2rayU 使用指南</h1>

<p align="center">
<img width="1024" height="538" alt="image" src="https://github.com/user-attachments/assets/66511cc4-84a5-4d20-b15c-659688aabd48" /><br>
  <em>macOS 菜单栏上的 V2Ray 轻骑兵——不打扰，却始终在线</em>
</p>

<hr>

<p>
  <strong>V2rayU</strong> 是一款专为 macOS 设计的 V2Ray 客户端。它不像 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX">ClashX</a> 
  那样拥有复杂的策略组体系，也不像 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Surge">Surge</a> 
  那样集成了抓包和重写，但它用最朴素的方式完成了代理工具最本质的使命：在菜单栏安静地驻留，用最小的资源占用提供稳定、快速的连接。如果你对 macOS 上的代理客户端感到眼花缭乱，V2rayU 就是那个“刚刚好”的选择——它简单，但绝不简陋。
</p>

<blockquote>
  <p>
    对代理还不太熟悉？请先阅读 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/%E4%BB%80%E4%B9%88%E6%98%AF%E6%9C%BA%E5%9C%BA">什么是“机场”？</a> 
    和 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    建立基础。等你明白了节点、订阅和分流的关系，V2rayU 就是你 Mac 菜单栏上那枚<strong>不声不响，却从不断线的网络哨兵</strong>。
  </p>
</blockquote>

<hr>

<h2>1. V2rayU 是什么？</h2>

<p>一个极简的定义：</p>

<blockquote>
  <p><strong>V2rayU = macOS 原生菜单栏应用 + V2Ray 内核 + 纯粹的代理连接体验</strong></p>
</blockquote>

<p>
  它自身不提供任何代理节点，必须通过<strong>机场订阅链接</strong>、手动添加服务器或扫码来获得“航线”。与 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/v2rayN">v2rayN</a> 
  在 Windows 上的定位类似，V2rayU 专注于 V2Ray 协议本身，没有 Clash 那样的规则策略组，也没有 Surge 那种脚本重写，但它把“连接”这件事做到了极致：启动快、占用低、稳定可靠。
</p>

<p>它的工作流程清晰而直接：</p>

<pre>
机场订阅 / 手动节点
      ↓
导入 V2rayU
      ↓
V2Ray 核心接管
      ↓
按预设模式（全局/PAC/手动）分流
      ↓
目标服务器
</pre>

<hr>

<h2>2. 为什么选择 V2rayU？</h2>

<p>在 macOS 代理客户端层出不穷的今天，V2rayU 依然有一群忠实拥趸，靠的是以下优点：</p>

<h3>2.1 原生菜单栏体验，几乎无感</h3>

<p>
  与 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX">ClashX</a> 
  一样，V2rayU 驻留在 macOS 菜单栏，没有独立的大窗口。点击图标即可展开节点列表、切换模式、管理订阅。对于追求 Dock 栏干净、桌面整洁的用户来说，这种交互方式非常自然。它会安静地待在右上角，只有你需要它时才出现。
</p>

<h3>2.2 专注 V2Ray，协议支持完整</h3>

<p>
  V2rayU 使用原汁原味的 V2Ray 内核，对 V2Ray 系协议的支持非常完善：
</p>
<ul>
  <li>VMess（V2Ray 经典协议）</li>
  <li>VLESS（包括 XTLS-Vision 等新特性，取决于内核版本）</li>
  <li>Trojan</li>
  <li>Shadowsocks</li>
  <li>Socks5 / HTTP 代理</li>
</ul>

<p>虽然它的协议列表不如 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Sing-Box">Sing-Box</a> 
  那样覆盖了 Hysteria2 和 TUIC，但对于绝大多数使用 V2Ray 系节点的用户来说，已经绰绰有余。</p>

<h3>2.3 轻量且稳定</h3>

<p>
  V2rayU 的实现非常精简，没有多余的界面框架，因此启动速度和资源占用都控制得很好。在旧的 MacBook Air 或 Mac mini 上也能流畅运行。它的后台连接极其稳定，很少出现无故断开的问题，适合需要长时间挂机的场景。
</p>

<h3>2.4 支持 PAC 与全局模式，兼顾速度与安全</h3>

<p>
  V2rayU 内置了 PAC 模式（基于代理自动配置脚本），可以根据国内 IP 库自动判断哪些流量走代理、哪些直连。相比全局模式，PAC 模式能大幅提升国内网站的访问速度，同时保持国外服务的可达性。如果你需要更精细的按域名分流，可以和 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX-Pro">ClashX Pro</a> 
  配合使用。
</p>

<h3>2.5 开源免费，维护持续</h3>

<p>V2rayU 是开源项目，代码托管在 GitHub，社区开发者持续维护。用户可以免费使用全部功能，无需付费或订阅。</p>

<hr>

<h2>3. 下载与安装</h2>

<p>
  V2rayU 的安装包通常以 <code>.dmg</code> 格式发布，你可以在其官方 GitHub 仓库找到，或者通过我们维护的资源页面统一获取：
</p>

<p align="center">
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/releases" target="_blank">
    <strong>📦 Clashforwinodws 官方 Releases 页面</strong>
  </a>
</p>

<p style="text-align: center; color: gray;">
  ▲ 该页面汇总了本 Wiki 涉及的多款客户端资源。在 Releases 列表中找到 <code>V2rayU</code> 开头的 <code>.dmg</code> 文件下载即可（如果没有，可前往 V2rayU 的原作者仓库获取）。
</p>

<p>安装步骤：</p>
<ol>
  <li>下载 <code>.dmg</code> 文件，打开后将 V2rayU 图标拖入「应用程序」文件夹。</li>
  <li>首次启动时，macOS 会弹出安全提示，前往「系统设置 - 隐私与安全性」中点击「仍要打开」。</li>
  <li>启动后，菜单栏右上角会出现 V2rayU 的图标（通常是一个飞机或 V 字图标），点击即可展开菜单。</li>
</ol>

<p align="center">
 <img width="231" height="219" alt="image" src="https://github.com/user-attachments/assets/f794a800-39ee-4e50-9500-c3f23020b19f" /><br>
  <em>▲ 菜单栏上的小图标，就是你与 V2rayU 的全部交互入口</em>
</p>

<hr>

<h2>4. 导入机场订阅</h2>

<p>机场提供的 V2Ray 订阅链接是批量添加节点的标准方式：</p>

<pre><code>https://your-airport.com/sub?target=v2ray&token=xxxx</code></pre>

<p>在 V2rayU 中操作：</p>
<ol>
  <li>点击菜单栏图标，选择 <strong>订阅</strong> → <strong>订阅设置</strong>。</li>
  <li>在弹出窗口中点击“添加”，粘贴订阅链接，可自定义备注名称。</li>
  <li>点击“确定”后，回到菜单栏图标，选择 <strong>订阅</strong> → <strong>更新订阅</strong>。</li>
  <li>节点更新完毕后，在菜单栏的服务器列表中即可看到所有节点。</li>
</ol>

<p align="center">
 <img width="597" height="566" alt="image" src="https://github.com/user-attachments/assets/debbf3d3-406d-4f9d-bfff-165d1a1970b3" /><br>
  <em>▲ 订阅管理窗口简洁明了，支持多机场共存</em>
</p>

<blockquote>
  <p>
    如果订阅下载失败，请参考 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    中的订阅排错部分，关于 User-Agent 和链接格式的解决方法在 V2rayU 中同样适用。
  </p>
</blockquote>

<hr>

<h2>5. 界面与核心功能</h2>

<p>V2rayU 的所有功能都集成在菜单栏图标的下拉菜单中，没有独立的主窗口。菜单结构如下：</p>

<h3>5.1 服务器列表</h3>
<p>菜单顶部是所有节点的列表，按导入顺序或延迟排序。每个节点前面有一个圆点，绿色代表当前选中，灰色代表未选中。点击节点名称即可切换，同时该节点会被设为活动服务器。</p>

<h3>5.2 模式切换</h3>
<p>菜单中部提供了三种代理模式的快速切换：</p>
<ul>
  <li><strong>全局模式</strong>：所有流量走代理。</li>
  <li><strong>PAC 模式</strong>：国内直连，国外走代理（推荐）。</li>
  <li><strong>手动模式</strong>：只使用系统代理设置，不自动分流。</li>
</ul>

<h3>5.3 订阅管理</h3>
<p>通过菜单可以快速更新订阅、添加新订阅、删除旧订阅。订阅更新时，菜单栏图标会显示旋转动画。</p>

<h3>5.4 设置</h3>
<p>点击菜单底部的“设置”进入偏好设置，可调整：</p>
<ul>
  <li><strong>本地端口</strong>：HTTP/SOCKS5 代理端口。</li>
  <li><strong>开机自启</strong>：是否随系统启动。</li>
  <li><strong>自动更新订阅</strong>：设置定时更新间隔。</li>
  <li><strong>协议与传输配置</strong>：手动添加节点时的详细参数。</li>
</ul>

<h3>5.5 日志</h3>
<p>菜单中提供“查看日志”选项，可以打开实时日志窗口，查看连接过程中的详细信息，用于排查问题。</p>

<hr>

<h2>6. 代理模式详解</h2>

<table>
  <tr>
    <th>模式</th>
    <th>行为</th>
    <th>适用场景</th>
  </tr>
  <tr>
    <td>全局模式</td>
    <td>所有流量走代理</td>
    <td>需要统一 IP、测试节点</td>
  </tr>
  <tr>
    <td>PAC 模式</td>
    <td>国内 IP 直连，境外 IP 走代理</td>
    <td>日常使用，最推荐</td>
  </tr>
  <tr>
    <td>手动模式</td>
    <td>仅设置系统代理，不做自动分流</td>
    <td>需要精细控制时（可搭配其他工具）</td>
  </tr>
</table>

<p>
  绝大多数情况下，保持 <strong>PAC 模式</strong> 就能获得很好的平衡：国内网站如淘宝、B站直连，速度快；国外网站如 Google、GitHub 走代理，稳定可达。如果你需要按域名或应用进行更精细的分流，可以搭配 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX-Pro">ClashX Pro</a> 
  的规则引擎使用。
</p>

<hr>

<h2>7. 配置与兼容性</h2>

<p>
  V2rayU 使用 V2Ray 核心的标准 JSON 配置格式，与 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/v2rayN">v2rayN</a> 
  的节点定义部分互通。你可以将 v2rayN 导出的节点链接（vmess://、vless:// 等）直接粘贴到 V2rayU 中导入，或者通过二维码扫描功能添加节点。反过来，V2rayU 的节点也可以导出为链接，在其他 V2Ray 生态客户端中使用。
</p>

<p>一个典型的 VMess 节点链接示例：</p>

<pre><code>vmess://eyJ2IjoiMiIsInBzIjoi5L+u5a6a6IqC54K5Iiw...
</code></pre>

<p>
  在 V2rayU 中，你可以直接从剪贴板导入这样的链接，无需手动填写任何字段。如果你有 Clash 配置想要转换为 V2Ray 节点，可以使用在线转换工具或参考 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
  中的转换部分。
</p>

<hr>

<h2>8. V2rayU 与其他客户端的协同</h2>

<p>
  V2rayU 虽然专注于 V2Ray 协议，但它与 Clash 生态的配合非常自然：
</p>

<ul>
  <li>你可以在 Mac 上用 V2rayU 作为日常轻量连接器，同时在 iPhone 上使用 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Quantumult-X">Quantumult X</a> 
    或 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Surge">Surge</a> 
    作为移动端主力，通过同一份机场订阅保持节点同步。</li>
  <li>如果你需要复杂的规则分流和重写功能，可以使用 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX-Pro">ClashX Pro</a> 
    作为主力，而用 V2rayU 作为备用或快速测试工具。</li>
  <li>在 Windows 上，你还可以使用 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/v2rayN">v2rayN</a> 或 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/WinXray">WinXray</a>，这些工具与 V2rayU 的节点格式兼容，可以互相导入导出。</li>
</ul>

<p>
  其他可搭配的客户端还包括 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Sing-Box">Sing-Box</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Hiddify-Next">Hiddify Next</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/karing">karing</a> 等。
  这种多工具协同的自由，正是 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-%E5%8F%91%E5%B1%95%E5%8F%B2">Clash 发展史</a> 
  中开放生态带来的红利。
</p>

<hr>

<h2>9. 常见问题与排错</h2>

<h3>9.1 开启后浏览器无法访问网站</h3>
<ul>
  <li>确认菜单栏中已选中有效节点（节点前有绿点）。</li>
  <li>尝试切换到 <strong>全局模式</strong>，如果能上网则说明 PAC 规则需要更新。</li>
  <li>检查系统代理设置是否被其他 VPN 软件篡改。</li>
</ul>

<h3>9.2 订阅更新失败</h3>
<ul>
  <li>检查订阅链接是否完整，是否包含 <code>token=</code> 参数。</li>
  <li>在浏览器中直接打开链接，确认能返回节点文本。</li>
  <li>部分机场对 User-Agent 有限制，可在 V2rayU 设置中自定义 UA。</li>
</ul>

<h3>9.3 部分应用（如终端）不走代理</h3>
<ul>
  <li>macOS 的终端默认不遵循系统代理。你可以在终端中手动设置环境变量：<code>export https_proxy=http://127.0.0.1:1087</code>。</li>
  <li>V2rayU 的本地端口默认可能是 1087（HTTP）和 1086（SOCKS5），请以设置中为准。</li>
</ul>

<h3>9.4 如何彻底卸载 V2rayU？</h3>
<ul>
  <li>将「应用程序」文件夹中的 V2rayU 拖入废纸篓，然后删除 <code>~/Library/Application Support/V2rayU</code> 目录即可。</li>
</ul>

<hr>

<h2>10. V2rayU 与 macOS 上其他代理客户端的对比</h2>

<table>
  <tr>
    <th></th>
    <th>V2rayU</th>
    <th>ClashX</th>
    <th>ClashX Pro</th>
  </tr>
  <tr>
    <td>内核</td>
    <td>V2Ray</td>
    <td>Clash Premium</td>
    <td>Clash.Meta</td>
  </tr>
  <tr>
    <td>协议支持</td>
    <td>VMess, VLESS, Trojan, SS 等</td>
    <td>SS, VMess, Trojan 等（Premium 内核）</td>
    <td>VLESS, Hysteria2, TUIC 等 Meta 全协议</td>
  </tr>
  <tr>
    <td>规则引擎</td>
    <td>PAC / 全局 / 手动</td>
    <td>完整 Clash 规则引擎</td>
    <td>完整 Clash.Meta 规则引擎 + TUN</td>
  </tr>
  <tr>
    <td>交互方式</td>
    <td>纯菜单栏</td>
    <td>纯菜单栏</td>
    <td>菜单栏 + 可选仪表板</td>
  </tr>
  <tr>
    <td>适合用户</td>
    <td>使用 V2Ray 节点、追求轻量稳定的用户</td>
    <td>传统 Clash 用户、喜欢菜单栏操作</td>
    <td>需要新协议和完整系统接管的专业用户</td>
  </tr>
</table>

<p>
  如果你主要使用 VLESS 或 VMess 节点，且不需要复杂的规则策略，V2rayU 是 macOS 上最省心的选择。如果你已经深度使用 Clash 生态，并且需要一套规则同时管理多个机场和自建节点，那么 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX-Pro">ClashX Pro</a> 
  会更合适。两者可以共存，按需切换。
</p>

<hr>

<h2>总结</h2>

<blockquote>
  <p><strong>V2rayU 是 macOS 上那把低调而锋利的 V2Ray 军刀。它没有华丽的外壳，也没有繁复的功能，却用最纯粹的方式解决了最核心的需求：稳定、快速、安静地连接你需要的网络。</strong></p>
</blockquote>

<p>开始使用 V2rayU 只需三步：</p>

<pre>
下载 .dmg 安装 → 导入机场订阅 → 菜单栏选择节点，点击开启
</pre>

<p>
  之后，它就会一直待在右上角，像 macOS 自带的功能一样默默工作。如果你想探索更丰富的分流规则或协议支持，本 Wiki 中的其他客户端指南会为你打开更大的世界。
</p>

<p align="right">
  <em>—— 下一篇推荐：<a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/WinXray">WinXray 使用指南</a>，看 Windows 平台如何用同样纯粹的方式完成一键代理。</em>
</p>

<hr>

<p align="center" style="color: gray; font-size: 0.9em;">
  本文档由 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows">Clashforwinodws/Clash-for-Winodows</a> 
  社区维护<br>
  页面地址：
  <a href="https://clashforwinodws.github.io/Clash-for-Winodows/">https://clashforwinodws.github.io/Clash-for-Winodows/</a>
</p>