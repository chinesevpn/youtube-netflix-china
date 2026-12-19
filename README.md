# 2026 在国内看 YouTube、Netflix：卡顿转圈、画质上不去、E106 报错、流量怎么算（持续更新）

> **最后核实：2026 年 12 月 19 日**
> 翻墙以后最常做的事，多半就是看视频。问题也最集中：白天好好的，晚上一到 8 点就转圈；画质死活停在 480p；Netflix 打开就提示「你好像在用 VPN」。这份手册按问题来，把数字和原因讲清楚。
> 网页版：**https://chinesevpn.github.io/youtube-netflix-china/**

> 📌 **推广 · 我自己在用的：[海连 VPN](https://hailianvpn.com/api/aff/click/HLFUWEAR)**
>
> 一键连接，断线自动切到别的节点，有真人客服可以问；19 元起，支付宝、微信都能付；注册送体验时长，从第一次连接才开始计时。
>
> 缺点也写在这：Netflix 能不能看我没法替它保证，要自己用体验时长试；冷门地区节点少，敏感期最严的那几天它一样会波动。为什么选它，见下文[我自己的方案](#我自己的方案)。

**目录**
- [先说结论](#先说结论)
- [为什么会卡：先看要多少网速](#为什么会卡先看要多少网速)
- [YouTube：画质、统计信息、Premium](#youtube画质统计信息premium)
- [Netflix：E106、「你好像在用 VPN」](#netflixe106你好像在用-vpn)
- [看视频要多少流量](#看视频要多少流量)
- [电视上怎么看](#电视上怎么看)
- [常见问题对照](#常见问题对照)
- [我自己的方案](#我自己的方案)
- [常见问题 FAQ](#常见问题-faq)
- [更新记录](#更新记录)

---

## 先说结论

- <strong>看 1080p 要稳定 5 Mbps，4K 要 15 到 20 Mbps</strong>，这是 YouTube 和 Netflix 官方给的数。卡不卡，看的是晚高峰时节点能不能稳住这个速度，不是测速软件里冲一下的峰值。
- <strong>Netflix 在中国不提供服务</strong>，官方名单里写着。能不能看，取决于你的节点 IP 有没有被 Netflix 认出来；被认出来就报 E106。
- <strong>看视频很吃流量</strong>：Netflix 高清每小时最多 3GB，4K 最多 7GB。用按流量计费的工具，一部电影就是几个 G。
- <strong>电视上「投放」常常不灵</strong>，因为很多时候是电视自己去拉视频，电视没翻墙就播不了。

## 为什么会卡：先看要多少网速

两家官方给的推荐网速（都是要「稳定」达到的速度）：

| 清晰度 | YouTube 推荐 | Netflix 推荐 |
|---|---|---|
| 480p | 1.1 Mbps | （官方没单列） |
| 720p | 2.5 Mbps | 3 Mbps |
| 1080p | 5 Mbps | 5 Mbps |
| 4K | 20 Mbps | 15 Mbps |

这些数看着不高，家里宽带随便几百兆。但翻墙以后，你的速度取决于节点到境外那一段，而那一段到了晚上 8 点到 11 点会挤得厉害，这就是大家说的「晚高峰」。白天 4K 都流畅，晚上 720p 都转圈，多半就是这个原因。

几个常见的卡顿原因，按出现频率排：

1. <strong>晚高峰节点拥堵</strong>：换一个人少的节点，或者换个地区试试，同一个工具的不同节点差别可能很大；
2. <strong>节点离得远</strong>：美国节点延迟高，看视频不如香港、日本、新加坡这些近的地区稳；
3. <strong>自动选择节点在来回切</strong>：工具的「自动选择」会在节点之间跳，每跳一次视频就要重新缓冲。看视频时固定一个节点；
4. <strong>分流没走对</strong>：个别工具的规则里没包含某个视频域名，导致一部分请求走了直连，表现是页面能开、视频不动。切到全局模式试一下，能播就是规则的问题；
5. <strong>Wi-Fi 本身不行</strong>：离路由器远、穿墙多，跟翻墙没关系。先在国内视频网站上看 1080p 卡不卡，排除掉这一层。

*参考：[YouTube 帮助：系统要求与推荐网速](https://support.google.com/youtube/answer/78358) · [Netflix 帮助：推荐网速（英文）](https://help.netflix.com/en/node/306)*

## YouTube：画质、统计信息、Premium

<strong>画质上不去，先手动选。</strong>YouTube 默认是「自动」，网速一抖就降到 480p 甚至 360p，降下去以后不一定马上升回来。手动选 1080p，卡了再往下调，比让它自己猜更稳。

<strong>想知道自己实际跑了多少，打开「详细统计信息」。</strong>电脑上在视频画面上点右键，选「详细统计信息」（英文是 Stats for nerds），里面的「连接速度」就是当前实际的下载速度。拿它对照上面那张表，比任何测速软件都准。

<strong>YouTube Premium 能不能买？</strong>按 YouTube 的帮助页面，中国大陆不在 Premium 的可用地区里，香港在。页面还写明，注册时要如实填写所在国家，用 VPN 虚报位置的，订阅可能被取消。所以网上那些「用某某地区节点开低价 Premium」的教程，钱花出去以后随时可能失效，我不建议。

<strong>手机上的 App</strong>：iPhone 国区 App Store 现在还能下 YouTube，但海外 App 下架是一阵一阵的，见 [iPhone 手册里的外区 Apple ID](https://chinesevpn.github.io/iphone-vpn-china/#appleid)；安卓国行手机没有谷歌服务，见 [安卓手册](https://chinesevpn.github.io/android-vpn-china/)。

*参考：[YouTube 帮助：YouTube Premium 可用地区](https://support.google.com/youtube/answer/6307365)*

## Netflix：E106、「你好像在用 VPN」

先说清楚：<strong>Netflix 的官方名单里，中国就在「不提供服务」的那一栏</strong>，和克里米亚、朝鲜、俄罗斯、叙利亚放在一起。所以在国内看 Netflix，本身就不在它的服务范围里，下面说的都是现实情况，不是什么保证。

最常见的报错是这一句：「You seem to be using a VPN or proxy」，意思是「你好像在用 VPN 或代理」，有时候带错误代码 <strong>E106</strong>。Netflix 自己的解释是，VPN 会让你的设备看起来像在别的地方上网。几点要知道：

- <strong>报不报错，看节点 IP</strong>：Netflix 会识别一部分常见的 VPN、机房 IP。同一个工具，换一个节点可能就好了，也可能都不行；
- <strong>含广告的套餐不支持 VPN</strong>，Netflix 帮助页面原话就是这么写的；直播内容也不支持；
- <strong>片库跟着地区走</strong>：连香港节点看到的是香港片库，连美国节点看到的是美国片库，换节点以后片单变了是正常的；
- <strong>别为了解锁频繁换地区</strong>：今天美国、明天日本，账号的推荐和续费都会乱，还可能被要求重新验证。

所以选工具时，「能不能看 Netflix」别信宣传页上的一行字，<strong>用试用时长自己在晚上打开 Netflix 试一试</strong>，能播、不报 E106、1080p 不卡，才算数。

*参考：[Netflix 帮助：哪些地区提供服务（英文）](https://help.netflix.com/en/node/14164) · [Netflix 帮助：提示在用 VPN 或代理（英文）](https://help.netflix.com/en/node/277)*

## 看视频要多少流量

Netflix 官方给的每小时流量上限（每台设备）：

| 画质设置 | 每小时最多 |
|---|---|
| 低 | 0.3 GB |
| 中 | 0.7 GB |
| 高（标清） | 1 GB |
| 高（高清） | 3 GB |
| 高（4K） | 7 GB |

换算一下：<strong>一部两小时的电影，高清最多 6GB，4K 最多 14GB</strong>。手机 App 里有省流量的选项，Netflix 说「自动」大约每 GB 能看 4 小时，「省流量」大约每 GB 能看 6 小时。

这对选工具影响很大：

- <strong>按流量计费的机场</strong>，100G 一个月听着很多，天天晚上看两集高清剧，半个月就见底了；还要看倍率，1.5 倍的节点，同样一集剧扣 1.5 倍的流量；
- <strong>按时长计费、不限流量的</strong>，看视频不用算账，但要问清楚有没有「公平使用」限速之类的条款；
- 手机用流量看的，先把 App 里的画质调低，别让它默认跑高清。

*参考：[Netflix 帮助：看视频用多少流量（英文）](https://help.netflix.com/en/node/87)*

## 电视上怎么看

电视是最麻烦的一块。国内卖的智能电视、电视盒子，系统大多改过，装不了正常的翻墙 App。常见的几条路：

1. <strong>屏幕镜像（最省事）</strong>：用 iPhone 的屏幕镜像、或者安卓的投屏功能，把手机画面整个投到电视上。这时候视频是手机自己在播，手机开着翻墙工具就行。缺点是画质受投屏影响，手机也不能干别的；
2. <strong>电脑接 HDMI</strong>：电脑开翻墙工具，用一根 HDMI 线接电视当显示器，画质最好，也最稳；
3. <strong>App 里的「投放」按钮，常常不灵</strong>：YouTube、Netflix 里那个投放按钮，很多时候是把链接交给电视，让电视自己去拉视频。电视没翻墙，就会一直转圈。这不是你的翻墙工具坏了；
4. <strong>在路由器上翻墙</strong>：一劳永逸，但设置复杂，全家所有设备都走境外，国内网站反而变慢，出了问题也难排查。不熟悉网络的不建议折腾。

## 常见问题对照

| 你看到的 | 多半是什么原因 | 怎么办 |
|---|---|---|
| 白天流畅，晚上 8 点以后转圈 | 晚高峰节点拥堵 | 换人少的节点或近一点的地区，画质先降到 720p |
| 画质一直停在 480p | YouTube 自动画质降下去没升回来 | 手动选 1080p，打开详细统计信息看实际速度 |
| 页面能打开，视频一直黑屏转圈 | 分流规则没包含视频域名，部分请求走了直连 | 切全局模式试试 |
| Netflix 提示在用 VPN，代码 E106 | 节点 IP 被 Netflix 识别了 | 换节点；含广告套餐本身就不支持 VPN |
| 换了节点，Netflix 片单变了 | 片库按地区不同 | 正常现象，固定用一个地区 |
| 手机上能看，电视投放转圈 | 投放是让电视自己拉视频，电视没翻墙 | 改用屏幕镜像，或电脑接 HDMI |

## 我自己的方案

我看 YouTube 用的是[海连 VPN](https://hailianvpn.com/api/aff/click/HLFUWEAR)。对看视频来说，我在意的是这几点：按时长计费，有效期内不限流量，晚上连着看几集高清不用算还剩多少 G；断线会自动切到别的节点，不至于看到一半全断；开着它国内视频 App 照常用（智能分流），不用来回开关；一个账号三台设备，手机、平板、电脑可以同时用。19 元起，支付宝、微信能付，注册送体验时长，从第一次连接才开始计时。

缺点照写：Netflix 能不能看、能看哪个地区的片库，我没法替它保证，Netflix 一直在识别 VPN，今天能看不代表一直能看，买之前请用体验时长在晚上自己试；冷门地区节点少；敏感期最严的那几天，它一样会波动。电视上它也帮不了你，还是得靠投屏或者电脑。

## 常见问题 FAQ

**Q：在国内看 YouTube 1080p 需要多少网速？**
A：YouTube 官方推荐 1080p 稳定 5 Mbps、720p 2.5 Mbps、4K 20 Mbps。翻墙以后要看的是晚高峰时节点能不能稳住这个速度，可以在电脑上右键视频打开「详细统计信息」，看「连接速度」。

**Q：Netflix 提示「You seem to be using a VPN or proxy」或 E106 怎么办？**
A：说明你的节点 IP 被 Netflix 识别为 VPN 或代理了。可以换一个节点试试；含广告的套餐和直播内容本身就不支持 VPN。Netflix 在中国不提供服务，能不能看取决于节点，没有哪家工具能保证一直能看。

**Q：看一部电影要多少流量？**
A：按 Netflix 官方数据，高清每小时最多约 3GB，4K 每小时最多约 7GB，两小时的电影高清最多 6GB、4K 最多 14GB。用按流量计费的机场要特别注意，倍率高的节点扣得更多。

**Q：在国内能买 YouTube Premium 吗？**
A：按 YouTube 帮助页面，中国大陆不在 Premium 的可用地区里，香港在。页面要求注册时如实填写所在国家，用 VPN 虚报位置的订阅可能被取消，所以不建议用低价地区节点开 Premium。

**Q：电视上怎么看 YouTube、Netflix？**
A：国内的智能电视和盒子大多装不了翻墙 App。最省事的是手机屏幕镜像或电脑接 HDMI，这时视频由手机或电脑播放，开着翻墙工具就行。App 里的「投放」常常是让电视自己拉视频，电视没翻墙就会转圈。

## 更新记录

- **2026-12-19**：首次发布（要多少网速与卡顿原因、YouTube 画质与 Premium、Netflix E106、看视频的流量、电视上怎么看、问题对照、FAQ）。

---

> 本手册长期更新，YouTube、Netflix 的规则有变化会补上。觉得有用请 Star ⭐。
> 更多手册：[科学上网手册合集](https://chinesevpn.github.io/) · [VPN 连不上？敏感期自救手册](https://chinesevpn.github.io/china-vpn-not-working/) · [iPhone 怎么翻墙](https://chinesevpn.github.io/iphone-vpn-china/) · [安卓手机怎么翻墙](https://chinesevpn.github.io/android-vpn-china/) · [电脑怎么翻墙](https://chinesevpn.github.io/pc-vpn-china/) · [在中国用 ChatGPT / Claude / Gemini](https://chinesevpn.github.io/chatgpt-vpn-guide/) · [Telegram 在国内怎么用](https://chinesevpn.github.io/telegram-china-guide/) · [快连不能用了怎么办](https://chinesevpn.github.io/letsvpn-alternative/)
> *文中含推广链接，网速、流量和排查方法对任何工具都适用。*
