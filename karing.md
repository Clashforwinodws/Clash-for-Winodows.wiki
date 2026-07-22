<!-- 
  本文为 karing 使用指南 
  仓库地址：https://github.com/Clashforwinodws/Clash-for-Winodows
  GitHub Pages：https://clashforwinodws.github.io/Clash-for-Winodows/
  所有内部链接均指向完整的 Wiki URL
-->
<h1 align="center">karing 使用指南</h1>

<p align="center">
<img width="1024" height="538" alt="image" src="https://github.com/user-attachments/assets/38298cac-dfdc-41c7-88d6-8816e0ed68de" /><br>
  <em>连接，本该如此简单——一款为速度与直觉而生的全平台代理伙伴</em>
</p>

<hr>

<p>
  <strong>karing</strong> 是一款将“直觉操作”刻进设计基因的跨平台代理客户端。它没有堆砌密密麻麻的开关，也不要求你理解什么是 TUN 或策略组——在 karing 的世界里，导入订阅、点击连接、然后忘记它的存在，就是全部使用哲学。但这并不代表它功能单薄：在极简的界面之下，它同时兼容 Clash 配置与通用订阅格式，支持主流的 SS、V2Ray、Trojan 等协议，并在移动端与桌面端都保持着惊人的启动速度和连接稳定性。
</p>

<blockquote>
  <p>
    对代理还不太熟悉？请先阅读 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/%E4%BB%80%E4%B9%88%E6%98%AF%E6%9C%BA%E5%9C%BA">什么是“机场”？</a> 
    打下基础。等你理解了机场与客户端的关系，karing 就是你身边那个<strong>不需说明书就能上手的领航员</strong>。
  </p>
</blockquote>

<hr>

<h2>1. karing 是什么？</h2>

<p>一句话讲透：</p>

<blockquote>
  <p><strong>karing = 直觉级交互设计 + 稳定兼容的内核 + 全平台覆盖的轻量代理工具</strong></p>
</blockquote>

<p>
  它自己不产生任何代理节点，依然需要<strong>机场订阅链接</strong>或手动输入服务器信息来获得航线。和 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 的全能、<a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Mi">Clash Mi</a> 的极简都不同，karing 追求的是“首次使用就能上手”的流畅感：没有复杂的前置设置，没有需要翻阅文档才能理解的术语，打开应用后的第一个画面就会引导你完成订阅导入，然后直接进入“保护中”的状态。
</p>

<p>数据流向一如既往的清晰：</p>

<pre>
机场订阅 / 手动节点
      ↓
导入 karing
      ↓
内置引擎解析与连接
      ↓
自动分流或全局代理
      ↓
目标服务器
</pre>

<hr>

<h2>2. 为什么选择 karing？</h2>

<p>在客户端选择极其丰富的今天，karing 用这几个理由赢得了一批忠实用户：</p>

<h3>2.1 首次使用的引导像聊天一样自然</h3>

<p>
  karing 抛弃了传统客户端“先填一堆设置才能用”的模式。首次打开时，一个对话式的引导会问你“是否拥有机场订阅链接？”，你只需粘贴，它便自动完成识别、下载、测速和连接。如果你完全没有订阅，它甚至提供一键获取免费试用节点的入口（视版本和地区而定）。这种体验让新手在几分钟内就能享受代理，而不是先花半小时看教程。
</p>

<h3>2.2 智能模式切换，不打扰你的日常</h3>

<p>
  karing 有一个独特的“智能路由”模式，它会根据你当前连接的网络环境（家庭 Wi-Fi、公司网络、移动数据）自动切换代理策略。比如在家时自动走代理，到公司后自动切换为仅海外流量代理，连接公共 Wi-Fi 时则强制全局加密。这一切都无需每次手动调整，设定一次即永久生效。
</p>

<h3>2.3 为移动端深度优化</h3>

<p>
  虽然 karing 同时提供桌面版，但它在 iOS 和 Android 上的表现尤其出色。电池消耗经过严格调优，后台常驻时几乎不增加待机耗电。Android 上支持分应用代理，你可以单独指定哪些 App 走代理、哪些直连，而 iOS 上则利用 Network Extension 实现了类似“始终在线”的稳定连接。
</p>

<h3>2.4 协议兼容广泛，机场通吃</h3>

<p>
  karing 兼容 Clash 订阅格式，也支持 V2Ray 标准的订阅链接。它能识别并连接的协议包括：
</p>
<ul>
  <li>Shadowsocks (SS)</li>
  <li>VMess</li>
  <li>Trojan</li>
  <li>V2Ray</li>
  <li>Socks5 / HTTP 代理</li>
</ul>

<p>虽然协议列表不像 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX-Pro">ClashX Pro</a> 或 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Hiddify-Next">Hiddify Next</a> 那样覆盖了最前沿的 Reality 和 Hysteria2，但对于市面上绝大多数的机场和自建节点，karing 的兼容性已经绰绰有余。</p>

<h3>2.5 跨平台且云同步</h3>

<p>
  karing 提供 iOS、Android、Windows、macOS 版本，且通过你的账号（可选）可以在设备间同步订阅和规则。在手机上添加的机场订阅，电脑端打开 karing 后会自动出现，反之亦然。这让多设备用户彻底告别了“每台设备粘贴一遍链接”的繁琐。
</p>

<hr>

<h2>3. 下载与安装</h2>

<p>
  karing 的所有安装包都通过 GitHub 官方渠道发布，确保你下载到的每一个文件都安全可靠。你可以通过以下地址找到各平台的最新版本：
</p>

<p align="center">
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/releases" target="_blank">
    <strong>📦 karing 官方 Releases 页面</strong>
  </a>
</p>

<p style="text-align: center; color: gray;">
  ▲ 在 Releases 列表中找到以 <code>karing</code> 开头的文件。iOS 用户可通过 TestFlight 链接加入测试（见 Release 说明），Android 用户下载 <code>.apk</code>，桌面端选择对应系统的 <code>.exe</code> 或 <code>.dmg</code>。
</p>

<p>各平台安装提醒：</p>

<ul>
  <li><strong>Android</strong>：下载 APK 后，允许“安装未知来源应用”，部分手机需关闭“纯净模式”或“安全守护”。</li>
  <li><strong>iOS</strong>：通过 TestFlight 安装（名额有限）或使用企业签名版。首次打开需在「设置 - 通用 - VPN与设备管理」中信任描述文件。</li>
  <li><strong>Windows</strong>：双击 <code>.exe</code> 安装包，按向导完成。便携版解压即用。</li>
  <li><strong>macOS</strong>：打开 <code>.dmg</code> 将应用拖入“应用程序”，首次启动在「系统设置 - 隐私与安全性」中允许运行。</li>
</ul>

<p align="center">
<img width="320" height="573" alt="image" src="https://github.com/user-attachments/assets/0622835f-69be-4e56-a744-12d6f6dc953c" /><br>
  <em>▲ 首次启动，karing 会用对话式的引导帮你完成初始设置</em>
</p>

<hr>

<h2>4. 导入机场订阅</h2>

<p>机场提供的订阅链接，karing 几乎来者不拒。典型格式如下：</p>

<pre><code>https://your-airport.com/sub?token=abc123</code></pre>

<p>在 karing 中添加订阅几乎是瞬间的事：</p>

<ol>
  <li>打开 karing，主屏幕上会有一个醒目的 <strong>“添加订阅”</strong> 按钮（或左上角的“+”）。</li>
  <li>将订阅链接粘贴到输入框，karing 会自动识别格式。</li>
  <li>点击确定，它会立即下载节点、进行一轮测速，并将最快的节点设为当前使用。</li>
  <li>返回到主界面，点击大大的连接按钮即可启用代理。</li>
</ol>

<p align="center">
<img width="320" height="550" alt="image" src="https://github.com/user-attachments/assets/6ba7b301-fe8a-423e-9d7a-4f70fb4567da" /><br>
  <em>▲ 订阅添加完毕后，karing 会自动测速并展示可用节点数量</em>
</p>

<blockquote>
  <p>
    如果遇到订阅无法下载的情况，可以参考 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    中关于链接排错的部分，大部分原理是通用的。
  </p>
</blockquote>

<hr>

<h2>5. 界面与核心功能</h2>

<p>karing 的界面设计只有一个目标：让你在 3 秒内找到需要的功能。</p>

<h3>5.1 主屏幕</h3>

<p>只有一个巨大的连接按钮、当前节点的国旗和延迟、以及实时速率。下方是“订阅管理”和“节点选择”的卡片入口。没有任何多余信息，不会让你感到眼花缭乱。</p>

<p align="center">
<img width="576" height="986" alt="image" src="https://github.com/user-attachments/assets/5e3cd0ab-aa69-4818-a02b-4bec251efac2" /><br>
  <em>▲ 连接状态、节点信息、速率——一屏全览</em>
</p>

<h3>5.2 节点页面</h3>

<p>所有节点按订阅来源分组，每个节点显示国家/地区旗帜和实时延迟。点击任意节点即可切换，长按可以测速、编辑或删除。支持一键按延迟排序。</p>

<h3>5.3 智能场景</h3>

<p>这是 karing 的特色功能。你可以为不同的网络环境创建“场景”：</p>
<ul>
  <li><strong>家庭场景</strong>：连接家中 Wi-Fi 时，自动使用“规则模式”，国内直连、国外代理。</li>
  <li><strong>外出场景</strong>：使用移动数据时，自动切换为“全局模式”，所有流量加密。</li>
  <li><strong>办公场景</strong>：连接公司 Wi-Fi 后，自动关闭代理或仅代理特定应用。</li>
</ul>

<p>你只需为每个场景选择对应的 Wi-Fi SSID 或网络类型，之后的切换完全自动。</p>

<h3>5.4 设置</h3>

<p>简洁但够用：</p>
<ul>
  <li><strong>代理模式</strong>：智能路由 / 全局 / 直连。</li>
  <li><strong>分应用代理</strong>（Android）：指定哪些 App 走代理、哪些不走。</li>
  <li><strong>按需连接</strong>（iOS）：当访问特定域名时自动开启代理，其余时间直连以省电。</li>
  <li><strong>DNS 配置</strong>：可选加密 DNS，避免被运营商劫持。</li>
  <li><strong>主题与图标</strong>：浅色/深色模式，App 图标可选。</li>
</ul>

<hr>

<h2>6. 代理模式详解</h2>

<p>karing 将代理模式精简为三种，并且引入了“智能路由”作为默认推荐：</p>

<table>
  <tr>
    <th>模式</th>
    <th>行为</th>
    <th>适用场景</th>
  </tr>
  <tr>
    <td>智能路由</td>
    <td>结合网络环境和规则自动分流，也可按场景自动切换</td>
    <td>日常使用，最推荐</td>
  </tr>
  <tr>
    <td>全局</td>
    <td>所有流量走代理</td>
    <td>需要强加密或统一 IP</td>
  </tr>
  <tr>
    <td>直连</td>
    <td>完全关闭代理</td>
    <td>内网、银行应用等</td>
  </tr>
</table>

<p>
  <strong>智能路由</strong> 是 karing 的灵魂。它在底层内置了一套不断更新的规则库，自动处理了国内外域名和 IP 的分流，并且结合场景功能，让你一次配置后几乎永久不需再碰设置。
</p>

<hr>

<h2>7. 配置与规则：后台的隐形大脑</h2>

<p>
  尽管 karing 极力避免让用户面对配置文件，但它仍然完全兼容标准的 Clash YAML 配置。如果你有一份在 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Windows">Clash for Windows</a> 
  或 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
  中精心打磨的规则集，可以通过“导入配置”功能加载到 karing 中，它会自动解析并覆盖当前的规则行为。
</p>

<p>一个极简的 Clash 配置示例（karing 可识别）：</p>

<pre><code class="language-yaml">proxies:
  - name: "香港 01"
    type: ss
    server: hk.example.com
    port: 443
    cipher: aes-256-gcm
    password: "xxxx"

proxy-groups:
  - name: "代理"
    type: select
    proxies:
      - "香港 01"

rules:
  - DOMAIN-SUFFIX,google.com,代理
  - GEOIP,CN,DIRECT
  - MATCH,代理
</code></pre>

<p>
  对于普通用户，karing 的内置规则已经足够应对日常场景，无需额外配置。如果你想了解更多规则写法和分流逻辑，可以参考 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a>。
</p>

<hr>

<h2>8. karing 与其他客户端的协同</h2>

<p>
  karing 的配置文件与 Clash 生态互通，它既是新人入门的最佳选择，也可以成为老手的“快速连接器”：
</p>

<ul>
  <li>
    你可以在 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
    中维护一份复杂的规则配置，导出后导入 karing，立即获得同样精准的分流能力，同时享受 karing 的场景自动化和漂亮界面。
  </li>
  <li>
    移动端上，karing 可以和 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Meta-for-Android">Clash Meta for Android</a> 
    交替使用——用 karing 作为日常主力，需要高级协议时切换到后者。
  </li>
  <li>
    桌面端，karing 与 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX">ClashX</a>、
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashN">ClashN</a> 
    等客户端共享相同的订阅链接，你可以随时切换工具而不必重新配置机场。
  </li>
</ul>

<p>
  整个 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-%E5%8F%91%E5%B1%95%E5%8F%B2">Clash 发展史</a> 
  带来的最大礼物，就是让用户拥有了自由选择客户端的权利，而 karing 正好填补了“极度易用”这一象限。
</p>

<hr>

<h2>9. 常见问题与排错</h2>

<h3>9.1 点击连接后立刻断开</h3>
<ul>
  <li>检查是否选择了有效节点（节点卡片上有延迟数字才可用）。</li>
  <li>尝试切换到 <strong>全局模式</strong> 测试节点连通性。</li>
  <li>确认系统时间是否正确（部分协议对时间敏感）。</li>
</ul>

<h3>9.2 订阅导入后节点数量显示为 0</h3>
<ul>
  <li>手动点击订阅卡片右侧的刷新按钮。</li>
  <li>在浏览器中直接访问订阅链接，确认能返回节点文本。</li>
  <li>检查订阅链接是否被运营商屏蔽，尝试在 Wi-Fi 和移动数据下分别导入。</li>
</ul>

<h3>9.3 iOS 上连接后过一段时间自动断开</h3>
<ul>
  <li>在 iOS 的「设置 - 通用 - 后台应用刷新」中确保 karing 已开启。</li>
  <li>进入 karing 的设置，开启“始终在线”选项（需要 iOS 15+）。</li>
</ul>

<h3>9.4 智能场景没有自动切换</h3>
<ul>
  <li>检查是否已为每个场景正确绑定了 Wi-Fi SSID 或网络类型。</li>
  <li>确保 karing 拥有定位权限（部分 Android 版本需要此权限来识别 Wi-Fi 名称）。</li>
</ul>

<hr>

<h2>10. karing 与主流易用型客户端的对比</h2>

<p>把 karing 和几款同样追求“简单上手”的客户端放在一起看看：</p>

<table>
  <tr>
    <th></th>
    <th>karing</th>
    <th>Clash Mi</th>
    <th>FlClash</th>
  </tr>
  <tr>
    <td>设计哲学</td>
    <td>对话引导，场景自动化，零术语</td>
    <td>极致精简，仅保留核心控件</td>
    <td>跨平台统一，Material Design 3</td>
  </tr>
  <tr>
    <td>新手友好度</td>
    <td>极高，自带引导和免费节点入口</td>
    <td>高，但需要自己找订阅</td>
    <td>中高，界面直观但需了解基本概念</td>
  </tr>
  <tr>
    <td>协议覆盖</td>
    <td>SS, VMess, Trojan, V2Ray 等</td>
    <td>Clash.Meta 全协议</td>
    <td>Clash.Meta 全协议</td>
  </tr>
  <tr>
    <td>特色功能</td>
    <td>智能场景、云同步、分应用代理</td>
    <td>极简窗口、低资源占用</td>
    <td>全平台一致体验</td>
  </tr>
  <tr>
    <td>适合用户</td>
    <td>新手、讨厌折腾的普通用户、多设备家庭用户</td>
    <td>极简主义者、低配设备</td>
    <td>跨多平台的 Clash 用户</td>
  </tr>
</table>

<p>
  如果你是那种“我只想点一下就能上网”的用户，或者要给不太懂技术的家人朋友安装代理工具，karing 几乎是不用思考的选择。当然，如果你已经习惯了 Clash 生态的深度定制，那么 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
  依然在等着你。
</p>

<hr>

<h2>总结</h2>

<blockquote>
  <p><strong>karing 用一种近乎“聊天”的自然交互，把代理客户端的门槛拆到了地面。它用智能场景、云同步和自动分流，在你几乎不需要理解任何术语的前提下，完成了稳定、安全的网络调度。代理，原来可以这样无感。</strong></p>
</blockquote>

<p>上手路径短到只有一句：</p>

<pre>
从 Releases 下载 → 粘贴订阅链接 → 点一下连接按钮
</pre>

<p>
  之后，karing 就会在合适的时机用合适的方式保护你的网络。如果你想进一步探索规则定制或协议前沿，本 Wiki 中详尽的 Clash 客户端指南矩阵可以满足你更高的要求。
</p>

<p align="right">
  <em>—— 下一篇推荐：<a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Hiddify-Next">Hiddify Next 使用指南</a>，探索多核心架构如何把代理的自由度再提升一个台阶。</em>
</p>

<hr>

<p align="center" style="color: gray; font-size: 0.9em;">
  本文档由 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows">Clashforwinodws/Clash-for-Winodows</a> 
  社区维护<br>
  页面地址：
  <a href="https://clashforwinodws.github.io/Clash-for-Winodows/">https://clashforwinodws.github.io/Clash-for-Winodows/</a>
</p>