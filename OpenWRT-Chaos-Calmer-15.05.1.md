Если у Вас **роутер с 4mb памяти**, то установить получится только так: https://habrahabr.ru/post/211174/, или так: https://tokyobreeze.wordpress.com/2015/01/15/install-openvpn-in-a-router-with-4mb-flash/, или пересобрав прошивку с удалением ненужных пакетов. 

***
Для роутеров с **4мб памяти** есть отличное решение - **openvpn-mbedtls**, который доступен для прошивки LEDE. Для сравнения, размер libopenssl - 687kb, a libmbedtls - 157kb.<br>
Установить не выйдет, а засунуть в образ с прошивкой, без вырезания чего-либо полезного - вполне. 
Все таки 350кб впихнуть в прошивку проще, чем 850.<br>
Можно воспользоваться **ImageBuilder**, он позволяет пересобрать файл прошивки без необходимости компиляции.<br>
Неплохая инструкция здесь: https://autohome.org.ua/12-openwrt/36-openwrt-imagebuilder <br>
Для lede процес аналогичен, только качается все из ее репозитория. <br>
Также нужна 64-х битная linux система. у меня в virtualbox все отлично собирается.<br>
Для своего 740n, дабы освободить побольше места, я **убрал** такие пакеты:<br>
ppp<br>
ppp-mod-ppoe<br>
kmod-ppp<br>
kmod-ppoe<br>
kmod-ppox<br>
И **добавил** такие:<br>
luci-app-openvpn<br>
openvpn-mbedtls<br>
libmbedtls<br>
liblzo<br>
kmod-tun<br>
***

Для установки необходимо **~900kb свободного места** в памяти роутера.
 
На данный момент для **OpenWRT** доступная версия openvpn - **2.3.6**. Поэтому желательно установить прошивку [**LEDE**](https://lede-project.org/ru/start), для которой есть версия **2.4.2**. LEDE является обновленной версией OpenWRT и процес настройки ничем не отличается.

Либо можно через консоль установить пакет **openvpn-2.4.2** на **OpenWRT** из репозитория LEDE: https://downloads.lede-project.org/releases/packages-17.01/ <br>
Адрес пакета разный для разных платформ. Пример команды для платформы **ar71xx**:<br>
```
opkg --force-depends install https://downloads.lede-project.org/releases/packages-17.01/mips_24kc/base/openvpn-openssl_2.4.2-1_mips_24kc.ipk
```


# Настройка через LuCI


1) заходим в LuCI, переходим в **System->Software**
2) устанавливаем два пакета **luci-app-openvpn** и **openvpn-openssl**
3) обновляем страницу, переходим в **Services->OpenVPN**
4) добавляем новую конфигурацию **Client configuration for an ethernet bridge VPN** с любым названием и жмем **Edit**, остальные можно удалить
5) нажимаем **Switch to advanced configuration**
6) ставим галочки, либо прописываем значения. если нужного пункта нет, добавляем через выпадающий список внизу страницы.

вкладка **Service**:
* **setenv**: opt ncp-ciphers AES-128-GCM opt block-outside-dns

вкладка **Networking**:
* **nobind**
* **dev**: tun0

вкладка **VPN**:
* **client**
* **remote**: vpn.zaborona.help
* **remote_random**
* **proto**: tcp

вкладка **Cryptography**:
* **cipher**: AES-128-CBC
* **ca**, **cert** и **key**: выбрать соответствующие файлы, которые можно скачать здесь: https://zaborona.help/extra.html
* **remote_cert_tls**: server
7) жмем **Save & Apply**
8) переходим в **Network->Interfaces**
9) жмем **Add new interface**, далее по списку:
* **Name of the new interface**: пишем имя интерфейса
* **Protocol of the new interface**: Unmanaged
* **Create a bridge over multiple interfaces**: не ставим
* **Cover the following interface**: Custom Interface: tun0 (или выбираем tun0 если есть в списке)
10) **Submit**
11) вкладка **Advanced Settings**:
* **Bring up on boot**

вкладка **Firewall Settings**:
* выбираем **WAN**
12) **Save & Apply**
13) переходим в **System->Startup**
12) ищем в списке **openvpn**, рядом должна быть кнопка **Enabled**. Если кнопка **Disabled**, жмем ее, повторяем с п.13.
13) переходим в **Services->OpenVPN**
14) напротив созданной конфигурации ставим галочку **Enabled**
15) **Save & Apply**
16) напротив созданной конфигурации жмем **Start**

После проделанных действий OpenVPN будет автоматически запускаться и подключаться при включении роутера.


# Настройка через командную строку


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