Welcome to the dog-tunnel wiki!


# 使用方法：

下载对应您系统的dtunnel客户端(win/linux/mac/arm)，服务的一方叫远端，连接的一方叫近端

远端:
    
    ./dtunnel -reg name -local :80 -clientkey qwerty. 

reg:注册服务名,local:监听端口，填socks5则为socks5代理服务，clientkey:默认空，近端访问用的密码

近端:

    ./dtunnel -link name -local :8888 -clientkey qwerty. 

reg:注册服务名,local:监听端口，填socks5则为socks5代理服务，clientkey:默认空，近端访问用的密码

link:注册服务名,local:服务端口，用于近端其他应用连接，clientkey:默认空，要和远端一致

近端:待出现service start success字样后代表dog-tunnel准备就绪，请连接local指定的端口测试

注意:对于多公网ip的终端，请用-stun参数指定stun服务器辅助连接，或者用-addip参数手工指定出口ip列表




===========

# lite版本使用方法：

远端:

    
    ./dtunnel -service xxx:1234 -auth abcd -dnscache 10 . 

service:监听地址, -auth:验证密码，可以为空, -dnscache:dns缓存，分钟数(开启后加速效果显著)


近端:

    ./dtunnel -service xxx:1234 -local :8888 -auth abcd -encrypt -action ip:port. 

-service:服务器地址,-local:本地服务地址,-encrypt:是否加密,-action:控制远端行为，socks5表示开启代理服务，ip:port代表端口映射,-auth:密码，可留空，和服务端一致



===========

# lite版本生效可用的命令：

服务器端：

    ./dtunnel_lite -action="socks5" -local="" -service=":8000" -xor="123456" -tcp -v
    ./dtunnel_lite -action="socks5" -local="" -service=":8000" -xor="123456"


后面的123456是两边相互连接的密码，随意更改，保持一致;

-tcp这是使用tcp协议，如果不加这个参数，默认采用udp协议，-v是输出运行调试信息

本地客户端：

    ./dtunnel_lite -action="socks5" -local="127.0.0.1:1080" -service="remotehost:8000" -xor="123456" 
-tcp -encrypt
    ./dtunnel_lite -action="socks5" -local="127.0.0.1:1080" -service="remotehost:8000" -xor="123456" -tcp -v
    ./dtunnel_lite -action="socks5" -local="127.0.0.1:1080" -service="remotehost:8000" -xor="123456"



