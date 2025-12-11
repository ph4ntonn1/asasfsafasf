nano /etc/sysctl.conf 
net.ipv4.ip_forward = 1

sysctl -p
A的网关设置为clash的ip

机器	局域网 IP (eth0)	VPN 网段	VPN IP
A	192.168.137.10	10.8.0.0/24	10.8.0.1
B	192.168.137.20	10.9.0.0/24	10.9.0.1  网关是 10.8.0.1
C	192.168.137.30	10.10.0.0/24	10.10.0.1  网关是10.9.0.1
D	192.168.137.40	 网关是10.10.0.1

局域网 IP 固定，VPN 隧道使用独立网段（10.8.0.0/24、10.9.0.0/24、10.10.0.0/24），避免冲突

2️⃣ 各机器 VPN 配置概览
A（顶层出口服务器）

局域网 IP：192.168.137.10

VPN 网段：10.8.0.0/24

server.conf：

port 1194
proto udp
dev tun0
server 10.8.0.0 255.255.255.0
push "redirect-gateway def1 bypass-dhcp"
push "dhcp-option DNS 8.8.8.8"
keepalive 10 120
persist-key
persist-tun
verb 3


开启 IP 转发 + NAT：

echo 1 > /proc/sys/net/ipv4/ip_forward
sysctl -p
iptables -t nat -A POSTROUTING -s 10.8.0.0/24 -o eth0 -j MASQUERADE

B（中间节点）

局域网 IP：192.168.137.20

VPN 客户端：连接 A（10.8.0.1）

VPN 服务端：提供 C（10.9.0.0/24）

server.conf（提供给 C）：

port 1195
proto udp
dev tun1
server 10.9.0.0 255.255.255.0
push "redirect-gateway def1 bypass-dhcp"
push "dhcp-option DNS 8.8.8.8"
keepalive 10 120
persist-key
persist-tun
verb 3


开启 IP 转发 + NAT：

echo 1 > /proc/sys/net/ipv4/ip_forward
sysctl -p
iptables -t nat -A POSTROUTING -s 10.9.0.0/24 -o tun0 -j MASQUERADE


路由：

ip route add 10.8.0.0/24 via 10.8.0.1 dev tun0

C（最底层节点）

局域网 IP：192.168.137.30

VPN 客户端：连接 B（10.9.0.1）

VPN 服务端：提供给 D（10.10.0.0/24）

server.conf（提供给 D）：

port 1196
proto udp
dev tun2
server 10.10.0.0 255.255.255.0
push "redirect-gateway def1 bypass-dhcp"
push "dhcp-option DNS 8.8.8.8"
keepalive 10 120
persist-key
persist-tun
verb 3


开启 IP 转发 + NAT：

echo 1 > /proc/sys/net/ipv4/ip_forward
sysctl -p
iptables -t nat -A POSTROUTING -s 10.10.0.0/24 -o tun1 -j MASQUERADE


路由：

ip route add 10.9.0.0/24 via 10.9.0.1 dev tun0
ip route add 10.8.0.0/24 via 10.9.0.1 dev tun0

D（客户端）

局域网 IP：192.168.137.40

VPN 客户端：连接 C（10.10.0.1）

路由：

ip route add default via 10.10.0.1 dev tun0


默认路由走 VPN 链路 C → B → A → 外网

不需要在 D 上配置 NAT

3️⃣ 测试步骤

启动 VPN 服务端：A → B → C

启动 D 连接 C

测试逐层 ping：

D → C → B → A

测试访问外网：

curl ifconfig.me


应该返回 A 的公网 IP
