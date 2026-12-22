**翻墙软件 软路由 mihomo / singbox 配置 防DNS泄漏、分流规则 全平台 机场推荐 静态住宅**


域名分类规则集yaml，已全部改成classical格式，openclash 的yaml、shadowrocket小火箭配置conf 都可以引用；

域名分流规则集json，作为给singbox用的文件，karing等可以在分流规则详情内再添加引用；


-----------------------------------------------------------

singbox不支持在线订阅，使用起来需要其他配套，不然很麻烦；

singboxR 支持在线订阅，不过更新没那么快，也够用也能用；

mihomo **主流**内核一如既往的生态丰富完整，很好手搓分流规则配置文件；

-----------------------------------------------------------

openclash 图形，很臃肿庞大，直连流量也过内核，易卡顿；

Nikki     图形，简单清晰，直连流量不过内核，不易卡顿；

shellcrash  命令行shh，吃存储更小；

---------------------------------------------------------------------------------------------------------------------

**0、Nikki（mihomo）简单好用.最满意（2026.12.12）**

openwrt，支持直连流量不过内核，界面更简洁，要求OpenWrt >= 24.10  Linux Kernel >= 5.13   firewall4

访问控制  配置文件混入  配置文件编辑器  定时重启，rule-local.yaml也通用，支持前置，后置，链式代理

当你玩转了openclash，理解了，最终会选择这个的！

玩这个得先会手搓配置文件，属于后期稳定使用。

---------------------------------------------------------------------------------------------------------------------

**1、openclash（mihomo），功能丰富**

openwrt，openclash代理软件，开源免费，软路由安装 **小白入门首选，但是也得学**，至少报错日志写的明明白白，其他passwall homeproxy 都好反人类，那么复杂

有图形界面，入门较为简单，mihomo内核手搓分流规则简单，支持前置，后置，链式代理

rule-local.yaml 不会受订阅转化服务器干扰节点参数，不怕订阅泄漏，直接下载，自己按要求添加机场订阅链接 和 机场名称，导入openclash，启用

meta-rule.ini openclash在线订阅自定义模板，转换机场订阅文件，让机场节点与分流规则重新生成配置文件，模板链接https://raw.githubusercontent.com/heimian0722-hash/clashrule/main/meta-rule.ini

---------------------------------------------------------------------------------------------------------------------


**2、shellcrash（mihomo/singboxR/singbox）极致轻量**

openwrt，直连流量不过核心，不会卡死响应，整体文件小，占用资源、存储、内存低，支持xudp UoT；

SHH界面，安装升级都是命令行，没有图形界面，只有面板可以选择分组节点，只能上传导入运行； 直接让ai给你转换

rule-local.yaml也通用mihomo内核，极致轻量，存储空间小的可以用这个，支持前置，后置，链式代理

---------------------------------------------------------------------------------------------------------------------

**3、karing（singbox）**

免费，支持IOS\MAC\Android\Windows\Linux，核心闭源

支持前置，后置，链式代理

设置好DNS及分流即可达成效果，开发项目地址https://github.com/KaringX

推荐它，因为支持多端配置同步，支持webdav同步，跨设备同步分流规则，支持扫码局域网同步配置；

唯独没有软路由版本哈~不过用起来不冲突

---------------------------------------------------------------------------------------------------------------------

**4、shadowrocket 小火箭（闭源内核）**

**收费2.99刀**，仅支持ios ipad mac，相当强大，支持所有协议，全兼容，也能前置代理，tailsacle

lazy-0.conf配置文件，懒人配置，补充修改了自身需求部分，可以模仿着改，自己放github自己用

引用yaml规则集也行，限制classcial

---------------------------------------------------------------------------------------------------------------------

**5、clash-防DNS泄漏.yaml**

----clash多端共用配置文件模板（理论上适用于所有mihomo）

---------------------------------------------------------------------------------------------------------------------

**6、clash verge（mihomo）**

免费，首选----全局扩展脚本防DNS泄露-xiaolin007.js

----Windows/MAC-clash verge 全局扩展脚本  .js脚本文件

----优先用xiaolin007分地区版本，acrtion版本需要开启严格路由，xiaolin007版本可直接使用

----代理-规则-全局扩展脚本，右键编辑，直接粘贴替换原来的，保存即可

---------------------------------------------------------------------------------------------------------------------

**7、Stash （Clash）**

----Stash-防DNS泄露.ini 软件**收费**，ios美区5.99刀，mac端更贵188，功能强大，但是入门需要时间，不是很推荐

----iOS/MAC-stash自行复制代码，需要添加机场信息，改成yaml导入Stash，选用更新，启动


---------------------------------------------------------------------------------------------------------------------


还有很多很多比如等等等，但是你只要学会一个，每个弄懂都需要时间，问清楚自己核心需求。


我是懒，学会这些完全够用，不能满足的就抛弃了~比如就算花了钱的stash，可能很好，但是我其他用的顺手，就没有花时间去研究了，重点是自己用的顺手，想顺手，分流规则是避免不了的，免费的软件绝对够用了


目前居家就是，爱快主路由，虚拟机安装旁路由immortalwrt，nikki代理分流，移动设备及主力电脑全接入旁路由，出门就小火箭（负一屏有启动快捷卡片）和 karing随机搭配，或者tailsacle直接接入内网代理

---------------------------------------------------------------------------------------------------------------------


**机场推荐**

量大管饱，稳定没有断联过，节点都很多，有低倍率0.1，三家价格都差不多

2元/月100G 试用看看，推荐不限时长1000g/20元；低倍率计算下来可以用很久，已经用2年

良心云：基本没有低倍率，月付涨价6元/月，不限时长还是没变1000g/21元

一分、赔钱 低倍率节点最多，首推这2个，美日港新 默认都有

一分，英、台、法、德、巴西、荷兰；

赔钱，台；

良心，韩、英、台；



一分--节点数量与质量如下，https://xn--4gqx1hgtfdmt.com/#/register?code=QcT04cnC

<img width="373" height="527" alt="image" src="https://github.com/user-attachments/assets/4934d922-129b-4e74-8dfc-f9c5716a45a7" />




赔钱--节点数量与质量如下，https://xn--mes358aby2apfg.com/register?code=MC4TqXoR&cover=sfw

<img width="370" height="590" alt="image" src="https://github.com/user-attachments/assets/5b1054ea-1909-4824-b85a-8fa02557b1fb" />




良心云--节点数量与质量如下，https://xn--9kqz23b19z.com/#/register?code=AG9fYtSj

<img width="375" height="596" alt="image" src="https://github.com/user-attachments/assets/061eb2e6-111b-4330-80db-dea72ae2b871" />


---------------------------------------------------------------------------------------------------------------------


**静态住宅ip推荐**

目前我在用家宽云，但也是备用，其他都是以前测试过的，纯属告知使用体验结果

**1、家宽云**

https://vpn.qianlink.link/?ref=NHTQBZJRZC

月付或永不过期流量流量，专门节点拉wificalling，纯净度可过银行要求，没有保证100%通过所有，每日还能签到送积分可兑换永久流量

<img width="887" height="773" alt="image" src="https://github.com/user-attachments/assets/ac600010-9a63-4c5e-ac27-6bd0f43793ff" />

<img width="1191" height="546" alt="image" src="https://github.com/user-attachments/assets/9f8489ed-c48f-4899-ae36-2d4be2f090a9" />


**2、wcloud**

https://wcloud.me/register?aff=vBK2oVdw

纯净度目前机场遇到的最高，但是只有月付，没有永久 5倍 月付21/100G（20G）

<img width="892" height="690" alt="image" src="https://github.com/user-attachments/assets/138a6528-f52e-4fc7-887d-f8d71ecf919f" />


**3、iproyal**

https://iproyal.cn/?r=heimian

8美元/G，此站有移动流量代理，权重比住宅ip更高，略贵（按最低1G价格），堪比漫游流量价格了，流量有效期就1个月，适合用于银行信用卡申请；


**4、webshare**

https://www.webshare.io/?referral_code=82rvy9fqt974

1.54美元/月，250g流量一个月，ip可以替换20个，取消退款自己点就行

替换方式只有按ip端，按国家，按运营商筛选，范围太大，不好按州级筛选；

必须前置代理才能连接；找ip就得找好久~也有质量高的，慢慢找；


vps适合自己做代理长期使用，也有很便宜20美元一年的，但是欺诈分60+，刷视频合适，机场ip一样水平；还是优选双住宅、欺诈分低，重点看你用在哪里


---------------------------------------------------------------------------------------------------------------------

**ip检测评分**

检测纯净度，多数忽悠人，综合判断

https://ipsuper.com/    这个站，85分往上就算不错，银行重点看欺诈

https://iplark.com/

指纹浏览器环境检测

https://ping0.cc/en/env

---------------------------------------------------------------------------------------------------------------------

**静态住宅代理软件**
socks5 前置代理支持较好的推荐软件

ios端 shadowrocket

安卓端 nekobox、v2rayN

windows nekoray、v2rayN

如果分配的端口号很高5位数，能找客服改到4位数以下，低位端口号试着看能不能直连，有时能通；

---------------------------------------------------------------------------------------------------------------------

**以下是Nikki设置 旁路由**

配置文件与openclash同一个yaml

<img width="1032" height="802" alt="image" src="https://github.com/user-attachments/assets/aabcb336-e6da-489c-9cd6-4a4ba7d1c6fa" />
<img width="1003" height="579" alt="image" src="https://github.com/user-attachments/assets/614b42ec-4b90-41a4-9fc6-8b23c7c2d7bd" />
<img width="1030" height="843" alt="image" src="https://github.com/user-attachments/assets/7d313aec-85c3-4f41-ba4d-c5b0eaabbbb3" />
<img width="949" height="703" alt="image" src="https://github.com/user-attachments/assets/329897cb-8841-49cc-ad77-b6a1cc421b1e" />
<img width="1012" height="684" alt="image" src="https://github.com/user-attachments/assets/23523109-c8d4-4643-b2d6-e12732e72a38" />
<img width="999" height="613" alt="image" src="https://github.com/user-attachments/assets/b5aaaa17-6489-491a-b35c-072cc16cc008" />
<img width="985" height="850" alt="image" src="https://github.com/user-attachments/assets/aa7c2b0b-2f23-44d3-80f1-ef46cdbee906" />

<img width="973" height="607" alt="image" src="https://github.com/user-attachments/assets/4bf86997-66dc-4f5b-99c6-9b059f95a34c" />
<img width="972" height="621" alt="image" src="https://github.com/user-attachments/assets/9dcab401-a500-46df-9f8d-8aa7580dba37" />
<img width="944" height="869" alt="image" src="https://github.com/user-attachments/assets/8b46ad2c-797c-42be-a650-0600cf2005a9" />
<img width="945" height="583" alt="image" src="https://github.com/user-attachments/assets/5b123b5c-55a3-4bd4-9291-d68e0e2bfcd9" />
<img width="922" height="204" alt="image" src="https://github.com/user-attachments/assets/b133036c-10da-4b77-99fe-d2c856221afe" />
代理配置
<img width="633" height="583" alt="image" src="https://github.com/user-attachments/assets/f3355f3b-19a3-4b49-86e4-a422f9a33e20" />
<img width="1015" height="640" alt="image" src="https://github.com/user-attachments/assets/2b33e1ab-1a61-43c0-b992-364c8e0eb176" />
<img width="1005" height="445" alt="image" src="https://github.com/user-attachments/assets/19d6b5d1-414b-4b9d-b265-d28fb1dfe424" />
<img width="660" height="499" alt="image" src="https://github.com/user-attachments/assets/75ba8853-9fb1-488d-ac4f-4017259aeb47" />
<img width="605" height="866" alt="image" src="https://github.com/user-attachments/assets/c85dad27-4b72-4e22-a5c1-e0cfd912c7ad" />





----------------------------------------------------------------------------------------------------------------------------------------


**以下openclash设置（旁路由）**

<img width="796" height="568" alt="image" src="https://github.com/user-attachments/assets/22d00e8d-eb58-4c1f-b174-c4d327278582" />
<img width="1407" height="723" alt="image" src="https://github.com/user-attachments/assets/34347c3e-89a8-463a-b3d7-c7e685ecbbd8" />
<img width="1291" height="873" alt="image" src="https://github.com/user-attachments/assets/3111bdf4-28f0-47a8-bbd0-c0937d8c7d8b" />
<img width="1405" height="337" alt="image" src="https://github.com/user-attachments/assets/86c5665b-1732-4862-8adc-3b54b49d6ee6" />
<img width="1383" height="159" alt="image" src="https://github.com/user-attachments/assets/007f5349-f4eb-47f8-bed3-041e23ee9f91" />
<img width="1371" height="254" alt="image" src="https://github.com/user-attachments/assets/dede6e91-81ef-4a4b-a57a-55ef3bd3b009" />
<img width="1406" height="246" alt="image" src="https://github.com/user-attachments/assets/39764a5e-9e0c-46d1-9a5f-aa5e3b21cd4c" />
<img width="1517" height="898" alt="image" src="https://github.com/user-attachments/assets/a2832404-7c14-47c2-a3fc-1276f7d67b2f" />
<img width="1413" height="515" alt="image" src="https://github.com/user-attachments/assets/cd6482dc-d02e-43a9-8b77-59e9d893bc5a" />
<img width="1417" height="301" alt="image" src="https://github.com/user-attachments/assets/06c4d57a-67ff-4588-8c45-8503c124743b" />

**github地址修改，设置代理cdn服务器，cnd加速更新比较慢，缓存24小时左右；如果需要快速更新规则集、且已有科学网络环境就禁用**
<img width="743" height="911" alt="image" src="https://github.com/user-attachments/assets/6c29f1ac-6f8e-49ee-bc1e-ee56b0fcdf37" />

<img width="954" height="906" alt="image" src="https://github.com/user-attachments/assets/06f33e73-5acf-4bd4-83f3-d05763a61335" />

**Nameserver-Policy域名清单**
'iosapps.itunes.apple.com': [https://dns.alidns.com/dns-query, https://doh.pub/dns-query]

'osxapps.itunes.apple.com': [https://dns.alidns.com/dns-query, https://doh.pub/dns-query]

'swcdn.apple.com': [https://dns.alidns.com/dns-query, https://doh.pub/dns-query]

'+.aaplimg.com': [https://dns.alidns.com/dns-query, https://doh.pub/dns-query]

'+.cdn-apple.com': [https://dns.alidns.com/dns-query, https://doh.pub/dns-query]

'+.mzstatic.com': [https://dns.alidns.com/dns-query, https://doh.pub/dns-query]

'+.icloud-content.com': [https://dns.alidns.com/dns-query, https://doh.pub/dns-query]

"geosite:steam@cn": [https://dns.alidns.com/dns-query, https://doh.pub/dns-query]

"geosite:microsoft@cn": [https://dns.alidns.com/dns-query, https://doh.pub/dns-query]

"geosite:geolocation-!cn": [https://8.8.8.8/dns-query, https://1.1.1.1/dns-query]

"geosite:google": [https://8.8.8.8/dns-query, https://1.1.1.1/dns-query]

'+.3gppnetwork.org': [https://8.8.8.8/dns-query, https://1.1.1.1/dns-query]

'+.att.com': [https://8.8.8.8/dns-query, https://1.1.1.1/dns-query]

'+.att.net': [https://8.8.8.8/dns-query, https://1.1.1.1/dns-query]

'+.attccc.com': [https://8.8.8.8/dns-query, https://1.1.1.1/dns-query]

'+.t-mobile.com': [https://8.8.8.8/dns-query, https://1.1.1.1/dns-query]

'+.t-mo.co': [https://8.8.8.8/dns-query, https://1.1.1.1/dns-query]

'+.tmomail.net': [https://8.8.8.8/dns-query, https://1.1.1.1/dns-query]

'+.vzwwo.com': [https://8.8.8.8/dns-query, https://1.1.1.1/dns-query]

'+.redpocket.com': [https://8.8.8.8/dns-query, https://1.1.1.1/dns-query]

'+.goredpocket.com': [https://8.8.8.8/dns-query, https://1.1.1.1/dns-query]

'+.ess.apple.com': [https://8.8.8.8/dns-query, https://1.1.1.1/dns-query]

'+.ls.apple.com': [https://8.8.8.8/dns-query, https://1.1.1.1/dns-query]

'gs-loc.apple.com': [https://8.8.8.8/dns-query, https://1.1.1.1/dns-query]

'+.albert.apple.com': [https://8.8.8.8/dns-query, https://1.1.1.1/dns-query]

'+.idemia.io': [https://8.8.8.8/dns-query, https://1.1.1.1/dns-query]

<img width="739" height="748" alt="image" src="https://github.com/user-attachments/assets/f2bb33cb-42f7-4a44-9f22-1c7d21ecdee2" />
<img width="702" height="726" alt="image" src="https://github.com/user-attachments/assets/30106480-5c89-4346-a67b-b75d3d1782b8" />
<img width="685" height="277" alt="image" src="https://github.com/user-attachments/assets/c47d73ca-22c0-49cb-9c61-bafdaaa4a8f4" />


**三个DNS服务器组全部取消，不贴图了别漏了设置，用上游主路由分配的默认dns**

<img width="1611" height="676" alt="image" src="https://github.com/user-attachments/assets/cc5651c5-cd86-4119-8ffb-bb5eb002a39f" />
订阅添加设置

<img width="629" height="777" alt="image" src="https://github.com/user-attachments/assets/fcd6c579-c95c-4bb8-b1b8-3375c8357e45" />

就以上设置，再不懂很多讲解的





