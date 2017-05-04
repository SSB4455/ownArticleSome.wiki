树莓派发送自身状态到Yeelink!
===================

 [**Yeelink**](http://www.yeelink.net/)
-------------
是一个物联网云服务平台
现在可以免费的接入设备 增加传感器就可以查看设备的情况

![yeelinkuserguide](http://ww2.sinaimg.cn/large/4ff76fc7jw1f1blk3mhzpj20pj05mjs7.jpg)



> **python代码**
> <code>import os
> 
> </code>

这条获取树莓派cpu使用率的代码 
<code>os.popen("top -n1 | awk '/Cpu\(s\):/ {print $2}'").readline().strip()</code>
在后台运行的时候不能用


在做的时候我发现一个问题 就是我在用top命令的时候 如果是只输出一次的 像是top -n1
这种的 在短时间内(一个小时) cpu使用率会是固定的 比如1.7% 不管我是否使用 很奇怪
但是我重启之后好过一次 但是等运行一段时间之后就又那样了 不知道怎么回事


开机启动
-------------
> sudo nano /etc/rc.local

在exit0之前加上

>python /home/pi/statusToYeelink.py &


加上&会让程序在后台运行



----------


[在这里可以看到我的树莓派的状态](http://www.yeelink.net/devices/344860)
> **参考文章​:**
> 
> - [树莓派学习笔记（4）：利用yeelink实现在线硬件状态监控][2]
> - [树莓派-GPIO、CPU、温度、内存][3]
> - [树莓派的rc.local文件（设置开机启动），树莓rc.local][4]
> - [Markdown 语法说明 (简体中文版)][1]


  [1]: http://wowubuntu.com/markdown/#philosophy
  [2]: http://www.cnblogs.com/xiaowuyi/p/4020499.html
  [3]: https://segmentfault.com/a/1190000000714185#articleHeader2
  [5]: http://blog.csdn.net/l494276898/article/details/55774669
  [4]: http://www.bkjia.com/xtzh/887517.html
  