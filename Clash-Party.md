<!-- 
  本文为 Clash Party 使用指南 
  仓库地址：https://github.com/Clashforwinodws/Clash-for-Winodows
  GitHub Pages：https://clashforwinodws.github.io/Clash-for-Winodows/
  所有内部链接均指向完整的 Wiki URL
-->
<h1 align="center">Clash Party 使用指南</h1>

<p align="center">
<img width="1024" height="538" alt="image" src="https://github.com/user-attachments/assets/06fd5d5e-2271-43ee-b8dd-09161622aef5" /><br>
  <em>把代理变成一场派对——多用户协作、配置共享、节点狂欢</em>
</p>

<hr>

<p>
  <strong>Clash Party</strong> 是一款基于 Clash.Meta 内核、采用 Tauri 框架构建的跨平台代理客户端。它在保留完整分流能力和新协议支持的前提下，引入了一个独特的理念：<strong>代理可以是一件多人共享的乐事</strong>。通过内置的配置分享、团队策略组和“派对模式”，Clash Party 让同一个机场、同一套规则在多台设备、多个用户之间轻松同步，特别适合家庭、小团队或朋友之间一起使用代理服务。
</p>

<blockquote>
  <p>
    如果你是代理新手，建议先阅读 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/%E4%BB%80%E4%B9%88%E6%98%AF%E6%9C%BA%E5%9C%BA">什么是“机场”？</a> 
    打好基础。等你理解了机场与客户端的关系后，Clash Party 就是你与朋友们共同拥有的<strong>空中交通管制塔台</strong>——人人可以参与调度，同时享受高速航线。
  </p>
</blockquote>

<hr>

<h2>1. Clash Party 是什么？</h2>

<p>最简单的定义：</p>

<blockquote>
  <p><strong>Clash Party = Clash.Meta 强劲内核 + Tauri 轻量界面 + 多用户协作与配置共享机制</strong></p>
</blockquote>

<p>
  它自身不创造代理节点，必须通过<strong>机场订阅链接</strong>或手动添加来获取服务器信息。但与其他客户端不同，Clash Party 的配置文件不仅可以在本地使用，还可以通过“派对房间”或导出二维码在成员间快速传递。这意味着，一人维护规则，全队享受成果；一人切换高速节点，其他人也可以收到推荐。
</p>

<p>它的整体流程如下：</p>

<pre>
机场节点与规则
      ↓
导入 Clash Party
      ↓
Clash.Meta 内核解析
      ↓
个人规则 / 团队共享规则
      ↓
分流引擎匹配
      ↓
流量发往最优节点
      ↓
互联网
</pre>

<hr>

<h2>2. 为什么选择 Clash Party？</h2>

<p>在众多 Clash 客户端中，Clash Party 用下面几个亮点开辟了自己的赛道：</p>

<h3>2.1 派对房间：多人配置同步</h3>

<p>
  Clash Party 支持创建或加入一个“派对房间”。房主可以将当前配置文件、规则集和策略组共享给房间内的其他成员，所有人的客户端会实时同步更新。比如，房主发现某个节点突然变慢，切换到备用节点后，其他成员的客户端也会自动跟随切换，省去了“每人手动调一次”的繁琐。
</p>

<h3>2.2 团队策略组</h3>

<p>在普通的手动选择、自动测速策略组之外，Clash Party 新增了“团队选择”策略组类型。当一个策略组被设为团队选择后，房主或指定的管理员可以远程更改该组的选中节点，所有成员的流量出口都会随之改变。这对于统一出口 IP 以规避某些风控场景非常有用。</p>

<h3>2.3 强大的内核，全协议支持</h3>

<p>
  和 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash</a> 
  一样，Clash Party 默认搭载 Clash.Meta 内核，原生支持：
</p>
<ul>
  <li>VLESS + XTLS / Reality</li>
  <li>Hysteria / Hysteria2</li>
  <li>TUIC</li>
  <li>Shadowsocks 2022</li>
  <li>VMess、Trojan 等</li>
</ul>

<p>无论你的机场是否跟进新协议，Clash Party 都能稳稳接住。</p>

<h3>2.4 配置即分享：二维码、链接与加密传输</h3>

<p>
  在 Clash Party 中，你可以将当前配置生成一个加密的分享链接或二维码。朋友扫描后，客户端会自动导入节点和规则，无需手动填写任何信息。分享链接可以设置有效期和访问密码，安全地控制分享范围。
</p>

<h3>2.5 精致的“派对”视觉主题</h3>

<p>
  Clash Party 内置了带有霓虹灯和动态背景的“派对主题”，让代理客户端在视觉上也贴合其名字。当然，如果你更习惯严肃风格，也可以切换回简洁的默认主题。界面的动画流畅，延时反馈生动，整体交互充满趣味性。
</p>

<hr>

<h2>3. 下载与安装</h2>

<p>Clash Party 覆盖 Windows、macOS 和 Linux，均可在 <strong>GitHub Releases</strong> 页面获取：</p>

<ul>
  <li><strong>Windows</strong>：<code>.exe</code> 或 <code>.msi</code></li>
  <li><strong>macOS</strong>：<code>.dmg</code></li>
  <li><strong>Linux</strong>：<code>.AppImage</code>、<code>.deb</code></li>
</ul>

<p>安装步骤：</p>

<ol>
  <li>从 Releases 下载对应系统的安装包。</li>
  <li>Windows 下双击安装；macOS 下拖入 Applications 并信任运行；Linux 下赋予执行权限或用包管理器安装。</li>
  <li>首次启动，Clash Party 会展示一个欢迎向导，引导你导入第一个订阅或加入派对房间。</li>
</ol>

<p align="center">
<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/6f378aa3-d076-4087-ac67-6e58ad444830" /><br>
  <em>▲ 首次打开，向导会询问你是“创建派对”还是“加入派对”</em>
</p>

<hr>

<h2>4. 导入机场订阅</h2>

<p>机场订阅链接是一切的基础，格式与其它客户端一致：</p>

<pre><code>https://your-airport.com/sub?token=abc&flag=meta</code></pre>

<p>在 Clash Party 中：</p>

<ol>
  <li>点击左侧菜单的 <strong>订阅</strong>。</li>
  <li>点击“+”并选择 <strong>从 URL 导入</strong>。</li>
  <li>粘贴链接，可设置更新间隔。</li>
  <li>保存后，节点和规则会自动加载。</li>
</ol>

<p align="center">
<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/aedad6a1-8b1f-43da-86b5-bb0415626e18" /><br>
  <em>▲ 订阅页面支持同时管理多个机场，每个都可以单独设置更新频率</em>
</p>

<blockquote>
  <p>
    如果链接无法下载，请查看 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    中的排错部分，了解 User-Agent、403 等问题的解决方法。
  </p>
</blockquote>

<hr>

<h2>5. 界面与核心功能</h2>

<p>Clash Party 的左侧菜单包含了常规控制项，以及独有的“派对”模块：</p>

<h3>5.1 仪表板</h3>

<p>主面板展示连接状态、速率、总流量，以及当前派对的成员数量和在线状态。右上角可以快速切换代理模式：规则、全局、直连。</p>

<p align="center">
<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/2f95b0dc-0ec4-4fa1-bc1c-dfdc2dd26410" /><br>
  <em>▲ 顶部可以看到“派对房间”的连接状态与在线人数</em>
</p>

<h3>5.2 派对（核心特色）</h3>

<p>这是 Clash Party 独有的页面。在这里你可以：</p>
<ul>
  <li><strong>创建派对房间</strong>：设置房间名、密码，生成邀请链接或二维码。</li>
  <li><strong>加入派对房间</strong>：输入房主给的房间码或扫描二维码。</li>
  <li><strong>管理成员</strong>：查看成员列表，将某个成员设为“策略管理员”，或移除成员。</li>
  <li><strong>同步配置</strong>：点击“同步到房间”会将当前节点的选择、策略组状态推送给所有成员。</li>
  <li><strong>聊天与通知</strong>：内置轻量聊天框，可以发送节点推荐、测速结果或文字消息。</li>
</ul>

<h3>5.3 代理</h3>

<p>节点列表和策略组界面。特有的“团队选择”策略组会用特殊颜色标记，提醒你该组的节点由房主或管理员控制。</p>

<h3>5.4 规则</h3>

<p>提供可视化规则编辑器，也支持直接编辑 YAML。修改后的规则可以一键同步到派对房间，让其他成员也获取更新。</p>

<h3>5.5 日志与连接</h3>

<p>实时日志和活跃连接面板，和其他 Meta 客户端类似，但增加了“发送日志到派对”功能，方便远程协助排查问题。</p>

<h3>5.6 设置</h3>

<p>包括：</p>
<ul>
  <li><strong>TUN 模式</strong>：开启虚拟网卡，强制接管系统流量。</li>
  <li><strong>DNS 配置</strong>：自定义 DoH/DoT 加密 DNS。</li>
  <li><strong>主题</strong>：派对主题、经典主题、自定义 CSS。</li>
  <li><strong>分享加密</strong>：设置配置分享的密码与有效期。</li>
</ul>

<hr>

<h2>6. 代理模式详解</h2>

<p>Clash Party 支持四种主要的代理模式，其中“派对模式”是叠加在规则之上的协作层：</p>

<table>
  <tr>
    <th>模式</th>
    <th>行为</th>
    <th>适用场景</th>
  </tr>
  <tr>
    <td>规则</td>
    <td>按配置文件规则分流</td>
    <td>日常使用，推荐</td>
  </tr>
  <tr>
    <td>全局</td>
    <td>所有流量走代理</td>
    <td>测试、全局境外 IP</td>
  </tr>
  <tr>
    <td>直连</td>
    <td>关闭代理</td>
    <td>内网、暂停代理</td>
  </tr>
  <tr>
    <td><strong>派对模式</strong></td>
    <td>在规则基础上，策略组由房主或管理员远程统一控制</td>
    <td>团队统一出口、家庭共享代理</td>
  </tr>
</table>

<p>
  日常情况下，你可以保持 <strong>规则模式</strong>。如果加入了一个派对房间并启用了派对模式，那么被标记为“团队选择”的策略组将由房主决定节点，其余规则仍走你自己的本地分流。
</p>

<hr>

<h2>7. 配置文件：派对模式下的共享逻辑</h2>

<p>
  Clash Party 的配置文件格式与 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX-Pro">ClashX Pro</a> 
  等 Meta 客户端完全通用，但多了一个扩展字段用于定义派对共享设置。
</p>

<p>一个包含团队策略组的配置示例：</p>

<pre><code class="language-yaml">port: 7890
socks-port: 7891
mode: rule

# 派对扩展（Clash Party 特有）
party:
  room-id: "room-xxxxx"
  sync-interval: 60  # 每 60 秒同步一次房主策略

proxies:
  - name: "香港 01"
    type: vmess
    server: hk1.example.com
    port: 443
    uuid: your-uuid
    alterId: 0
    cipher: auto

proxy-groups:
  - name: "团队出口"
    type: select
    proxies:
      - "香港 01"
      - "新加坡 02"
    # 标记为团队控制
    party-controlled: true

  - name: "个人流媒体"
    type: select
    proxies:
      - "香港 01"

rules:
  - GEOSITE,openai,团队出口
  - GEOSITE,netflix,个人流媒体
  - GEOIP,CN,DIRECT
  - MATCH,团队出口
</code></pre>

<p>在这个例子里，“团队出口”策略组由房主控制，所有加入了同一派对房间的成员，其“团队出口”节点会保持同步。而“个人流媒体”则仍然由每个人自己选择。</p>

<blockquote>
  <p>
    更详细的配置语法，可以结合 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B">Clash 使用教程</a> 
    学习，里面有一整套从入门到进阶的指南。
  </p>
</blockquote>

<hr>

<h2>8. Clash Party 与其他客户端的协同</h2>

<p>
  尽管 Clash Party 拥有独特的派对功能，它的配置文件依然与整个 Clash.Meta 生态保持兼容。你可以：
</p>

<ul>
  <li>在 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
    中编辑好复杂的规则，导出后作为派对房间的基础配置。</li>
  <li>将手机上的 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Meta-for-Android">Clash Meta for Android</a> 
    或 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/FlClash">FlClash</a> 
    也加入派对，只要它们支持配置导入，就可以手动跟随房主的推荐节点。</li>
  <li>在无法使用派对功能的传统客户端（如 
    <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-for-Windows">Clash for Windows</a>）上，房主可以定期导出最新配置，通过云盘分享给成员手动更新。</li>
</ul>

<p>
  跨生态协同的其他客户端还包括：
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX">ClashX</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashX-Pro">ClashX Pro</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge">Clash Verge</a>、
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Nyanpasu">Clash Nyanpasu</a>。
  这种一片生态内的自由组合，正是 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-%E5%8F%91%E5%B1%95%E5%8F%B2">Clash 发展史</a> 
  所描绘的多元开放图景。
</p>

<hr>

<h2>9. 常见问题与排错</h2>

<h3>9.1 加入派对房间后节点没有自动同步</h3>
<ul>
  <li>确认房主已经开启了“同步策略组”开关。</li>
  <li>检查你的防火墙或网络是否允许 Clash Party 的 P2P/中继连接。</li>
  <li>尝试退出房间后重新加入。</li>
</ul>

<h3>9.2 自己修改了团队策略组的节点，但又自动跳回去了</h3>
<ul>
  <li>这是正常现象——“团队选择”策略组的控制权在房主手里，你的本地修改会被定期同步覆盖。如果希望自己控制某个策略组，请在房主那边将其取消团队控制。</li>
</ul>

<h3>9.3 分享链接或二维码失效</h3>
<ul>
  <li>确认房主设置的分享有效期未过期。</li>
  <li>部分安全软件可能会拦截加密分享内容，可以尝试改用房间码加入。</li>
</ul>

<h3>9.4 TUN 模式与派对模式冲突导致断网</h3>
<ul>
  <li>极少数情况下，TUN 虚拟网卡可能会干扰派对同步的流量。尝试在设置中将“派对同步流量”设为直连或走特定节点。</li>
</ul>

<hr>

<h2>10. Clash Party 与同类协作型客户端的对比</h2>

<p>虽然大部分 Clash 客户端侧重于单用户，但 Clash Party 在协作方面迈出了一步。这里与能间接实现分享的客户端做个简单比较：</p>

<table>
  <tr>
    <th></th>
    <th>Clash Party</th>
    <th>传统客户端（如 Clash Verge Rev）</th>
  </tr>
  <tr>
    <td>内核</td>
    <td>Clash.Meta</td>
    <td>Clash.Meta</td>
  </tr>
  <tr>
    <td>配置共享</td>
    <td>实时派对房间、团队策略组、加密分享</td>
    <td>手动导出文件、二维码分享</td>
  </tr>
  <tr>
    <td>远程控制节点</td>
    <td>✅ 房主可远程统一切换</td>
    <td>❌ 需每个用户手动切换</td>
  </tr>
  <tr>
    <td>TUN 模式</td>
    <td>✅ 支持</td>
    <td>✅ 支持</td>
  </tr>
  <tr>
    <td>协议支持</td>
    <td>VLESS, Hysteria2, TUIC 等</td>
    <td>相同</td>
  </tr>
  <tr>
    <td>适合场景</td>
    <td>家庭、小团队、朋友合租机场</td>
    <td>个人使用、单设备管理</td>
  </tr>
</table>

<p>
  如果你经常需要帮助家人或朋友配置代理，或者和小伙伴合租了一个机场，希望统一管理节点切换，Clash Party 提供的原生协作能力可以省去大量的沟通成本。当然，如果你完全是一个人使用，那么传统客户端如 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/Clash-Verge-Rev">Clash Verge Rev</a> 
  也完全满足需求。
</p>

<hr>

<h2>总结</h2>

<blockquote>
  <p><strong>Clash Party 让代理从一个人的工具变成一群人的助手。它以 Clash.Meta 的全协议支持为底座，以派对房间和团队策略组为上层建筑，把配置分享、节点同步、远程协作做得自然且安全。代理不再是一个人的事情，而是一场可以邀请所有人参加的派对。</strong></p>
</blockquote>

<p>上手路径十分简单：</p>

<pre>
下载安装 → 导入机场订阅 → （可选）创建/加入派对房间 → 开启规则模式
</pre>

<p>
  完成这些步骤后，你就可以和朋友们一起享受高速、稳定的网络航线。如果想要进一步自定义规则、搭建更复杂的多用户代理架构，本 Wiki 中其他客户端指南将带你深入 Clash 生态的每一个角落。
</p>

<p align="right">
  <em>—— 下一篇推荐：<a href="https://github.com/Clashforwinodws/Clash-for-Winodows/wiki/ClashN">ClashN 使用指南</a>，看 Windows 平台上另一款风格独特的 Clash 客户端如何诠释代理的便捷。</em>
</p>

<hr>

<p align="center" style="color: gray; font-size: 0.9em;">
  本文档由 
  <a href="https://github.com/Clashforwinodws/Clash-for-Winodows">Clashforwinodws/Clash-for-Winodows</a> 
  社区维护<br>
  页面地址：
  <a href="https://clashforwinodws.github.io/Clash-for-Winodows/">https://clashforwinodws.github.io/Clash-for-Winodows/</a>
</p>