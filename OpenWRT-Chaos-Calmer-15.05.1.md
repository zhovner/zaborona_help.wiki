Описание настройки OpenWRT 15.05.1 через командную строку - у меня как раз такая. Tp-Link TL-WR842ND. 
Я установил пакет **openvpn-openssl**
и прописал в командной строке

`openvpn --config /root/zaborona-help.ovpn`

подключился с другого терминала и попробовал попинговать ВК - все получилось

далее я внес изменения в файл **/etc/rc.local**

он у меня стал такого содержания.

`openvpn --config /root/zaborona-help.ovpn &`
`/etc/iptables.up.rules &`
`exit 0`

А для того чтобы я мог через NAT использовать этот тунель, я прописал правила **/etc/iptables.up.rules**

`#!/bin/sh`

`sleep 15`

`IP=$(ifconfig tun0| sed -n '2 {s/^.*inet addr:\([0-9.]*\) .*/\1/;p}')`

`iptables -t nat -A POSTROUTING -o tun0 -j SNAT --to-source $IP`

`iptables -I INPUT -i tun0 -j ACCEPT`

`iptables -I FORWARD -i tun0 -j ACCEPT`

`iptables -I OUTPUT -o tun0 -j ACCEPT`

`iptables -I FORWARD -o tun0 -j ACCEPT`