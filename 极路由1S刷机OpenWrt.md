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

    scp 你的目录/breed-mt7628-hiwifi-hc5661a.bin root@192.168.199.1:/tmp/

然后执行

    mtd -r write breed-mt7628-hiwifi-hc5661a.bin u-boot



scp -o HostKeyAlgorithms=+ssh-rsa -O config.yaml ax6:/etc/test/config.yaml /Users/ssb4455/Downloads/breed-mt7628-hiwifi-hc5661a.bin root@192.168.199.1:/tmp/



也可以直接下载到路由器里

极1

    cd /tmp
    wget http://rssn.cn/roms/uboot/HC6361-uboot.bin
    mtd -r write HC6361-uboot.bin u-boot


极1S 看具体型号


    cd /tmp
    wget http://rssn.cn/roms/uboot/HC5661-uboot.bin
    mtd -r write HC5661-uboot.bin u-boot`

***

    cd /tmp
    wget http://rssn.cn/roms/uboot/HC5661A-uboot.bin
    mtd -r write HC5661A-uboot.bin u-boot


极2

    cd /tmp
    wget http://rssn.cn/roms/uboot/HC5761-uboot.bin
    mtd -r write HC5761-uboot.bin u-boot

极3

`
cd /tmp

wget http://rssn.cn/roms/uboot/HC5861-uboot.bin

mtd -r write HC5861-uboot.bin u-boot
`



***
中间可能涉及到重置之后再次连接SSH报错

    @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
    @ WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED! @
    @@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@
    IT IS POSSIBLE THAT SOMEONE IS DOING SOMETHING NASTY!
    Someone could be eavesdropping on you right now (man-in-the-middle attack)!
    It is also possible that the RSA host key has just been changed.
    The fingerprint for the RSA key sent by the remote host is
    08:98:a9:cc:f8:37:20:6b:b4:b1:6c:3a:15:b9:a9:92.
    Please contact your system administrator.
    Add correct host key in /home/arnold/.ssh/known_hosts to get rid of this message.
    Offending key in /home/arnold/.ssh/known_hosts:2
    RSA host key for 10.18.46.111 has changed and you have requested strict checking.
    Host key verification failed.

这是因为在于原系统建立首次连接时，双方相互记录了对方的公钥（ssh基于非对称密钥技术），在ssh服务主机重装系统后，公钥改变了，任以旧版本公钥的主机自然是无法与新系统连接的。

    rm -f ~/.ssh/known_hosts

删掉记录公钥文件，或者如果你可以判断出known_hosts中原ssh服务器的公钥，删去那部分就可以了

# 安装OpenWrt