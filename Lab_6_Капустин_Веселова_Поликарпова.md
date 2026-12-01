# Отчет по лабораторной работе №6
Выполнили: Капустин, Веселова, Поликарпова, гр. 439

## Ответы на вопросы
1. Собрать информацию о соседях не удалось, так как вывод команд пуст или содержит сообщение о том, что протоколы не активны:
```text
RBO-Edge#show ip int br
Interface              IP-Address      OK? Method Status                Protocol 
GigabitEthernet0/0     192.168.3.1     YES manual up                    up 
GigabitEthernet0/1     209.165.200.10  YES manual up                    up 
Vlan1                  unassigned      YES unset  administratively down down
RBO-Edge#show int
GigabitEthernet0/0 is up, line protocol is up (connected)
  Hardware is CN Gigabit Ethernet, address is 0009.7cb5.b201 (bia 0009.7cb5.b201)
  Internet address is 192.168.3.1/30
  MTU 1500 bytes, BW 1000000 Kbit, DLY 10 usec,
     reliability 255/255, txload 1/255, rxload 1/255
  Encapsulation ARPA, loopback not set
  Keepalive set (10 sec)
  Full-duplex, 100Mb/s, media type is RJ45
  output flow-control is unsupported, input flow-control is unsupported
  ARP type: ARPA, ARP Timeout 04:00:00, 
  Last input 00:00:08, output 00:00:05, output hang never
  Last clearing of "show interface" counters never
  Input queue: 0/75/0 (size/max/drops); Total output drops: 0
  Queueing strategy: fifo
  Output queue :0/40 (size/max)
  5 minute input rate 0 bits/sec, 0 packets/sec
  5 minute output rate 0 bits/sec, 0 packets/sec
     0 packets input, 0 bytes, 0 no buffer
     Received 0 broadcasts, 0 runts, 0 giants, 0 throttles
     0 input errors, 0 CRC, 0 frame, 0 overrun, 0 ignored, 0 abort
     0 watchdog, 1017 multicast, 0 pause input
     0 input packets with dribble condition detected
     0 packets output, 0 bytes, 0 underruns
     0 output errors, 0 collisions, 1 interface resets
     0 unknown protocol drops
     0 babbles, 0 late collision, 0 deferred
     0 lost carrier, 0 no carrier
     0 output buffer failures, 0 output buffers swapped out
GigabitEthernet0/1 is up, line protocol is up (connected)
  Hardware is CN Gigabit Ethernet, address is 0009.7cb5.b202 (bia 0009.7cb5.b202)
  Internet address is 209.165.200.10/30
  MTU 1500 bytes, BW 1000000 Kbit, DLY 10 usec,
     reliability 255/255, txload 1/255, rxload 1/255
  Encapsulation ARPA, loopback not set
  Keepalive set (10 sec)
  Full-duplex, 100Mb/s, media type is RJ45
  output flow-control is unsupported, input flow-control is unsupported
  ARP type: ARPA, ARP Timeout 04:00:00, 
  Last input 00:00:08, output 00:00:05, output hang never
  Last clearing of "show interface" counters never
  Input queue: 0/75/0 (size/max/drops); Total output drops: 0
  Queueing strategy: fifo
  Output queue :0/40 (size/max)
  5 minute input rate 33 bits/sec, 0 packets/sec
  5 minute output rate 26 bits/sec, 0 packets/sec
     97 packets input, 3931 bytes, 0 no buffer
     Received 0 broadcasts, 0 runts, 0 giants, 0 throttles
     0 input errors, 0 CRC, 0 frame, 0 overrun, 0 ignored, 0 abort
     0 watchdog, 1017 multicast, 0 pause input
     0 input packets with dribble condition detected
     50 packets output, 2053 bytes, 0 underruns
     0 output errors, 0 collisions, 1 interface resets
     0 unknown protocol drops
     0 babbles, 0 late collision, 0 deferred
     0 lost carrier, 0 no carrier
     0 output buffer failures, 0 output buffers swapped out
Vlan1 is administratively down, line protocol is down
  Hardware is CPU Interface, address is 00d0.d34d.0684 (bia 00d0.d34d.0684)
  MTU 1500 bytes, BW 100000 Kbit, DLY 1000000 usec,
     reliability 255/255, txload 1/255, rxload 1/255
  Encapsulation ARPA, loopback not set
  ARP type: ARPA, ARP Timeout 04:00:00
  Last input 21:40:21, output never, output hang never
  Last clearing of "show interface" counters never
  Input queue: 0/75/0/0 (size/max/drops/flushes); Total output drops: 0
  Queueing strategy: fifo
  Output queue: 0/40 (size/max)
  5 minute input rate 0 bits/sec, 0 packets/sec
  5 minute output rate 0 bits/sec, 0 packets/sec
     1682 packets input, 530955 bytes, 0 no buffer
     Received 0 broadcasts (0 IP multicast)
     0 runts, 0 giants, 0 throttles
     0 input errors, 0 CRC, 0 frame, 0 overrun, 0 ignored
     563859 packets output, 0 bytes, 0 underruns
     0 output errors, 23 interface resets
     0 output buffer failures, 0 output buffers swapped out

RBO-Edge#show cdp neig
Capability Codes: R - Router, T - Trans Bridge, B - Source Route Bridge
                  S - Switch, H - Host, I - IGMP, r - Repeater, P - Phone
Device ID    Local Intrfce   Holdtme    Capability   Platform    Port ID
RBO-Edge#show lldp neig
% LLDP is not enabled
```

2. После включения протокола LLDP на RBO-Edge были обнаружены два соседних устройства: ISP (Router) и RBO-Firewall (Router) по коду возможностей:
```text
RBO-Edge#conf t
Enter configuration commands, one per line.  End with CNTL/Z.
RBO-Edge(config)#lldp run
RBO-Edge(config)#end
RBO-Edge#show lldp neig
Capability codes:
    (R) Router, (B) Bridge, (T) Telephone, (C) DOCSIS Cable Device
    (W) WLAN Access Point, (P) Repeater, (S) Station, (O) Other
Device ID           Local Intf     Hold-time  Capability      Port ID
ISP                 Gig0/1         120        R               Gig0/0
RBO-Firewall        Gig0/0         120        R               Gig0/1

Total entries displayed: 2
```
3. При сканировании внутренней сети (ping 192.168.4.0) были обнаружены три активных устройства со следующими IP-адресами:
- 192.168.4.252
- 192.168.4.253
- 192.168.4.254
```text
RBO-Firewall#show ip arp
Protocol  Address          Age (min)  Hardware Addr   Type   Interface
Internet  192.168.3.1             3   0009.7CB5.B201  ARPA   GigabitEthernet0/1
Internet  192.168.3.2             -   0001.96A3.2B02  ARPA   GigabitEthernet0/1
Internet  192.168.4.1             -   0001.96A3.2B01  ARPA   GigabitEthernet0/0
Internet  192.168.4.252           0   000D.BD0B.DAAD  ARPA   GigabitEthernet0/0
Internet  192.168.4.253           0   0090.2125.BDBC  ARPA   GigabitEthernet0/0
Internet  192.168.4.254           0   000C.CF38.01C9  ARPA   GigabitEthernet0/0
```
4. Обнаруженное устройство: sw-rbo-1
- Тип сетевого устройства: Коммутатор (по выводу Capabilities: Switch, платформа cisco 2960). Подключен к интерфейсу GigabitEthernet0/0 устройства RBO-Firewall через свой порт GigabitEthernet0/1.
- Настроенный IP-адрес: 192.168.4.254
- Наличие в результатах ping: Да, этот IP-адрес (192.168.4.254) присутствует среди устройств, ответивших на широковещательный ping 192.168.4.0 (и записан в ARP-таблицу).
5. Выполнили шаг 3, заходя на соседние коммутаторы:
```text
sw-rbo-2>show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol 
FastEthernet0/1        unassigned      YES manual up                    up 
FastEthernet0/2        unassigned      YES manual up                    up 
FastEthernet0/3        unassigned      YES manual down                  down 
FastEthernet0/4        unassigned      YES manual down                  down 
FastEthernet0/5        unassigned      YES manual down                  down 
FastEthernet0/6        unassigned      YES manual down                  down 
FastEthernet0/7        unassigned      YES manual down                  down 
FastEthernet0/8        unassigned      YES manual down                  down 
FastEthernet0/9        unassigned      YES manual down                  down 
FastEthernet0/10       unassigned      YES manual down                  down 
FastEthernet0/11       unassigned      YES manual down                  down 
FastEthernet0/12       unassigned      YES manual down                  down 
FastEthernet0/13       unassigned      YES manual down                  down 
FastEthernet0/14       unassigned      YES manual down                  down 
FastEthernet0/15       unassigned      YES manual down                  down 
FastEthernet0/16       unassigned      YES manual down                  down 
FastEthernet0/17       unassigned      YES manual down                  down 
FastEthernet0/18       unassigned      YES manual down                  down 
FastEthernet0/19       unassigned      YES manual down                  down 
FastEthernet0/20       unassigned      YES manual down                  down 
FastEthernet0/21       unassigned      YES manual down                  down 

sw-rbo-2>how cdp neighbors
             ^
% Invalid input detected at '^' marker.
	
sw-rbo-2>show cdp neighbors detail

Device ID: sw-rbo-3
Entry address(es): 
  IP address : 192.168.4.252
Platform: cisco 2960, Capabilities: Switch
Interface: FastEthernet0/2, Port ID (outgoing port): FastEthernet0/2
Holdtime: 156

Version :
Cisco IOS Software, C2960 Software (C2960-LANBASEK9-M), Version 15.0(2)SE4, RELEASE SOFTWARE (fc1)
Technical Support: http://www.cisco.com/techsupport
Copyright (c) 1986-2013 by Cisco Systems, Inc.
Compiled Wed 26-Jun-13 02:49 by mnguyen

advertisement version: 2
Duplex: full
---------------------------

Device ID: sw-rbo-1
Entry address(es): 
  IP address : 192.168.4.254
Platform: cisco 2960, Capabilities: Switch
Interface: FastEthernet0/1, Port ID (outgoing port): FastEthernet0/1
Holdtime: 156

Version :
Cisco IOS Software, C2960 Software (C2960-LANBASEK9-M), Version 15.0(2)SE4, RELEASE SOFTWARE (fc1)
Technical Support: http://www.cisco.com/techsupport
Copyright (c) 1986-2013 by Cisco Systems, Inc.
Compiled Wed 26-Jun-13 02:49 by mnguyen

advertisement version: 2
Duplex: full

sw-rbo-2>ssh -l admin 192.168.4.252

Password: 
% Login invalid


Password: 


   ____                 _                      
  / ___| ___   ___   __| |                     
 | |  _ / _ \ / _ \ / _` |                     
 | |_| | (_) | (_) | (_| |                     
  \____|\___/ \___/ \__,_|                     
  / ___|___  _ __ ___  _ __   __ _ _ __  _   _ 
 | |   / _ \| '_ ` _ \| '_ \ / _` | '_ \| | | |
 | |__| (_) | | | | | | |_) | (_| | | | | |_| |
  \____\___/|_| |_| |_| .__/ \__,_|_| |_|\__, |
                      |_|                |___/ 
        Remote Branch
        Authorized Access Only
        Contact Email: admin@example.lan


sw-rbo-3>show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol 
FastEthernet0/1        unassigned      YES manual up                    up 
FastEthernet0/2        unassigned      YES manual up                    up 
FastEthernet0/3        unassigned      YES manual down                  down 
FastEthernet0/4        unassigned      YES manual down                  down 
FastEthernet0/5        unassigned      YES manual down                  down 
FastEthernet0/6        unassigned      YES manual down                  down 
FastEthernet0/7        unassigned      YES manual down                  down 
FastEthernet0/8        unassigned      YES manual down                  down 
FastEthernet0/9        unassigned      YES manual down                  down 
FastEthernet0/10       unassigned      YES manual down                  down 
FastEthernet0/11       unassigned      YES manual down                  down 
FastEthernet0/12       unassigned      YES manual down                  down 
FastEthernet0/13       unassigned      YES manual down                  down 
FastEthernet0/14       unassigned      YES manual down                  down 
FastEthernet0/15       unassigned      YES manual down                  down 
FastEthernet0/16       unassigned      YES manual down                  down 
FastEthernet0/17       unassigned      YES manual down                  down 
FastEthernet0/18       unassigned      YES manual down                  down 
FastEthernet0/19       unassigned      YES manual down                  down 
FastEthernet0/20       unassigned      YES manual down                  down 
FastEthernet0/21       unassigned      YES manual down                  down 

sw-rbo-3>how cdp neighbors
             ^
% Invalid input detected at '^' marker.
	
sw-rbo-3>show cdp neighbors detail

Device ID: sw-rbo-2
Entry address(es): 
  IP address : 192.168.4.253
Platform: cisco 2960, Capabilities: Switch
Interface: FastEthernet0/2, Port ID (outgoing port): FastEthernet0/2
Holdtime: 168

Version :
Cisco IOS Software, C2960 Software (C2960-LANBASEK9-M), Version 15.0(2)SE4, RELEASE SOFTWARE (fc1)
Technical Support: http://www.cisco.com/techsupport
Copyright (c) 1986-2013 by Cisco Systems, Inc.
Compiled Wed 26-Jun-13 02:49 by mnguyen

advertisement version: 2
Duplex: full
---------------------------

Device ID: sw-rbo-1
Entry address(es): 
  IP address : 192.168.4.254
Platform: cisco 2960, Capabilities: Switch
Interface: FastEthernet0/1, Port ID (outgoing port): FastEthernet0/2
Holdtime: 168

Version :
Cisco IOS Software, C2960 Software (C2960-LANBASEK9-M), Version 15.0(2)SE4, RELEASE SOFTWARE (fc1)
Technical Support: http://www.cisco.com/techsupport
Copyright (c) 1986-2013 by Cisco Systems, Inc.
Compiled Wed 26-Jun-13 02:49 by mnguyen

advertisement version: 2
Duplex: full
```
В итоге, таблица маршрутизации будет:

| Устройство | Интерфейс | IP-адрес | Маска подсети | Подключенный сосед и интерфейс |
| :--- | :--- | :--- | :--- | :--- |
| Edge | Gi0/0 | 209.165.200.2 | /30 | ISP - Gi0/1 |
| | Gi0/0 | 192.168.3.1 | /24 | Admin PC - Fa0 |
| RBO-Edge | Gi0/0 | 192.168.3.1 | /30 | RBO-Firewall - Gi0/1 |
| | Gi0/1 | 209.165.200.10 | /30 | ISP - Gi0/0 |
| RBO-Firewall | Gi0/0 | 192.168.4.1 | /24 | sw-rbo-1 - Gi0/1 |
| | Gi0/1 | 192.168.3.2 | /30 | RBO-Edge - Gi0/0 |
| sw-rbo-1 | Vlan1 | 192.168.4.254 | /24 | — |
| | Gi0/1 | — | — | RBO-Firewall - Gi0/0 |
| | Fa0/1 | — | — | sw-rbo-2 - Fa0/1 |
| | Fa0/2 | — | — | sw-rbo-3 - Fa0/1 |
| sw-rbo-2 | Vlan1 | 192.168.4.253 | /24 | — |
| | Fa0/1 | — | — | sw-rbo-1 - Fa0/1 |
| | Fa0/2 | — | — | sw-rbo-3 - Fa0/2 |
| sw-rbo-3 | Vlan1 | 192.168.4.252 | /24 | — |
| | Fa0/1 | — | — | sw-rbo-1 - Fa0/2 |
| | Fa0/2 | — | — | sw-rbo-2 - Fa0/2 |