<div class="post-content">
<p>最好用的 sing-box 一键安装脚本 &amp; 管理脚本，自动创建 REALITY 协议；支持 TUIC，Trojan，Hysteria2 等所有常见的协议</p>

<h2 id="介绍">介绍</h2>

<p>最好用的 sing-box 脚本</p>

<p>Github 地址：<a href="https://github.com/233boy/sing-box" target="_blank">https://github.com/233boy/sing-box</a></p>

<h2 id="特点">特点</h2>

<ul>
<li>快速安装<br /></li>
<li>无敌好用<br /></li>
<li>零学习成本<br /></li>
<li>自动化 TLS<br /></li>
<li>简化所有流程<br /></li>
<li>兼容 sing-box 命令<br /></li>
<li>强大的快捷参数<br /></li>
<li>支持所有常用协议<br /></li>
<li>一键添加 VLESS-REALITY (默认)<br /></li>
<li>一键添加 TUIC<br /></li>
<li>一键添加 Trojan<br /></li>
<li>一键添加 AnyTLS<br /></li>
<li>一键添加 Hysteria2<br /></li>
<li>一键添加 Shadowsocks 2022<br /></li>
<li>一键添加 VMess-(TCP/HTTP/QUIC)<br /></li>
<li>一键添加 VMess-(WS/H2/HTTPUpgrade)-TLS<br /></li>
<li>一键添加 VLESS-(WS/H2/HTTPUpgrade)-TLS<br /></li>
<li>一键添加 Trojan-(WS/H2/HTTPUpgrade)-TLS<br /></li>
<li>一键启用 BBR<br /></li>
<li>一键更改伪装网站<br /></li>
<li>一键更改 (端口/UUID/密码/域名/路径/加密方式/SNI/等&hellip;)<br /></li>
<li>还有更多&hellip;<br />
<br /></li>
</ul>

<h2 id="设计理念">设计理念</h2>

<p>设计理念为：<strong>高效率，超快速，极易用</strong></p>

<p>脚本基于作者的自身使用需求，以 <strong>多配置同时运行</strong> 为核心设计</p>

<p>并且专门优化了，添加、更改、查看、删除、这四项常用功能</p>

<p>你只需要一条命令即可完成 添加、更改、查看、删除、等操作</p>

<p>例如，添加一个配置仅需不到 1 秒！瞬间完成添加！其他操作亦是如此！</p>

<p>脚本的参数非常高效率并且超级易用，请掌握参数的使用</p>

<p>请认真往下阅读脚本的参数使用，你就会发现可以如此美妙</p>

<h2 id="支持协议列表">支持协议列表</h2>

<p>TUIC<br />
Trojan<br />
Hysteria2<br />
VMess-WS<br />
VMess-TCP<br />
VMess-HTTP<br />
VMess-QUIC<br />
Shadowsocks<br />
VMess-H2-TLS<br />
VMess-WS-TLS<br />
VLESS-H2-TLS<br />
VLESS-WS-TLS<br />
Trojan-H2-TLS<br />
Trojan-WS-TLS<br />
VMess-HTTPUpgrade-TLS<br />
VLESS-HTTPUpgrade-TLS<br />
Trojan-HTTPUpgrade-TLS<br />
VLESS-REALITY<br />
VLESS-HTTP2-REALITY<br />
Socks</p>

<h2 id="机场推荐">机场推荐</h2>

<p>如果你只是单纯的翻，墙需求，可以购买机场的，不用自己搭建什么的，省心省力。</p>

<p>机场推荐： <a href="https://on.affpass.com/go/jms" target="_blank">Just My Socks</a></p>

<p><a href="https://on.affpass.com/go/jms" target="_blank">Just My Socks</a> 是搬瓦工提供的 Shadowsocks &amp; V2Ray 服务，不怕跑路，非国人商家，无须担心 IP 被墙问题。</p>

<p>购买教程：
<a href="https://github.com/233boy/v2ray/wiki/justmysocks%e8%af%a6%e7%bb%86%e5%9b%be%e6%96%87%e8%b4%ad%e4%b9%b0%e6%95%99%e7%a8%8b" target="_blank">
Just My Socks 详细图文购买教程  
</a>
</p>

<h2 id="搭建教程">搭建教程</h2>

<p>如果是新手，请看：<a href="https://github.com/233boy/sing-box/wiki/sing-box搭建详细图文教程" target="_blank">sing-box搭建详细图文教程</a></p>

<h2 id="安装">安装</h2>

<p>系统支持：Ubuntu，Debian，CentOS，推荐使用 Ubuntu 22，谨慎使用 CentOS，脚本可能无法正常运行！</p>

<p>执行如下命令：</p>
<div class="highlight"><pre style="color:#f8f8f2;background-color:#272822;-moz-tab-size:4;-o-tab-size:4;tab-size:4"><code class="language-bash" data-lang="bash">bash &lt;<span style="color:#f92672">(</span>wget -qO- -o- https://github.com/233boy/sing-box/raw/main/install.sh<span style="color:#f92672">)</span></code></pre></div>
<p>如果需要指定 sing-box 版本，请在安装命令后面加 <code>-v ver</code> 参数</p>

<p>如需查看安装命令帮助，在安装命令后面加 <code>-h</code> 即可</p>

<h2 id="安装完成">安装完成</h2>

<p>当你执行了上面的安装命令，并且没有错误提示的话，那么你就能看到类似下面的图片</p>



<img src="https://cdn.sa.net/2024/05/22/tUN3zpJcwxsb65O.png" alt="sing-box 脚本安装完成"  loading="lazy" referrerPolicy="no-referrer">


<p>脚本特意弄了一个时间显示，给反馈用来检测安装时间的&hellip;</p>

<p>理论上，绝大多数情况下 15 秒内会安装完成，条件允许的情况下仅需一秒即可完成安装！</p>

<p>超过 15 秒的你应该考虑换 VPS 了，推荐使用 <a href="https://on.affpass.com/go/bwg" target="_blank">搬瓦工 VPS</a></p>

<p>为方便你快速使用，脚本在安装完成后会自动创建一个 VLESS-REALITY 配置</p>

<p>此时你可以复制 URL 到相关软件 (例如 v2rayN) 去测试一下是否正常使用。</p>

<p>如果无法正常使用，请尝试使用 <code>sing-box add ss auto auto aes-256-gcm</code> 添加一个 SS 来再测试一下</p>

<h2 id="管理面板">管理面板</h2>

<p>安装完成后，输入 <code>sing-box</code> 或者 <code>sb</code> 就能看到管理面板，如下图片所示</p>



<img src="https://cdn.sa.net/2024/05/22/ijz6SawpXUdsr74.png" alt="sing-box 脚本管理面板"  loading="lazy" referrerPolicy="no-referrer">


<p>提示，如果你不想执行任何功能，直接按 Enter 回车退出即可。</p>

<p>为方便输入，脚本自动创建 <code>sb</code> 快捷输入命令用来代替 <code>sing-box</code> （sing-box 太长了都</p>

<h2 id="无法使用">无法使用</h2>

<p>无法使用一般都是两种情况，一是无法连接上端口，二是客户端内核支持有问题。</p>

<p>如果你的 VPS 有外部防火墙，请确保你已经开放了端口</p>

<p>测试端口是否能连接上：</p>

<p>打开：<a href="https://tcp.ping.pe/" target="_blank">https://tcp.ping.pe/</a></p>

<p>写上你的 VPS IP 跟端口；内容为 ip:端口，示例：<code>1.1.1.1:443</code>，然后点击 <code>Go</code>；或者直接回车</p>

<p>如果显示 successful；证明端口能连接；如果显示 failed；那是无法连接上端口。</p>

<p>提醒，你可以使用 <code>sb ip</code> 查看 VPS IP。</p>

<p>关闭防火墙，执行如下命令：</p>

<p><code>systemctl stop firewalld; systemctl disable firewalld; ufw disable</code></p>

<p>关闭防火墙之后再测试一下端口是否通，如果不通，你可能还有外部防火墙没关，<strong>必须要能连接上端口才能正常使用</strong>。</p>

<p>如果能连接上端口，那就继续</p>

<p>使用 <code>sb add ss auto auto aes-256-gcm</code> 添加一个 SS 看看能不能正常使用，如果正常使用，证明运行没有问题。</p>

<p>提醒，默认安装的 sing-box 内核为最新版本</p>

<p>如果无法使用，可能是你客户端的内核太旧</p>

<p>请尝试使用不同的客户端进行测试；比如 v2rayN；v2rayNG 等</p>

<p>请尝试设置 VMessAEAD，某些客户端会有相关选项</p>

<p>某些客户端得把 额外id(alterid) 填写为 0；比如垃圾苹果那边的东西</p>

<p>请更新你的客户端 sing-box 内核跟服务器端版本保持一致！</p>

<h2 id="快速入门">快速入门</h2>

<p>sing-box 脚本简化了很多流程，例如我们常用的是 (添加、更改、查看、删除) 配置，以下内容让你可以快速掌握使用</p>

<p>添加配置：</p>

<ul>
<li><p><code>sb add</code> -&gt; 添加配置</p></li>

<li><p><code>sb add reality</code> -&gt; 添加一个 VLESS-REALITY 配置</p></li>

<li><p><code>sb add reality 443 auto dl.google.com</code> -&gt; 同上，自定义参数：端口使用 443， SNI 使用 dl.google.com</p></li>

<li><p><code>sb add hy</code> -&gt; 添加一个 Hysteria2 配置</p></li>

<li><p><code>sb add ss</code> -&gt; 添加一个 Shadowsocks 2022 配置</p></li>

<li><p><code>sb add tcp</code> -&gt; 添加一个 VMess-TCP 配置</p></li>
</ul>

<p>备注，使用 <code>sb add</code> 添加配置的时候，仅 *TLS 相关协议配置必须提供域名，其他均可自动化处理。</p>

<p>如需查看更多 add 参数用法，请查看下面的 add 说明</p>

<p>&ndash;</p>

<p>更改配置：</p>

<ul>
<li><p><code>sb change</code> -&gt; 更改配置</p></li>

<li><p><code>sb change reality</code> -&gt; 更改 REALITY 相关配置</p></li>

<li><p><code>sb change reality sni 1.1.1.1</code> -&gt; 更改 REALITY 相关配置的 SNI 为 1.1.1.1, 也可以使用 <code>sb sni reality 1.1.1.1</code></p></li>

<li><p><code>sb change tcp</code> -&gt; 更改 TCP 相关配置</p></li>

<li><p><code>sb change tcp port auto</code> -&gt; 更改 TCP 相关配置的端口，端口使用自动创建，也可以使用 <code>sb port tcp auto</code></p></li>
</ul>

<p>如需查看更多 change 参数用法，请查看下面的 change 说明</p>

<p>&ndash;</p>

<p>查看配置：</p>

<ul>
<li><p><code>sb info</code> -&gt; 查看配置</p></li>

<li><p><code>sb info REALITY</code> -&gt; 查看 REALITY 相关配置</p></li>

<li><p><code>sb info tcp</code> -&gt; 查看 TCP 相关配置</p></li>
</ul>

<p>&ndash;</p>

<p>删除配置：</p>

<ul>
<li><p><code>sb del</code> -&gt; 删除配置</p></li>

<li><p><code>sb del REALITY</code> -&gt; 删除 REALITY 相关配置</p></li>

<li><p><code>sb del tcp</code> -&gt; 删除 TCP 相关配置</p></li>
</ul>

<p><strong>提醒，谨慎使用 del 参数</strong></p>

<p>&ndash;</p>

<p>非常棒！你已经掌握最常用的功能 (添加、更改、查看、删除)</p>

<p>add / change / info / del ： 添加、更改、查看、删除</p>

<p>对于绝大多数用户来说</p>

<p>使用 <code>sb add</code> 添加配置，使用 <code>sb change</code> <code>sb info</code> <code>sb del</code> 来 (更改、查看、删除) 配置即可。</p>

<blockquote>
<p>提醒，如果只匹配到一个配置时则自动选择该配置，否则将显示匹配到的配置列表，要求选择其中一个配置</p>
</blockquote>

<h2 id="add">add</h2>

<p>add 是一个用来添加配置的参数</p>

<p>备注：可选参数中使用 <code>auto</code> 代替即是让脚本自动化处理相关参数</p>

<p>用法：<code>sb add [protocol] [args... | auto]</code></p>

<p>举例：</p>

<ul>
<li><code>sb add</code><br /></li>
<li><code>sb add h2</code><br /></li>
<li><code>sb add ws</code><br /></li>
<li><code>sb add ss</code><br /></li>
<li><code>sb add hy</code><br /></li>
<li><code>sb add tcp</code><br /></li>
<li><code>sb add tuic</code><br /></li>
<li><code>sb add reality</code><br />
<br /></li>
</ul>

<p>提醒，当 <code>可选参数</code> 不存在时，即默认为 auto，仅 *TLS 协议配置的域名无法自动处理。</p>

<p>例如，<code>sb add tcp</code> 等于 <code>sb add tcp auto auto auto</code></p>

<p>&ndash;</p>

<p>可选参数详细说明如下：</p>

<p>添加一个 VLESS-REALITY 配置<br />
可选参数：端口，UUID，SNI<br />
用法: <code>sb add reality [port] [uuid] [sni]</code><br />
举例:</p>

<ul>
<li><p><code>sb add reality</code></p></li>

<li><p><code>sb add reality 443 auto dl.google.com</code> -&gt; 端口使用 443，SNI 使用 dl.google.com</p></li>
</ul>

<p>备注，此处的 <code>reality</code> 可以直接写成 <code>r</code>，即是 <code>sb add r</code> 等于 <code>sb add reality</code></p>

<p>&ndash;</p>

<p>添加一个 VLESS-HTTP2-REALITY 配置<br />
可选参数：端口，UUID，SNI<br />
用法: <code>sb add rh2 [port] [uuid] [sni]</code><br />
举例:</p>

<ul>
<li><p><code>sb add rh2</code></p></li>

<li><p><code>sb add rh2 443 auto dl.google.com</code> -&gt; 端口使用 443，SNI 使用 dl.google.com</p></li>
</ul>

<p>&ndash;</p>

<p>添加一个 TUIC 配置<br />
可选参数：端口，UUID<br />
用法: <code>sb add tuic [port] [uuid]</code><br />
举例:</p>

<ul>
<li><p><code>sb add tuic</code></p></li>

<li><p><code>sb add tuic 443</code> -&gt; 端口使用 443</p></li>
</ul>

<p>&ndash;</p>

<p>添加一个 Trojan 配置<br />
可选参数：端口，password<br />
用法: <code>sb add trojan [port] [password]</code><br />
举例:</p>

<ul>
<li><p><code>sb add trojan</code></p></li>

<li><p><code>sb add trojan 443</code> -&gt; 端口使用 443</p></li>
</ul>

<p>&ndash;</p>

<p>添加一个 AnyTLS 配置<br />
可选参数：端口，密码，域名<br />
用法: <code>sb add anytls [port] [password] [domain]</code><br />
举例:</p>

<ul>
<li><p><code>sb add anytls</code></p></li>

<li><p><code>sb add anytls 443</code> -&gt; 端口使用 443</p></li>

<li><p><code>sb add anytls 443 auto 233boy.com</code> -&gt; 端口使用 443，密码自动生成，域名使用 233boy.com</p></li>
</ul>

<p>&ndash;</p>

<p>添加一个 Hysteria2 配置<br />
可选参数：端口，password<br />
用法: <code>sb add trojan [port] [password]</code><br />
举例:</p>

<ul>
<li><p><code>sb add hy</code></p></li>

<li><p><code>sb add hy 443</code> -&gt; 端口使用 443</p></li>
</ul>

<p>备注，此处的 <code>hy</code> 可以换成 <code>hy2</code> <code>Hysteria2</code>，但是明显没有必要多输入啊（</p>

<p>&ndash;</p>

<p>添加一个 Shadowsocks 配置<br />
可选参数：端口，密码，加密方式<br />
用法：<code>sb add ss [port] [password] [method]</code><br />
举例：</p>

<ul>
<li><p><code>sb add ss</code></p></li>

<li><p><code>sb add ss auto auto 2022-blake3-aes-128-gcm</code> -&gt; 加密方式使用 2022-blake3-aes-128-gcm</p></li>

<li><p><code>sb add ss 233 233boy aes-128-gcm</code> -&gt; 端口使用 233，密码使用 233boy.com，加密方式使用 aes-128-gcm</p></li>
</ul>

<p>&ndash;</p>

<p>添加一个 Socks 配置<br />
可选参数：端口，密码，加密方式<br />
用法：<code>sb add socks [port] [username] [password]</code><br />
举例：</p>

<ul>
<li><p><code>sb add socks</code></p></li>

<li><p><code>sb add socks 233 233boy 233boy.com</code> -&gt; 端口使用 233，用户名使用 233boy，密码使用 233boy.com</p></li>
</ul>

<p>&ndash;</p>

<p>添加一个 VMess-(WS/TCP/HTTP/QUIC) 配置<br />
可选参数：端口，UUID，伪装类型<br />
用法：<code>sb add [ws | tcp | http | quic] [port] [uuid]</code><br />
举例：</p>

<ul>
<li><p><code>sb add ws</code> -&gt; 添加一个 VMess-WS 配置</p></li>

<li><p><code>sb add tcp</code> -&gt; 添加一个 VMess-TCP 配置</p></li>

<li><p><code>sb add http</code> -&gt; 添加一个 VMess-HTTP 配置</p></li>

<li><p><code>sb add quic</code> -&gt; 添加一个 VMess-QUIC 配置</p></li>

<li><p><code>sb add tcp 233 auto</code> -&gt; 端口使用 233，UUID 自动创建</p></li>
</ul>

<p>&ndash;</p>

<p>添加一个 VMess-(WS/H2/HTTPUpgrade)-TLS 配置<br />
可选参数：域名，UUID，路径<br />
用法: <code>sb add [ws | h2 | hu] [host] [uuid] [/path]</code><br />
举例:</p>

<ul>
<li><p><code>sb add wss</code> -&gt; 添加一个 VMess-WS-TLS 配置</p></li>

<li><p><code>sb add h2</code> -&gt; 添加一个 VMess-H2-TLS 配置</p></li>

<li><p><code>sb add hu</code> -&gt; 添加一个 VMess-HTTPUpgrade-TLS 配置</p></li>

<li><p><code>sb add wss 233boy.com</code> -&gt; 域名使用 233boy.com</p></li>

<li><p><code>sb add h2 233boy.com auto /h2</code> -&gt; 域名使用 233boy.com，路径使用 /h2</p></li>

<li><p><code>sb add hu 233boy.com auto /mypath</code> -&gt; 域名使用 233boy.com，路径使用 /mypath</p></li>
</ul>

<p>&ndash;</p>

<p>添加一个 VLESS-(WS/H2/HTTPUpgrade)-TLS 配置<br />
可选参数：域名，UUID，路径<br />
用法: <code>sb add [vws | vh2 | vhu] [host] [uuid] [/path]</code><br />
举例:</p>

<ul>
<li><p><code>sb add vws</code> -&gt; 添加一个 VLESS-WS-TLS 配置</p></li>

<li><p><code>sb add vh2</code> -&gt; 添加一个 VLESS-H2-TLS 配置</p></li>

<li><p><code>sb add vhu</code> -&gt; 添加一个 VLESS-HTTPUpgrade-TLS 配置</p></li>

<li><p><code>sb add vws 233boy.com</code> -&gt; 域名使用 233boy.com</p></li>

<li><p><code>sb add vh2 233boy.com auto /h2</code> -&gt; 域名使用 233boy.com，路径使用 /h2</p></li>

<li><p><code>sb add vhu 233boy.com auto /HTTPUpgrade</code> -&gt; 域名使用 233boy.com，路径使用 /HTTPUpgrade</p></li>
</ul>

<p>&ndash;</p>

<p>添加一个 Trojan-(WS/H2/HTTPUpgrade)-TLS 配置<br />
可选参数：域名，UUID，路径<br />
用法: <code>sb add [tws | th2 | vhu] [host] [uuid] [/path]</code><br />
举例:</p>

<ul>
<li><p><code>sb add tws</code> -&gt; 添加一个 Trojan-WS-TLS 配置</p></li>

<li><p><code>sb add th2</code> -&gt; 添加一个 Trojan-H2-TLS 配置</p></li>

<li><p><code>sb add vhu</code> -&gt; 添加一个 Trojan-HTTPUpgrade-TLS 配置</p></li>

<li><p><code>sb add tws 233boy.com</code> -&gt; 域名使用 233boy.com</p></li>

<li><p><code>sb add th2 233boy.com auto /h2</code> -&gt; 域名使用 233boy.com，路径使用 /h2</p></li>

<li><p><code>sb add vhu 233boy.com auto /HTTPUpgrade</code> -&gt; 域名使用 233boy.com，路径使用 /HTTPUpgrade</p></li>
</ul>

<p>&ndash;</p>

<p>提醒，<code>sb add [protocol]</code> 的 <code>protocol</code> 也可以换完整的协议名称，名称看上面的支持协议列表</p>

<p>举例，<code>sb add Hysteria2</code> 跟 <code>sb add hy</code> 是一样的，但当然还是用简化的名称吧，简单好记。</p>

<p>举例，<code>sb add Shadowsocks</code> 跟 <code>sb add ss</code> 是一样的，但当然还是用简化的名称吧，简单好记。</p>

<p>再说一遍，当可选参数不存在时默认是自动化处理的 (除了 *TLS 的配置必须提供域名)，如非必要，可以省去使用可选参数的。</p>

<p>所以，绝大多数情况下，只要加上协议即可，举例： <code>sb add tcp</code>，<code>sb add hy</code>，<code>sb add tuic</code></p>

<h2 id="no-auto-tls">no-auto-tls</h2>

<p>no-auto-tls 参数跟 add 参数用法一样，但禁止自动配置 TLS, 可用于 *TLS 相关协议</p>

<p>用法：<code>sb no-auto-tls [protocol] [args... | auto]</code></p>

<p>举例：</p>

<ul>
<li><code>sb no-auto-tls</code><br /></li>
<li><code>sb no-auto-tls wss</code><br /></li>
<li><code>sb no-auto-tls vh2 233boy.com</code><br /></li>
<li><code>sb no-auto-tls vhu 233boy.com</code><br />
<br /></li>
</ul>

<p>提醒，如果你想要手动配置 TLS，请使用此选项，例如你想要用 NGINX 实现 TLS</p>

<p>帮助说明：<a href="https://233boy.com/sing-box/no-auto-tls/">sing-box 脚本 no-auto-tls 参数帮助说明</a></p>

<h2 id="name">[name]</h2>

<p>试想一虾，如果你当前有 233 个 VMess-TCP 配置的时候，如何快速选择其中一个配置呢</p>

<p>当你有多个配置时，你可以使用 <code>[name]</code> 关键词用来匹配相关配置，以便于快速执行 <code>更改，查看，删除</code> 等操作</p>

<p>推荐使用 <code>端口</code> 或者 <code>域名</code> 来匹配，这样更加容易筛选相关配置。</p>

<p>请往下查看会使用到 <code>[name]</code> 的举例</p>

<blockquote>
<p>提醒，如果只匹配到一个配置时则自动选择该配置，否则将显示匹配到的配置列表，要求选择其中一个配置</p>
</blockquote>

<h2 id="change">change</h2>

<p>change 是一个用来更改配置的参数</p>

<p>用法: <code>sb change [name] [option] [args... | auto]</code></p>

<p>提醒：不同的配置可提供更改的相关选项是不同的</p>

<p>[option] 名称及选项说明参数如下：</p>

<table>
<thead>
<tr>
<th>名称</th>
<th>可选参数</th>
<th>用途</th>
<th>auto</th>
</tr>
</thead>

<tbody>
<tr>
<td>full</td>
<td>[&hellip;]</td>
<td>更改多个参数</td>
<td>其他</td>
</tr>

<tr>
<td>id</td>
<td>[uuid]</td>
<td>更改 UUID</td>
<td>是</td>
</tr>

<tr>
<td>host</td>
<td>[domain]</td>
<td>更改域名</td>
<td>-</td>
</tr>

<tr>
<td>port</td>
<td>[port]</td>
<td>更改端口</td>
<td>是</td>
</tr>

<tr>
<td>path</td>
<td>[/path]</td>
<td>更改路径</td>
<td>是</td>
</tr>

<tr>
<td>passwd</td>
<td>[passowrd]</td>
<td>更改密码</td>
<td>是</td>
</tr>

<tr>
<td>key</td>
<td>[Private key] [Public key]</td>
<td>更改密钥</td>
<td>是</td>
</tr>

<tr>
<td>method</td>
<td>[method]</td>
<td>更改加密方式</td>
<td>是</td>
</tr>

<tr>
<td>sni</td>
<td>[domain]</td>
<td>更改 serverName</td>
<td>是</td>
</tr>

<tr>
<td>new</td>
<td>[&hellip;]</td>
<td>更改协议</td>
<td>其他</td>
</tr>

<tr>
<td>web</td>
<td>[domain]</td>
<td>更改伪装网站</td>
<td>-</td>
</tr>
</tbody>
</table>

<p>备注，支持 auto 的即是可以将可选参数设置为 auto，以执行自动更改相关参数</p>

<p>如果 auto 为其他，可选参数请参考 add 参数用法，full 类似于 <code>sb add 当前协议 [...]</code>，new 类似于 <code>sb add [...]</code></p>

<p>举例:</p>

<ul>
<li><p><code>sb change</code> -&gt; 更改配置</p></li>

<li><p><code>sb change tcp</code> -&gt; 更改一个 tcp 相关的配置</p></li>

<li><p><code>sb change tcp port 233</code> -&gt; 更改一个 TCP 配置的端口为 233</p></li>

<li><p><code>sb change tcp port auto</code> -&gt; 更改一个 TCP 配置的端口，并且端口自动创建</p></li>

<li><p><code>sb change tuic id auto</code> -&gt; 更改一个 TUIC 配置的 UUID，并且 UUID 自动创建</p></li>

<li><p><code>sb change tls host 233boy.com</code> -&gt; 更改一个 tls 配置的域名为 233boy.com</p></li>

<li><p><code>sb change tls web example.com</code> -&gt; 更改一个 tls 配置的伪装网站为 example.com</p></li>

<li><p><code>sb change reality sni 1.1.1.1</code> -&gt; 更改一个 reality 配置的 SNI 为 1.1.1.1</p></li>
</ul>

<p>提醒， [option] 名称也支持直接使用</p>

<p>用法：<code>sb [option] [name] [...]</code></p>

<p>举例：</p>

<ul>
<li><p><code>sb id</code> -&gt; 更改 UUID</p></li>

<li><p><code>sb port</code> -&gt; 更改 端口</p></li>

<li><p><code>sb port tcp 233</code> -&gt; 更改一个 tcp 配置的端口为 233</p></li>

<li><p><code>sb id tcp</code> -&gt; 更改一个 tcp 配置的 UUID</p></li>

<li><p><code>sb id tcp auto</code> -&gt; 更改一个 tcp 配置的 UUID，并且 UUID 自动创建</p></li>

<li><p><code>sb host tls 233boy.com</code> -&gt; 更改一个 tls 配置的域名为 233boy.com</p></li>

<li><p><code>sb web tls example.com</code> -&gt; 更改一个 tls 配置的伪装网站为 example.com</p></li>

<li><p><code>sb sni reality 1.1.1.1</code> -&gt; 更改一个 reality 配置的 SNI 为 1.1.1.1</p></li>
</ul>

<blockquote>
<p>更改配置的选项较多，就不一个一个举例了，绝大多数情况下使用 <code>sb change</code> 即可</p>
</blockquote>

<h2 id="info">info</h2>

<p>info 是一个用来查看配置的参数</p>

<p>用法: <code>sb info [name]</code></p>

<p>举例:</p>

<ul>
<li><p><code>sb info</code> -&gt; 查看配置</p></li>

<li><p><code>sb info tcp</code> -&gt; 查看一个 tcp 配置</p></li>

<li><p><code>sb info tuic</code> -&gt; 查看一个 tuic 配置</p></li>

<li><p><code>sb info tls</code> -&gt; 查看一个 tls 配置</p></li>
</ul>

<h2 id="import">import</h2>

<p>import 是一个用来导入 xray/v2ray 脚本配置的参数，方便统一管理</p>

<p>使用: <code>sb import</code></p>

<p>仅限使用本人(233boy)的 xray/v2ray脚本创建的配置可自动导入</p>

<p>仅部分配置可实现自动导入，并且已导入的配置，将在原脚本上无法查看或管理</p>

<h2 id="url">url</h2>

<p>url 是一个生成配置的 URL 链接的参数</p>

<p>用法: <code>sb url [name]</code></p>

<p>举例:</p>

<ul>
<li><p><code>sb url</code> -&gt; 查看配置的 URL 链接</p></li>

<li><p><code>sb url tcp</code> -&gt; 查看一个 tcp 配置的 URL 链接</p></li>

<li><p><code>sb url hy</code> -&gt; 查看一个 Hysteria2 配置的 URL 链接</p></li>

<li><p><code>sb url tls</code> -&gt; 查看一个 tls 配置的 URL 链接</p></li>
</ul>

<h2 id="qr">qr</h2>

<p>qr 是一个用来生成配置的二维码的参数</p>

<p>用法: <code>sb qr [name]</code></p>

<p>举例:</p>

<ul>
<li><p><code>sb qr</code> -&gt; 查看配置的二维码</p></li>

<li><p><code>sb qr tcp</code> -&gt; 查看一个 tcp 配置的二维码</p></li>

<li><p><code>sb qr hy</code> -&gt; 查看一个 Hysteria2 配置的二维码</p></li>

<li><p><code>sb qr tls</code> -&gt; 查看一个 tls 配置的二维码</p></li>
</ul>

<h2 id="del">del</h2>

<p>del 是一个用来删除配置的参数</p>

<p>用法: <code>sb del [name]</code></p>

<p>举例:</p>

<ul>
<li><p><code>sb del</code> -&gt; 删除配置</p></li>

<li><p><code>sb del tcp</code> -&gt; 删除一个 tcp 配置</p></li>

<li><p><code>sb del tuic</code> -&gt; 删除一个 tuic 配置</p></li>

<li><p><code>sb del tls</code> -&gt; 删除一个 tls 配置</p></li>
</ul>

<blockquote>
<p>谨慎使用此选项</p>
</blockquote>

<h2 id="ddel">ddel</h2>

<p>ddel 是一个用来删除多个配置的参数</p>

<p>用法: <code>sb ddel [name...]</code></p>

<p>举例:</p>

<ul>
<li><p><code>sb ddel</code> -&gt; 删除配置</p></li>

<li><p><code>sb ddel tcp tuic</code> -&gt; 同时删除一个 tcp，一个 tuic 配置</p></li>
</ul>

<p>提醒，此处的 <code>[name]</code> 只有匹配到相关配置是唯一时，才会执行删除</p>

<p>例如，假设你当前有两个 tcp 配置，使用 <code>sb ddel tcp</code> 是不会删除任何文件的</p>

<blockquote>
<p>谨慎使用此选项</p>
</blockquote>

<h2 id="gen">gen</h2>

<p>gen 参数跟 add 参数用法一样，但是 gen 参数只返回 JSON 内容，不会创建配置，仅供测试使用</p>

<p>用法：<code>sb gen [protocol] [args... | auto]</code></p>

<p>举例：</p>

<ul>
<li><code>sb gen ss</code><br /></li>
<li><code>sb gen tcp</code><br /></li>
<li><code>sb gen hy2</code><br /></li>
<li><code>sb gen tuic</code><br /></li>
<li><code>sb gen reality 2333</code><br /></li>
<li><code>sb gen vws 233boy.com</code><br />
<br /></li>
</ul>

<h2 id="bbr">bbr</h2>

<p>bbr 参数是启用 BBR 优化的</p>

<p>使用: <code>sb bbr</code></p>

<h2 id="bin">bin</h2>

<p>bin 参数是直接调用 sing-box 核心运行相关命令，此参数可完全兼容所有 sing-box 命令</p>

<p>用法：<code>sb bin [...]</code></p>

<p>举例：<code>sb bin help</code></p>

<p>默认兼容的命令： check | completion | format | generate | geoip | geosite | merge | rule-set | run | tools</p>

<p>举例：<code>sb generate uuid</code></p>

<h2 id="fix-config-json">fix-config.json</h2>

<p>fix-config.json 参数是用来修复 config.json 文件的</p>

<p>使用: <code>sb fix-config.json</code></p>

<h2 id="update">update</h2>

<p>update 参数是用来更新的</p>

<p>用法：<code>sb update [core | sh | caddy] [ver]</code></p>

<p>举例:</p>

<ul>
<li><code>sb update</code> -&gt; 更新核心<br /></li>
<li><code>sb update core</code> -&gt; 更新核心<br /></li>
<li><code>sb update core v1.8.13</code> -&gt; 更新核心，使用 v1.8.13 版本<br /></li>
<li><code>sb update sh</code> -&gt; 更新脚本<br /></li>
<li><code>sb update caddy</code> -&gt; 更新 Caddy<br />
<br /></li>
</ul>

<h2 id="log">log</h2>

<p>log 参数是用来查看 sing-box 运行的实时日志</p>

<p>用法: <code>sb log [trace | debug | info | warn | error | fatal | panic | none | del]</code></p>

<p>举例：</p>

<ul>
<li><code>sb log</code> -&gt; 查看日志<br /></li>
<li><code>sb log [level]</code> -&gt; 设定 log 级别<br />
<br /></li>
</ul>

<p>由于每个人日常使用需求不同，为了避免 log 生成太大的文件占用硬盘空间，请考虑使用 <code>sb log del</code> 来删除日志文件；</p>

<p>或者直接使用 <code>sb log none</code> 直接禁止生成 log 文件。</p>

<h2 id="status">status</h2>

<p>status 是查看运行状态的参数</p>

<p>使用：<code>sb status</code></p>

<h2 id="start-stop-restart">start, stop, restart</h2>

<p>start, stop, restart 是管理 sing-box 启动，停止，重启 的参数</p>

<p>用法：<code>sb [start | stop | restart] [caddy]</code></p>

<p>举例：</p>

<ul>
<li><code>sb restart</code> -&gt; 重启 sing-box<br /></li>
<li><code>sb restart caddy</code> -&gt; 重启 Caddy<br />
<br /></li>
</ul>

<h2 id="reinstall">reinstall</h2>

<p>reinstall 是重装脚本的参数</p>

<p>使用: <code>sb reinstall</code></p>

<h2 id="uninstall">uninstall</h2>

<p>uninstall 是卸载脚本的参数</p>

<p>使用：<code>sb uninstall</code></p>

<h2 id="设置dns">设置DNS</h2>

<p>请看：<a href="https://233boy.com/sing-box/sing-box-dns/">sing-box 脚本 DNS 设置</a></p>

<h2 id="中转">中转</h2>

<p>如果你需要使用 A 机器转发流量到 B 机器</p>

<p>那么请看：<a href="https://233boy.com/sing-box/sing-box-direct/">sing-box 脚本中转教程</a></p>

<h2 id="帮助">帮助</h2>

<p>哎呀，不想写了，其他的一些参数用法，请查看帮助</p>

<p>使用：<code>sb help</code></p>

<h2 id="目录">目录</h2>

<p>sing-box 脚本全部身家保存在 /etc/sing-box</p>

<p>脚本：/etc/sing-box/sh<br />
核心：/etc/sing-box/bin<br />
配置：/etc/sing-box/conf</p>

<p>不要为什么不符合 XXX 规则，因为我更想符合一键删除理念。</p>

<h2 id="友情提醒">友情提醒</h2>

<p>如果你添加了 *TLS 协议的配置，请务必设置伪装网站，使用 <code>sb web tls</code> 快速设置伪装网站</p>

<h2 id="伪装网站">伪装网站</h2>

<p>伪装网站是一个反代，指的是打开自己域名的时候显示来自伪装网站的内容</p>

<h2 id="自动-tls-说明">自动 TLS 说明</h2>

<p><a href="https://233boy.com/sing-box/caddy-auto-tls/">sing-box 脚本自动 TLS 帮助说明</a></p>

<h2 id="备份脚本">备份脚本</h2>

<p>考虑到可能会有不可描述的事情发生，你可以将 sing-box 脚本备份一下以防止万一。</p>

<p>Github 地址：<a href="https://github.com/233boy/sing-box" target="_blank">https://github.com/233boy/sing-box</a></p>

<p>你可以 Fork 一份，如果本人一键删库跑路了，你也可以照样正常安装使用</p>

<p>安装命令如下：</p>
<pre><code>wget https://github.com/233boy/sing-box/archive/main.tar.gz -O sing-box-main.tar.gz;tar -zxvf sing-box-main.tar.gz;cd sing-box-main;chmod +x i*;./i* -l</code></pre>
<p>记得要把安装命令中的 <code>233boy</code> 更改成你的 Github 用户名</p>

<h2 id="机场备用">机场备用</h2>

<p>为防止自建节点不可用，推荐购买一个机场作为备用方案，以防止失联</p>

<p>机场推荐： <a href="https://github.com/233boy/v2ray/wiki/justmysocks详细图文购买教程" target="_blank">Just My Socks</a></p>

<p><a href="https://github.com/233boy/v2ray/wiki/justmysocks详细图文购买教程" target="_blank">Just My Socks</a> 是搬瓦工提供的服务，不怕跑路，非国人商家，无须担心 IP 被墙问题。</p>

<p>购买教程：<a href="https://github.com/233boy/v2ray/wiki/justmysocks详细图文购买教程" target="_blank">Just My Socks 详细图文购买教程</a></p>

<h2 id="关注我们">关注我们</h2>

<p>Telegram 频道：<a href="https://t.me/tg2333" target="_blank">https://t.me/tg2333</a></p>

<p>Telegram 群组：<a href="https://t.me/tg233boy" target="_blank">https://t.me/tg233boy</a></p>

<h2 id="反馈问题">反馈问题</h2>

<p><a href="https://github.com/233boy/sing-box/issues" target="_blank">https://github.com/233boy/sing-box/issues</a></p>
</div>