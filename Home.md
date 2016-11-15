## vpn server搭建：

    http://blog.csdn.net/catoop/article/details/7537012
    http://www.361way.com/pptpd-vpn/5012.html

## vpn client安装：

    http://www.centoscn.com/image-text/config/2015/0106/4428.html
    http://www.jiangmiao.org/blog/1914.html
    
# 内网机器VPN连接步骤
## 1.使用yum安装ppp和pptp包

    yum -y install ppp
    yum -y install pptp
    
如果yum不具备pptp，可到 http://pptpclient.sourceforge.net 下载安装，这里建议选用rpm包。

rpm包在145机器上有。

    rpm -ivh ./pptp-1.7.2-3.rhel5.i386.rpm

## 2.配置pptp

    pptpsetup --create vpn连接名称(自定义) --server VPN服务器IP --username VPN用户名 --password VPN密码

执行完成以后会生成文件/etc/ppp/peers/vpn连接名称(自定义)

编辑该文件：

    vi /etc/ppp/peers/vpn连接名称(自定义)

将该文件修改并完善为如下：

    # written by pptpsetup
    pty "pptp VPN服务器IP --nolaunchpppd"
    lock
    # noauth
    nobsdcomp
    nodeflate
    name VPN用户名
    remotename vpn连接名称(自定义)
    ipparam 服务器ip
    require-mppe-128
    refuse-pap
    refuse-chap
    refuse-eap
    refuse-mschap


编辑文件/etc/ppp/chap-secrets

    vi /etc/ppp/chap-secrets
    
内容如下：
    
    # Secrets for authentication using CHAP
    # client server secret IP addresses

    VPN用户名 vpn连接名称(自定义) "VPN密码" *

目前搭建的145 vpn服务器使用的用户名和密码为：

    ocdp 00AAaa00

## 3.复制命令

    cp /usr/share/doc/ppp-2.4.4/scripts/pon /usr/sbin/
    cp /usr/share/doc/ppp-2.4.4/scripts/poff /usr/sbin/
    chmod +x /usr/sbin/pon /usr/sbin/poff

方便后续连接vpn。
## 4.拨vpn
    pon vpn连接名称(自定义)

## 5.查看是否连接

    ifconfig
    ————————————————————————————————————-
    ppp0 Link encap:Point-to-Point Protocol
    inet addr:192.168.2.224 P-t-P:192.168.2.200 Mask:255.255.255.255
    UP POINTOPOINT RUNNING NOARP MULTICAST MTU:1396 Metric:1
    RX packets:8 errors:0 dropped:0 overruns:0 frame:0
    TX packets:8 errors:0 dropped:0 overruns:0 carrier:0
    collisions:0 txqueuelen:3
    RX bytes:80 (80.0 b) TX bytes:80 (80.0 b)
    
    ————————————————————————————————————-
有ppp0说明连接上。

## 6.断开连接

    poff vpn连接名称(自定义)

至此，安装完成。

## 7.配置route

查看当前route状态

    $ route -n
    Kernel IP routing table
    Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
    a.b.c.d         192.168.1.1     255.255.255.255 UGH   0      0        0 eth0
    192.168.92.1    0.0.0.0         255.255.255.255 UH    0      0        0 ppp0
    192.168.1.0     0.0.0.0         255.255.255.0   U     0      0        0 eth0
    0.0.0.0         192.168.1.1     0.0.0.0         UG    0      0        0 eth0

其中a.b.c.d为系统添加的vpn服务器的IP。

当前的访问仍然是通过gateway 192.168.1.1，为了让所有请求通过ppp0，需要修改route

修改default的interface为ppp0，即所有的请求通过ppp0

    $ route add default dev ppp0

如果要恢复route，执行

    $ route del default dev ppp0; route add default gw 192.168.1.1 dev eth0

## 8.配置iptables

    http://cuiqingcai.com/501.html

例如：

外网主机的内网IP：192.168.0.9 

内网主机的内网IP：192.168.0.13

现在是让外网的的8008端口映射到后者的8080端口

远程连接上你的外网主机，输入命令。

    iptables -t nat -A PREROUTING -p tcp --dport 8008 -j DNAT --to-destination 192.168.0.13:8080

    iptables -t nat -A POSTROUTING -d 192.168.0.13 -p tcp --dport 8080 -j SNAT --to 192.168.0.9
    
## 能ping通但是不能yum下载或wget的原因
    
PPTP使用GRE协议封装PPP数据包，然后封装成IP报文，所以需要允许该协议；1723为pptp服务的端口；

    iptables -A INPUT -p gre -j ACCEPT
    iptables -A INPUT -p tcp -m tcp --dport 1723 -j ACCEPT
    
除了上面的配置外，还需特别注意将MTU的值配置为1356，如果不配置会出现VPN可以拨上，而且可以 ping 通外网，但上网速度会很慢，很多页面打不开的情况，遇到这种情况，可以在iptables里增加如下规则：

    iptables -I FORWARD -p tcp --syn -i ppp0 -j TCPMSS --set-mss 1356