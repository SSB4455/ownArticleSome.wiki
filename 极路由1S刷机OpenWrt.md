# 获取设备Root权限开启ssh

[http://192.168.199.1/local-ssh/](http://192.168.199.1/local-ssh/) 获取local_token 打开后别关闭因为刷新后token会变

[http://192.168.199.1/cgi-bin/turbo/proxy/router_info](http://192.168.199.1/cgi-bin/turbo/proxy/router_info) 获取uuid

拿着local_token和uuid到[https://www.hiwifi.wtf/](https://www.hiwifi.wtf/) 获取cloud_token

将获取的cloud_token填到刚才获取local_token的页面提交

如果提交后没有显示“Success: ssh port is 22”就刷新换一个local_token再试一次 
--
注意这里只是开启了临时ssh关闭连接后需要重复上面的操作才能再次连接

# 刷u-boot
[https://breed.hackpascal.net/](https://breed.hackpascal.net/)
查看设备型号 我的极路由1S [breed-mt7628-hiwifi-hc5661a.bin](https://breed.hackpascal.net/breed-mt7628-hiwifi-hc5661a.bin)
把下载到的文件用scp等命令传到路由器的/tmp目录

`
scp 你的目录/breed-mt7628-hiwifi-hc5661a.bin root@192.168.199.1:/tmp/
`

然后执行

`
mtd -r write breed-mt7628-hiwifi-hc5661a.bin u-boot
`

scp -o HostKeyAlgorithms=+ssh-rsa -O config.yaml ax6:/etc/test/config.yaml /Users/ssb4455/Downloads/breed-mt7628-hiwifi-hc5661a.bin root@192.168.199.1:/tmp/

mtd -r write HC5661-uboot.bin u-boot


也可以直接下载到路由器里

极1

    cd /tmp
    wget http://rssn.cn/roms/uboot/HC6361-uboot.bin
    mtd -r write HC6361-uboot.bin u-boot


极1S 看具体型号


    cd /tmp
    wget http://rssn.cn/roms/uboot/HC5661-uboot.bin
    mtd -r write HC5661-uboot.bin u-boot`
 
 
    cd /tmp
    wget http://rssn.cn/roms/uboot/HC5661A-uboot.bin
    mtd -r write HC5661A-uboot.bin u-boot


极2

`
cd /tmp

wget http://rssn.cn/roms/uboot/HC5761-uboot.bin

mtd -r write HC5761-uboot.bin u-boot
`

极3

`
cd /tmp

wget http://rssn.cn/roms/uboot/HC5861-uboot.bin

mtd -r write HC5861-uboot.bin u-boot
`
