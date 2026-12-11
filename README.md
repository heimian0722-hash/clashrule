**Clash防DNS泄漏 DNS配置、分流规则 全平台IOS\MAC\Android\Windows\Linux\Openwrt 机场推荐 静态住宅**

**1、clash-防DNS泄漏.yaml**
----clash多端共用配置文件模板（理论上适用于所有mihomo(clash.meta) 开发的软件 ）


**2、本地-rule模板.yaml、meta-rule.ini**
----openclash，开源免费，软路由首选

----本地-rule.yaml 不会受订阅转化服务器干扰节点参数，不怕订阅泄漏，直接下载，自己按要求添加机场订阅链接 和 机场名称，导入openclash，启用 **目前在用**

----meta-rule.ini openclash在线订阅转换模板，直接食用https://raw.githubusercontent.com/heimian0722-hash/clashrule/main/meta-rule.ini


域名分类规则集yaml，已全部改成classical格式，openclash 的yaml、shadowrocket小火箭配置conf 都可以引用；

域名分流规则集json，作为给singbox用的文件，karing等可以在分流规则详情内再添加引用；


**3、全局扩展脚本防DNS泄露-xiaolin007.js**

----**clash verge软件免费，首选**
----Windows/MAC-clash verge 全局扩展脚本  .js脚本文件
----优先用xiaolin007分地区版本，acrtion版本需要开启严格路由，xiaolin007版本可直接使用
----代理-规则-全局扩展脚本，右键编辑，直接粘贴替换原来的，保存即可

**4、Stash-防DNS泄露.ini**

----**Stash软件收费**，ios美区5.99刀，mac端更贵188，但是确实功能强大
----iOS/MAC-stash自行复制代码，需要添加机场信息，改成yaml导入Stash，选用更新，启动

**5、karing（支持IOS\MAC\Android\Windows\Linux）**

----**karing软件免费，首选**
----设置好DNS及分流即可达成效果，开发项目地址https://github.com/KaringX
----karing Android/ios/Windows测试通过没问题，但mac端存在dns泄露（可能我mac系统版本太老的问题，目前设备较老，就只能到13），mac/linux自行测试使用；


**6、lazy-0.conf**

**shadowrocket 配置文件，懒人配置，补充修改了自身需求部分，可以模仿着改，自己放github自己用**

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





**静态住宅ip推荐**

**1、家宽云**

https://vpn.qianlink.link/?ref=NHTQBZJRZC

月付或永不过期流量流量，专门节点拉wificalling，纯净度可过银行要求，没有保证100%通过所有

<img width="887" height="773" alt="image" src="https://github.com/user-attachments/assets/ac600010-9a63-4c5e-ac27-6bd0f43793ff" />

<img width="1191" height="546" alt="image" src="https://github.com/user-attachments/assets/9f8489ed-c48f-4899-ae36-2d4be2f090a9" />


**2、wcloud**

https://wcloud.me/register?aff=vBK2oVdw

纯净度目前机场遇到的最高，但是只有月付，没有永久 5倍 月付19/100G（20G）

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




**ip检测评分**

检测纯净度，多数忽悠人，综合判断

https://ipsuper.com/    这个站，85分往上就算不错，银行重点看欺诈

https://iplark.com/

指纹浏览器环境检测

https://ping0.cc/en/env


**静态住宅代理软件**
socks5 前置代理支持较好的推荐软件

ios端 shadowrocket

安卓端 nekobox、v2rayN

windows nekoray、v2rayN

如果分配的端口号很高5位数，能找客服改到4位数以下，低位端口号试着看能不能直连，有时能通；



以下我openclash设置（旁路由，性能上强，不会dns泄露）
<img width="1088" height="840" alt="捕获" src="https://github.com/user-attachments/assets/fe657b09-a9ac-4f87-94dc-8e39a00a7ba7" />
<img width="956" height="719" alt="image" src="https://github.com/user-attachments/assets/c67a6bfb-dd7f-45dd-87c4-538201328d0f" />
<img width="750" height="257" alt="image" src="https://github.com/user-attachments/assets/f7220e03-2ced-4c1d-9590-f17c19e03cdc" />
<img width="992" height="238" alt="image" src="https://github.com/user-attachments/assets/33b139c2-8dab-42b5-8243-24058e58ca5d" />
<img width="796" height="568" alt="image" src="https://github.com/user-attachments/assets/22d00e8d-eb58-4c1f-b174-c4d327278582" />
<img width="1472" height="712" alt="image" src="https://github.com/user-attachments/assets/842af5fb-5341-44b5-9e95-fe57c582ddd4" />
<img width="1414" height="873" alt="image" src="https://github.com/user-attachments/assets/3303a45d-26b2-49e2-8abd-217b0581c7c1" />
<img width="954" height="906" alt="image" src="https://github.com/user-attachments/assets/06f33e73-5acf-4bd4-83f3-d05763a61335" />

**Nameserver-Policy**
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
'+.akamaihd.net': [https://8.8.8.8/dns-query, https://1.1.1.1/dns-query]
'+.akamaized.net': [https://8.8.8.8/dns-query, https://1.1.1.1/dns-query]
'+.edgesuite.net': [https://8.8.8.8/dns-query, https://1.1.1.1/dns-query]
'+.edgekey.net': [https://8.8.8.8/dns-query, https://1.1.1.1/dns-query]


**GEO数据库、大陆白名单 全部开启订阅，不贴图了别漏了设置**

**github地址修改，设置代理cdn服务器，缺点：更新慢，缓存24小时左右；如果需要快速更新规则集、且已有科学网络环境就禁用**

<img width="935" height="805" alt="image" src="https://github.com/user-attachments/assets/b7bc6534-a9f7-4ca1-bc79-45da5ab6ddff" />
<img width="899" height="858" alt="捕获" src="https://github.com/user-attachments/assets/13c2a85d-2c06-4fc9-abc0-61ed747bb82c" />
<img width="952" height="758" alt="image" src="https://github.com/user-attachments/assets/5dcb0c99-dd67-491d-a68c-58d415b6df22" />

**三个DNS服务器组全部取消，不贴图了别漏了设置，用上游主路由分配的默认dns**

<img width="1611" height="676" alt="image" src="https://github.com/user-attachments/assets/cc5651c5-cd86-4119-8ffb-bb5eb002a39f" />
订阅添加设置

<img width="629" height="777" alt="image" src="https://github.com/user-attachments/assets/fcd6c579-c95c-4bb8-b1b8-3375c8357e45" />

就以上设置，再不懂很多讲解的
