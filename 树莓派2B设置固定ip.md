**<font color=red>不要修改/etc/network/interfaces文件<font>**

在/etc/dhcpcd.conf文件后面增加

![dhcpcd.conf](http://ww1.sinaimg.cn/large/4ff76fc7jw1f1ve5x0i74j20ey03oq3c.jpg)

这里eth0代表板子上的RJ45口的地址

这里要注意 ip地址要根据自己的子网掩码改 而且后面的"/24"也别落下(开始我觉得没用去掉了就不行) 然后domain_name_servers后面还可以加dns地址比如

domain_name_servers=192.168.1.1 8.8.8.8

如果使用无线网卡的 可以再加一套

![dhcpcd.conf2](http://ww4.sinaimg.cn/large/4ff76fc7jw1f1ve5xbywcj20cp03iglu.jpg)


其实也可以把无线网卡的ip地址设置成和网卡一样的 反正应该不会同时使用(应该不会)

树莓派系统 2016-02-09-raspbian-jessie

之所以自己写篇文章来介绍一下 主要是因为中文的文档全部都是教大家修改/etc/network/interfaces

比如这里说的 http://blog.csdn.net/liang890319/article/details/8646125

但是按照上述方法设置固定ip我是失败了

然后到官方论坛上的找到的解绝办法 https://www.raspberrypi.org/forums/viewtopic.php?f=28&amp;amp;t=134190

希望同样设置固定ip失败的同学 不要像我一样搞了一晚上才弄好

2016-02-20 12:41:57 