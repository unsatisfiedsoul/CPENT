Penetration Test - Scan
===
🔙 [MENU README](../README.md#note)

# iLab
Module 6 
```
Parrot Security       192.168.0.18    172.19.19.18
Windows Server 2019   192.168.0.20
Windows Server 2008   192.168.0.7, 21
SSH Server            192.168.0.70
WordPress             192.168.0.24
```
---

# IP Scan
Parrot Environment
```bash
ip route

# 172.19.19.0/24 dev eth1 proto kernel scope link src 172.19.19.18
# 192.168.0.0/24 dev eth0 proto kernel scope link src 192.168.0.18
```
Nmap Parameter
```bash
-sT           TCP完整掃描(SYN、SYN+ACK、ACK) TCP full scan (SYN, SYN+ACK, ACK)
              完整連線易留下紀錄 A complete connection is easy to record.
              效率上實測比sS快很多 In terms of efficiency, actual tests show it's much faster than sS.
-sS           SYN半開放式掃描 SYN semi-open scan
-sP           ping ICMP 掃描(掃有開機的主機) Scan (for hosts that are powered on).
-sV           各種服務 Various services
-sU           UDP掃描 UDP scan
-sC           自動腳本 Automatic script
-sn           Ping scan 一開始想針對大範圍網段，確認同網段的主機哪些有開機，適合使用 Initially, the goal was to target a wide range of network segments, identifying which hosts on the same segment were powered on and suitable for use.
-Pn           PingNo掃描之前不需要用ping命令，有些防火牆禁止ping命令 PingNo scans do not require the ping command; some firewalls block the ping command.
-O            作業系統 operating system
-A            更加詳細的輸出(作業系統與各種服務) More detailed output (operating system and various services)
-n            不執行 DNS 解析，直接使用 IP 地址 Instead of performing DNS resolution, use the IP address directly.
-p-           0-65535所有訊息 0-65535 All Messages ports
-p 1-65535    PORT Nmap 為了掃描效率，只會掃描常見的 1000 個 Port For optimal scanning efficiency, Nmap only scans the 1000 most common ports.
-p T:80       TCP
-P U:53       UDP
--script vuln 易遭受攻擊的漏洞 Vulnerability
-T4           掃描速度如果網路環境穩定，參數建議調整為 -T4 If the network environment is stable, it is recommended to adjust the scanning speed parameter to -T4.
              無論如何，一定要開啟增進掃描效率 In any case, you must enable the scan efficiency enhancement function.
-oG -         選項用於生成 grepable（可供 grep 使用）的輸出格式 Options are used to generate grepable (usable by grep) output formats.
```
Sudo vs UnSudo
```bash
nmap 192.168.0.7 -sn -n --packet-trace
# 觀察 : CONN 是使用 TCP 80 ,443 去偵測主機 Observation: CONN uses TCP ports 80 and 443 to detect hosts.

sudo nmap 192.168.0.7 -sn -n --packet-trace
# 觀察 : observe
# 這次是使用 SENT、RCVD去偵測主機 This time, SENT and RCVD were used to detect the host.
# 也就是這次有權限可以call raw socket使用ARP去偵測 This means that this time we have the authority to call the raw socket and use ARP to investigate.
# 防火牆是無法阻擋ARP的，ARP是網路的基本 Firewalls cannot block ARP; ARP is a fundamental network function.


# 加了sudo就無敵了嗎 Does adding sudo make you invincible?
sudo nmap scanme.nmap.org -sn -n --packet-trace
# 觀察 : observe
# 這次使用ICMP type=8 , ICMP type=13 This time we use ICMP type=8, ICMP type=13
# CONN使用 80,443 CONN usage
# 換句話說，如果這些防火牆全部檔掉的話，就找不到這台機器
 In other words, if all these firewalls block it, the machine cannot be found.

# 有沒有什麼掃描基本上沒問題的解決方法呢? Are there any solutions where scanning is generally not a problem?
sudo nmap scanme.nmap.org -sn -PS22,80,445,3389 -n --packet-trace
# Windows : TCP 139,445,3389
# Linux   : TCP 22,80
# 通常來說，如果主機是正常的機器這些會開，可以找這些port來判斷這台機器的狀態 Generally, if the host is a normal machine, these ports will be open. You can check these ports to determine the status of the machine.
```
IP Scan Script
```bash
# Nmap
nmap 192.168.0.* -sn -oG -
nmap 192.168.0.* -sn -oG - | grep Up | cut -d' ' -f2 > ip_list

# Port
sudo nmap -n -sn -PS22,80,445,3389 192.168.0.1-254 -oG - | grep Up | cut -d' ' -f2 > ip_list

sudo nmap 192.168.0.* -n -sn -PS22,80,445,3389 -oG > ip_list

# Icmp
ping -c 1 192.168.0.7
ping -c 1 192.168.0.7 | grep "bytes from"
for ip in {1..254};do (ping -c 1 192.168.0.$ip | grep "bytes from" &);done
# & : 放入背景執行，這樣在每個IP的ping命令都在背景執行的同時，腳本可以繼續迭代下一個IP
& : This is used to run in the background, so that while the ping command for each IP is executed in the background, the script can continue iterating to the next IP.

#這個才是精隨，Icmp前的arp是檔不住的
#This is the key point: ARP attacks before ICMP cannot be blocked.
cat /proc/net/arp 
cat /proc/net/arp | grep -v 00:00:00:00:00:00 | grep eth0 | cut -d' ' -f1
```

---

# Port Scan
Nmap Default
```bash
nmap 192.168.0.70
nmap 192.168.0.70 --top 1000
# 觀察 : observe 
# Nmap 預設掃描1000個port Preset to scan 1000 ports
# 可以到/usr/share/nmap/nmap-services去看是哪些
You can go to /usr/share/nmap/nmap-services to see which ones are listed.

# 看看Nmap優先掃描的前三個port是什麼 Let's see what the first three ports Nmap scans first are.
nmap 192.168.0.70 --top 3 #23 80 443
nmap 192.168.0.70 --top 1 #80

# 全Port掃描 Full Port Scan
# - 之前沒填代表1 - Not filling in before means 1
# - 之後沒填代表65536 - Leaving this blank means 65536
nmap 192.168.0.70 -p -
```
hping3
```bash
# Ping的加強版，可以處理防火牆的問題 An enhanced version of Ping that can handle firewall issues.
# 因為他不只利用icmp去執行ping這個動作 Because he doesn't just use ICMP to perform the ping action.
sudo hping3 192.168.0.7 -n -S -c 3 -p 80
```
Port Scan Script
```bash
# TCP
bash -c 'echo > /dev/tcp/192.168.0.70/22 && echo open'
bash -c 'for port in {1..100}; do (echo > /dev/tcp/192.168.0.70/$port && echo $port open &);done' 2> /dev/null


# UDP
sudo nmap -sU -p137-139 192.168.0.70  # netbios
# 觀察 : observe
# ICMP type=3 port unreachable的回應，通常表示該UDP端口是閉合的 An ICMP type=3 port unreachable response typically indicates that the UDP port is closed.
# 因為UDP是一種無連接的協定，無法像 TCP 那樣進行三次握手等連接建立的過程 Because UDP is a connectionless protocol, it cannot perform the connection establishment process like TCP, which involves a three-way handshake.
# 如果端口是閉合的，目標主機則通常會回應 port unreachable這樣的錯誤消息 If the port is closed, the target host will typically respond with an error message such as "port unreachable".

# UDP 通常會開的Port Ports that are usually opened
53,69,137,138,161,1900,5353  # 考試port:161須注意 Exam port: 161 (Note)
```
RustScan
```bash
# 一個快速且暴力的TCP從1掃到65535的工具 A fast and brute-force tool to scan TCP from 1 to 65535.
# https://github.com/RustScan/RustScan/releases


# Install
wget https://github.com/RustScan/RustScan/releases/download/2.0.1/rustscan_2.0.1_amd64.deb
sudo dpkg -i rustscan_2.0.1_amd64.deb

# Command
rustscan -a 192.168.0.7 -u 5000 -t 8000 
rustscan -a 192.168.0.7 -u 5000 -t 8000 --scripts none
rustscan -a 192.168.0.7 -u 5000 -t 8000 --scripts -- -n -Pn -sVC -oG
# -u : Linux 預設的 soft limit 太低(預設為 1024)，會導致 RustScan 發揮不出原本應有的速度 -u: The default soft limit in Linux is too low (1024 by default), which will cause RustScan to not perform at its full potential.
```


---


# Service Scan
Service
```bash
nmap 192.168.0.7 -p47001
# Windows Remote Management（WinRM）
# WinRM 是一項 Microsoft 技術，用於管理和遠程執行 Windows 作業系統的操作 WinRM is a Microsoft technology used to manage and remotely execute operations on Windows operating systems.
# 支援通過SOAP（Simple Object Access Protocol）Support via SOAP
# 和XML（Extensible Markup Language）在HTTP協定上進行通信
 Communicating with XML (Extensible Markup Language) over the HTTP protocol
# Windows
sudo nmap -n -p445,3389 192.168.0.8,20 -sVC
# Linux
sudo nmap -n -p22,80 192.168.0.24,70 -sVC
```
Service Script Scan
```bash
nmap 192.168.0.7 -p445 -sV -sC
# -sC  :  ls /usr/share/nmap/scripts
nmap 192.168.0.7 -p445 -script vulners
nmap 192.168.0.7 -sV -p445 -script smb-protocols
```
