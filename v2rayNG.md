<!-- 
  本文为 v2rayNG 使用指南 
  仓库地址：https://github.com/Clashforwinodws/Clash-for-Winodows
  GitHub Pages：https://clashforwinodws.github.io/Clash-for-Winodows/
  所有内部链接均指向完整的 Wiki URL
-->
<h1 align="center">v2rayNG 使用指南</h1>

<p align="center">
<img width="1200" height="630" alt="image" src="https://github.com/user-attachments/assets/ed6a0f3b-78fd-494b-8485-04faa66958c0" /><br>
  <em>Android 上最老练的 V2Ray 掌舵者——把 Xray 和 VLESS 的力量浓缩在指尖</em>
</p>

<hr>

<p>
  <strong>v2rayNG</strong> 是 Android 平台上历史最久、装机量最大的 V2Ray/Xray 图形客户端。它没有 Clash 那般复杂的规则引擎，也不像 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Android">Clash for Android</a> 
  那样强调策略组与可视化分流，但正是这份专注于“连接”本身的纯粹，让它在全球拥有千万级用户。无论是机场的 VMess 节点、自建的 VLESS+Reality 服务器，还是最新的 Xray 核心，v2rayNG 都能用最小的资源占用和最少的设置步骤让你立刻上线。
</p>

<blockquote>
  <p>
    对代理还不熟悉？请先阅读 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/%E4%BB%80%E4%B9%88%E6%98%AF%E6%9C%BA%E5%9C%BA">什么是“机场”？</a> 
    建立基础。等你明白了节点和订阅的关系，v2rayNG 就是你口袋里那枚<strong>任何时候都不会失灵的领航芯片</strong>。
  </p>
</blockquote>

<hr>

<h2>1. v2rayNG 是什么？</h2>

<p>一个最直接的定义：</p>

<blockquote>
  <p><strong>v2rayNG = Android 原生界面 + V2Ray/Xray 内核 + 极致的轻量与兼容性</strong></p>
</blockquote>

<p>
  它自己不创造代理节点，必须通过<strong>机场订阅链接</strong>、手动填写服务器信息或扫描二维码来获取航线。和 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Meta-for-Android">Clash Meta for Android</a> 
  的“规则控”风格不同，v2rayNG 走的是“只要连上就行”的实用路线。它的主界面就是一张服务器列表，点一下即可连接。没有策略组，没有规则编辑器，没有日志级别的选项——正是这种克制，让它成为了 Android 上最稳定的代理工具之一。
</p>

<p>数据流向极其简单：</p>

<pre>
机场订阅 / 二维码 / 手动节点
      ↓
导入 v2rayNG
      ↓
V2Ray/Xray 核心接管
      ↓
按路由规则或全局转发流量
      ↓
目标服务器
</pre>

<hr>

<h2>2. 为什么选择 v2rayNG？</h2>

<p>在 Android 代理客户端百花齐放的今天，v2rayNG 依然拥有不可动摇的地位：</p>

<h3>2.1 对 V2Ray/Xray 协议的完整支持</h3>

<p>
  v2rayNG 的核心可以自由切换为 V2Ray 或 Xray，对协议的支持广度和深度都堪称满分：
</p>
<ul>
  <li>VMess（V2Ray 经典协议）</li>
  <li>VLESS + XTLS-Vision + Reality</li>
  <li>Trojan</li>
  <li>Shadowsocks / ShadowsocksR</li>
  <li>Socks5 / HTTP 代理</li>
</ul>

<p>这意味着无论是 2019 年的旧机场，还是 2026 年最新的 Reality 自建节点，v2rayNG 都能连接。它不像 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Android">Clash for Android</a> 
  那样受限于 Clash Premium 的协议列表，也不需要像 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Meta-for-Android">Clash Meta for Android</a> 
  那样依赖 mihomo 内核的更新——V2Ray 和 Xray 内核本身对协议的跟进速度是业界最快的。</p>

<h3>2.2 极致的轻量与稳定</h3>

<p>
  v2rayNG 的安装包体积很小，运行时内存占用极低，在老旧 Android 设备或配置不高的电视盒子上也能流畅运行。它的后台常驻连接异常稳定，很少出现无故断开的情况。这份稳定性来自多年的代码沉淀和数百万用户的实际验证。
</p>

<h3>2.3 订阅与二维码，导入方式灵活</h3>

<p>除了标准的订阅链接，v2rayNG 还支持扫描屏幕上的二维码来添加节点（这是自建节点常用的分享方式），以及从剪贴板直接导入。你在 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/v2rayN">v2rayN</a> 
  桌面端生成的分享二维码，v2rayNG 扫一下就能把节点搬到手机上。</p>

<h3>2.4 路由与分应用代理，够用且精准</h3>

<p>
  虽然 v2rayNG 没有 Clash 那种复杂的规则引擎，但它内置了基于域名和 IP 的路由规则，支持预设的“绕过大陆”“全局模式”等策略。在 Android 上，它还支持<strong>分应用代理</strong>：你可以指定哪些 App 走代理、哪些直连，这对于需要同时使用国内和国外应用的用户非常实用。
</p>

<h3>2.5 开源且维护活跃</h3>

<p>v2rayNG 是完全开源的项目，由 2dust 维护，更新频繁。每当 V2Ray/Xray 核心发布新版本，v2rayNG 通常会在第一时间跟进。</p>

<hr>

<h2>3. 下载与安装</h2>

<p>
  v2rayNG 的 APK 安装包主要通过 GitHub 官方 Releases 发布，同时也上架了 Google Play。你可以通过以下两种方式安全获取：
</p>

<ul>
  <li><strong>Google Play</strong>：搜索 “v2rayNG” 安装（需使用支持 Play 商店的网络环境）。</li>
  <li><strong>GitHub 官方仓库</strong>：访问 <code>github.com/2dust/v2rayNG/releases</code> 下载最新 APK。</li>
</ul>

<p>
  如果你在寻找包含更多客户端的统一资源入口，也可以收藏我们维护的 Releases 页面，那里汇集了本 Wiki 提及的多款工具的最新版本：
</p>

<p align="center">
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/releases" target="_blank">
    <strong>📦 Clashforwinodws 官方 Releases 页面</strong>
  </a>
</p>

<p style="text-align: center; color: gray;">
  ▲ 该页面整理了大量代理客户端的安装包，你可以在其中找到 v2rayNG 的最新 APK 以及其他平台的配套工具（如 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/v2rayN">v2rayN</a> 桌面版）。
</p>

<p>安装步骤：</p>
<ol>
  <li>下载 APK 文件到手机。</li>
  <li>在 Android 设置中允许“安装未知来源应用”。</li>
  <li>点击 APK 完成安装，桌面出现 v2rayNG 图标。</li>
</ol>

<p align="center">
<img width="1200" height="800" alt="image" src="https://github.com/user-attachments/assets/85c40fea-94a1-47a2-9ba5-9589b6b87530" /><br>
  <em>▲ 首次打开 v2rayNG，简洁的服务器列表就是你的全部操作中心</em>
</p>

<hr>

<h2>4. 导入机场订阅</h2>

<p>机场提供的 V2Ray 订阅链接是批量添加节点最便捷的方式：</p>

<pre><code>https://your-airport.com/sub?target=v2ray&token=xxxx</code></pre>

<p>在 v2rayNG 中操作：</p>
<ol>
  <li>点击左上角的三条横线菜单，选择 <strong>订阅设置</strong>。</li>
  <li>点击右上角“+”，粘贴订阅链接并备注名称。</li>
  <li>返回主界面，再次打开菜单，选择 <strong>更新订阅</strong>。</li>
  <li>更新完成后，所有节点会自动出现在服务器列表中。</li>
</ol>

<p align="center">
<img width="1442" height="1614" alt="image" src="https://github.com/user-attachments/assets/2bcbd8f2-f7b7-4a72-9a36-f9bb288b73db" /><br>
  <em>▲ 订阅更新时，进度条会实时显示下载情况</em>
</p>

<blockquote>
  <p>
    导入失败？请参考 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    中的订阅排错部分，关于 User-Agent 和链接格式的解决方法在 v2rayNG 中同样适用。
  </p>
</blockquote>

<hr>

<h2>5. 界面与核心功能</h2>

<p>v2rayNG 的界面极其朴素，所有功能都在三个主要区域：</p>

<h3>5.1 服务器列表</h3>
<p>这是你 99% 时间面对的地方。每个节点显示名称、地址和实时延迟（需手动测试）。长按节点可以测速、编辑、复制、导出二维码，或将其设置为“家”节点（优先连接）。右下角的“+”按钮支持手动添加 VMess、VLESS、Trojan、Shadowsocks 等类型的节点。</p>

<h3>5.2 侧边栏菜单</h3>
<p>点击左上角菜单图标展开：</p>
<ul>
  <li><strong>订阅设置</strong>：管理机场订阅，手动更新。</li>
  <li><strong>路由设置</strong>：配置分流规则，预置“绕过局域网和大陆”“全局”等。</li>
  <li><strong>设置</strong>：核心切换（V2Ray/Xray）、本地端口、分应用代理、UDP 转发等。</li>
  <li><strong>日志</strong>：实时查看核心输出，排查连接问题。</li>
</ul>

<h3>5.3 连接面板</h3>
<p>点击主界面底部的纸飞机图标即可连接。连接成功后，图标变绿，状态栏出现 VPN 钥匙。再次点击断开。顶部的速率指示器会显示实时上传/下载速度。</p>

<hr>

<h2>6. 代理模式与路由</h2>

<p>v2rayNG 提供几种预设路由策略，通过侧边栏快速切换：</p>

<table>
  <tr>
    <th>模式</th>
    <th>行为</th>
    <th>适用场景</th>
  </tr>
  <tr>
    <td>全局模式</td>
    <td>所有流量走代理</td>
    <td>需要统一 IP</td>
  </tr>
  <tr>
    <td>绕过大陆</td>
    <td>国内 IP 直连，境外 IP 走代理</td>
    <td>日常使用，推荐</td>
  </tr>
  <tr>
    <td>绕过局域网和大陆</td>
    <td>同上，且局域网地址不走代理</td>
    <td>有 NAS 或内网服务时</td>
  </tr>
  <tr>
    <td>自定义规则</td>
    <td>手动定义域名/IP 直连或代理列表</td>
    <td>需要精确控制时</td>
  </tr>
</table>

<p>
  对于大多数用户，<strong>“绕过局域网和大陆”</strong>是最省心的选择。如果你需要更精细的分流——比如不同应用走不同节点，可以在设置中开启“分应用代理”，然后为每个 App 勾选“代理”或“直连”。
</p>

<hr>

<h2>7. 配置与核心切换</h2>

<p>
  v2rayNG 本身使用 V2Ray/Xray 标准的 JSON 配置文件，不兼容 Clash YAML。但你可以将 Clash 节点手动转换为 V2Ray 格式后添加。在设置中，你可以选择使用 <strong>V2Ray</strong> 还是 <strong>Xray</strong> 核心——如果你需要 Reality 或 XTLS-Vision 等较新特性，推荐切换到 Xray 核心。
</p>

<p>一个典型的 VLESS+Reality 手动配置示例（v2rayNG 的分享格式通常是 vmess:// 或 vless:// 链接）：</p>

<pre><code>vless://your-uuid@jp.example.com:443?encryption=none&flow=xtls-rprx-vision&security=reality&sni=www.apple.com&fp=chrome&pbk=xxxx&sid=yyyy#日本-Reality
</code></pre>

<p>你只需复制这样的链接，然后在 v2rayNG 中点击“从剪贴板导入”即可自动解析。</p>

<blockquote>
  <p>
    想了解更多关于配置文件转换的内容？请阅读 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    中的相关章节。
  </p>
</blockquote>

<hr>

<h2>8. v2rayNG 与其他客户端的协同</h2>

<p>
  v2rayNG 是 V2Ray 生态在 Android 上的完美一环，它可以与桌面端的 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/v2rayN">v2rayN</a> 
  无缝配合。你在 Windows 上通过 v2rayN 创建的节点二维码，v2rayNG 扫一下即可导入。同时，它也能和 Clash 生态共存：
</p>
<ul>
  <li>用 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
    管理复杂的规则和策略组，用 v2rayNG 作为纯粹的连接器测试单个节点的稳定性。</li>
  <li>在 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Android">Clash for Android</a> 
    无法正常连接某个 V2Ray 节点时，切换到 v2rayNG 可以快速判断是客户端问题还是节点问题。</li>
</ul>

<p>
  其他可与之配合的客户端还包括 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Sing-Box">Sing-Box</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Hiddify-Next">Hiddify Next</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/karing">karing</a> 等。
  这种多工具协同的自由，正是 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-%E5%8F%91%E5%B1%95%E5%8F%B2">Clash 发展史</a> 
  所描绘的代理生态繁荣图景。
</p>

<hr>

<h2>9. 常见问题与排错</h2>

<h3>9.1 连接后提示“context deadline exceeded”</h3>
<ul>
  <li>节点地址或端口填写错误，或节点已失效。使用“测试真实延迟”功能确认节点是否可达。</li>
  <li>尝试切换核心（V2Ray 与 Xray 之间切换），部分旧节点可能不兼容新核心。</li>
</ul>

<h3>9.2 订阅更新后节点数量变少</h3>
<ul>
  <li>机场可能清理了失效节点，或订阅链接中的过滤参数改变了。检查订阅链接是否完整。</li>
  <li>在订阅设置中，尝试更换 User-Agent 为 <code>v2rayNG/1.0</code> 或留空。</li>
</ul>

<h3>9.3 开启分应用代理后，某些应用仍然不走代理</h3>
<ul>
  <li>部分应用会绕过 VPN 接口，这是 Android 系统的限制。可以尝试在 v2rayNG 的设置中开启“绕过局域网”并调整路由规则。</li>
</ul>

<h3>9.4 如何在手机和电脑之间快速共享节点？</h3>
<ul>
  <li>在 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/v2rayN">v2rayN</a> 
    中右键节点选择“导出为二维码”，然后用 v2rayNG 的“扫一扫”功能直接导入。</li>
</ul>

<hr>

<h2>10. v2rayNG 与其他 Android 代理客户端的对比</h2>

<table>
  <tr>
    <th></th>
    <th>v2rayNG</th>
    <th>Clash for Android</th>
    <th>Clash Meta for Android</th>
  </tr>
  <tr>
    <td>内核</td>
    <td>V2Ray / Xray 可切换</td>
    <td>Clash Premium</td>
    <td>Clash.Meta (mihomo)</td>
  </tr>
  <tr>
    <td>协议支持</td>
    <td>VMess, VLESS, Trojan, SS, Reality 等</td>
    <td>SS, VMess, Trojan 等（限 Premium 内核）</td>
    <td>VLESS, Hysteria2, TUIC 等 Meta 全协议</td>
  </tr>
  <tr>
    <td>规则引擎</td>
    <td>基础路由 + 分应用代理</td>
    <td>完整 Clash 规则引擎</td>
    <td>完整 Clash.Meta 规则引擎</td>
  </tr>
  <tr>
    <td>界面风格</td>
    <td>极简列表，操作直接</td>
    <td>标签页式，策略组可视化</td>
    <td>与原版类似，协议标识更清晰</td>
  </tr>
  <tr>
    <td>适合用户</td>
    <td>追求连接稳定、轻量、使用 V2Ray/Xray 节点的用户</td>
    <td>喜欢规则分流、订阅管理直观的 Clash 用户</td>
    <td>需要新协议且希望精细分流的高级用户</td>
  </tr>
</table>

<p>
  如果你主要使用 VLESS 或 Trojan 节点，且不需要复杂的策略组，v2rayNG 是 Android 上最稳妥的选择。如果你已经有一套精心编写的 Clash 规则，并希望手机也沿用，那么 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Meta-for-Android">Clash Meta for Android</a> 
  会更契合。两者安装包都不大，完全可以同时安装，根据场景切换。
</p>

<hr>

<h2>总结</h2>

<blockquote>
  <p><strong>v2rayNG 是 Android 上历经考验的代理常青树。它不追花哨的功能，只是用最纯粹的方式把 V2Ray 和 Xray 的能力带到手机上，让你在任何网络环境下都能稳定连接。对于喜欢“一击即连”的用户，它几乎就是答案本身。</strong></p>
</blockquote>

<p>上手 v2rayNG 只需三步：</p>

<pre>
从 GitHub 或 Google Play 下载 APK → 导入订阅或扫描二维码 → 点击纸飞机图标连接
</pre>

<p>
  连接建立后，它会在状态栏安静守护你的网络。想搭配其他平台使用？本 Wiki 中的 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/v2rayN">v2rayN 使用指南</a> 
  和 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev 使用指南</a> 
  已为你备好了桌面端的完美搭档。
</p>

<p align="right">
  <em>—— 下一篇推荐：<a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Sing-Box">Sing-Box 使用指南</a>，探索如何用一个核心同时驱动客户端与服务端。</em>
</p>

<hr>

<p align="center" style="color: gray; font-size: 0.9em;">
  本文档由 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows">Clashforwinodws/Clash-for-Winodows</a> 
  社区维护<br>
  页面地址：
  <a href="https://clashforwinodws.github.io/Clash-for-Winodows/">https://clashforwinodws.github.io/Clash-for-Winodows/</a>
</p>