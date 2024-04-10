# 在使用Windows电脑热点激活

此方案需使用电脑的无线网卡，如台式机没有无线网卡，就去买一个USB WIFI，如果不支持开启系统原生热点，可以使用网上搜索的免费热点软件进行共享

 > 激活头显需要你的梯子线路支持UDP转发，否则头显无法更新固件‌



## Clash TUN模式
对于不遵循系统代理的软件，开启 TUN 模式将在电脑设置一个虚拟网卡，接管其流量并交由 Clash 处理

 > 日常上网系统代理足够，不需要开启Tun模式，否则容易与游戏加速器等冲突

## 安装服务模式
在 [Clash Verge](https://clashverge.net/) 设置 菜单中找到 服务模式 ，点击 盾牌图标 > Install

安装成功后会显示 Current State: installed

## 开启TUN
在 设置 中将 服务模式 和 Tun模式 选项右侧的开关打开即可

![](https://ocguide.eyw015.com/~gitbook/image?url=https:%2F%2F2866988664-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F5DDHkFN3wUQNWNPrJmFY%252Fuploads%252FRzAJEIZ0nwZDPdlwPk3r%252FQQ%25E6%2588%25AA%25E5%259B%25BE20240314124229.png%3Falt=media%26token=68a57f7d-ece0-4db8-85b1-a72f5ff4ba12&width=768&dpr=1&quality=100&sign=15b00d276793633bedd43f9072d6327b6cff8db75acf57d550f06d31e2fa4c3a)


## 检查虚拟网卡适配器

打开`控制面板`> `网络和 Internet`> `网络和共享中心`> 左侧`更改适配器设置`
，找到名称为
`Meta`
且描述为
`Meta Tunnel`
的适配器，如果显示已启用，说明TUN模式成功开启

![](https://ocguide.eyw015.com/~gitbook/image?url=https:%2F%2F2866988664-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F5DDHkFN3wUQNWNPrJmFY%252Fuploads%252FZj1BSCTqjQjK7kzSmvWN%252Fimage.png%3Falt=media%26token=66064181-c41f-4597-b447-4360eb3c1b90&width=768&dpr=1&quality=100&sign=964d36abe0ecad36e6c2b7d2e983daa998aa1652d8013dffe20233bcb6bcee02)

## 热点共享

然后开启你的WIFI热点，然后会在你的网络适配器中多出一个
`本地连接* <数字>`
且描述为
`Microsoft Wi-Fi ...`
的适配器，这是你的
WIFI热点网络适配器

![](https://ocguide.eyw015.com/~gitbook/image?url=https:%2F%2Ffastly.jsdelivr.net%2Fgh%2FEYW-015%2FOculus-guide-China%2Fimg%2Fclash%2Fclash9.png&width=768&dpr=1&quality=100&sign=e2de01fa537399a8f621d187a522a260497d112a2d2d5f96a9cfcab4ac1a0a18)


右键Clash的
`Meta虚拟网卡` > `属性` > `共享`，勾选
`允许其他网络用户...`
，在下拉菜单中选择之前开启的名称为 
`本地连接* <数字>`
 的
`WIFI热点适配器`
，如果没有下拉菜单，先取消
`允许共享`
，保存关闭之后再回来打开​

![](https://ocguide.eyw015.com/~gitbook/image?url=https:%2F%2Ffastly.jsdelivr.net%2Fgh%2FEYW-015%2FOculus-guide-China%2Fimg%2Fclash%2Fclash10.png&width=768&dpr=1&quality=100&sign=30bc50f90f17f3ea5cd512c7224fe5883961e2b18797c7efd079257b24208030)

设置完成，将你的头显连接至你的电脑WIFI热点，即可正常连接网络


***

# 至此你已经成功开启了带UDP转发的魔法Wi-Fi，但是依旧有可能在Quest头显中看到“网络受限”

那是因为有可能头显去访问time.facebook.com:123 结果没有反应导致无法同步时间

我是在魔法后台查看连接流量的时候发现的

## 原理

将Facebook时间服务器地址

time.facebook.com

解析至国内时间服务器，以获取正确的时间回应，从而解决网络受限的问题

### 阿里云时间服务器地址

    203.107.6.88 ntp.aliyun.com
    120.25.115.20 ntp1.aliyun.com

## Clash Hosts修改解析的方案

使用Clash内置DNS解析功能，通过修改配置对NTP域名进行解析

在 Clash Verge 的 `订阅` 中 > 右键 `订阅配置` > `编辑文件`，将下面的代码粘贴进配置文件并保存

> 可`新建`一份`Local`配置，将`机场订阅`的所有内容复制到`Local`里面再修改，避免订阅更新将已修改的内容覆盖丢失

![](https://ocguide.eyw015.com/~gitbook/image?url=https:%2F%2F2866988664-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F5DDHkFN3wUQNWNPrJmFY%252Fuploads%252Fu3Rbyjxgm7tzYwburUrs%252Fimage.png%3Falt=media%26token=ef5684ce-9123-410a-89a3-c1b89d1ed841&width=768&dpr=1&quality=100&sign=1deaffb0266a891ede925209075c3ba3a8a4055b99be97d7565d50cfe6b13298)

使用 `Meta内核` 需在配置中添加域名嗅探

    sniffer:
      enable: true
      force-dns-mapping: true
      parse-pure-ip: true
      sniff: {HTTP: {ports: [80, 8080-8880], override-destination: true}, TLS: {ports: [443, 8443]}, QUIC: {ports: [443, 8443]}}
      #个人测试不添加sniff段会导致安卓设备无法正常上网，电脑正常，未深入测试，原因不明
      skip-domain: ['Mijia Cloud']


### 修改NTP解析

    hosts:
      'time.facebook.com': 120.25.115.20

或者 (`需使用Meta内核`)

    hosts:
        'time.facebook.com': <你的电脑IP>
    ntp:
        enable: true
        write-to-system: false
        server: ntp1.aliyun.com
        port: 123
        interval: 30


### 示例：

![](https://ocguide.eyw015.com/~gitbook/image?url=https:%2F%2F2866988664-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F5DDHkFN3wUQNWNPrJmFY%252Fuploads%252FsDPo1CSB5qHYUrxKIwvb%252Fimage.png%3Falt=media%26token=7820320a-c407-4284-8b15-653164ea6afc&width=768&dpr=1&quality=100&sign=574579d4af135b33f9f5fc5baff69a7cf60928b5a6976cf1a1cfb1d7287e31e1)

然后点击右上角的`火焰图标`(重新激活订阅)


## 设置Quest代理

将Facebook的NTP服务器地址修改解析完成后，把`Clash 设置`中的`局域网连接`打开

![](https://ocguide.eyw015.com/~gitbook/image?url=https:%2F%2F2866988664-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F5DDHkFN3wUQNWNPrJmFY%252Fuploads%252Fyth7s3pRXzEZo7r7mIcA%252Fimage.png%3Falt=media%26token=28d8e145-9950-422a-8123-3d762732f600&width=768&dpr=1&quality=100&sign=aaaaa4430207e9d35a18beb03905a328ffb5ec0756c893970ad96015820eb604)

将Quest头显连接至与`电脑相同的WiFi路由器`

然后在Quest中，编辑当前连接的WiFi设置

将`代理`改为`手动`，把`电脑的IP`和`端口`输入进去即可

> Clash Verge 默认端口 7897，Clash安卓 默认端口 7890

![](https://ocguide.eyw015.com/~gitbook/image?url=https:%2F%2F2866988664-files.gitbook.io%2F%7E%2Ffiles%2Fv0%2Fb%2Fgitbook-x-prod.appspot.com%2Fo%2Fspaces%252F5DDHkFN3wUQNWNPrJmFY%252Fuploads%252F9ElGSfpWfEG6VOviHp9V%252Fimage.png%3Falt=media%26token=62e48a5b-997a-4102-b5a4-75325c2da167&width=768&dpr=1&quality=100&sign=8225bec30d4df94029c2a99c608814c5961aae4892a069f49b2a383481ef5dbb)


参考

[🖥️电脑热点激活](https://ocguide.eyw015.com/quest-guide/udp-hotspot)

[NTP解析激活(无需UDP)](https://ocguide.eyw015.com/quest-guide/ntp-server)

