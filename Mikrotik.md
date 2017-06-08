# ⚠️ Описанный в этой инструкции метод работает некорректно ⚠️

В прошивке Mikrotik проблемы с работой openvpn клиента. Необходимо обращаться к разработчикам mikrotik и решать с ними эту проблему. Ломать настройки сервера zaborona, чтобы исправить проблемы в прошивке mikrotik мы не будем. 

Намного правильнее исправить проблему в прошивке. Это поможет всем кто в будущем столкнется с похожими проблемами. Для этого необходимо составить bug report в mikrotik и приложить наш клиентский конфиг.  
 

### Суть проблемы
потратил кучу времени, поднял серверную сторону, перебрал всё что можно. цель выяснить ПОЧЕМУ НЕ РАБОТАЕТ НА МИКРОТИК
```
vpn: initializing...
vpn: connecting...
vpn: using encoding - AES-128-CBC/SHA1
vpn: terminating... - no ip address provided
vpn: initializing...
```
выяснил: причина в большом количестве строк push "route , оставляя десяток строк всё работает.

Выход из ситуации: 
уважаемому автору проекта, сделать еще один ключ скажем public2 и файл в client-config-dir public2 сделать даже пустым, эти маршруты микротик не может использовать для себя и теперь этот большой файл еще и не дает поднять интерфейс.
ждем изменений.


***
Связался с саппортом Mikrotik, описал проблему, отправил supout.rif и zaborona-help.ovpn. Ответ пришёл менее чем через сутки. ;)
<details> 
<summary>Hello, v6.40rc19+ will have fix for that, we will release it today.</summary>
<img src="https://uploads.disquscdn.com/images/e8318b47e6d4b8b9f7b241c46eb80bd6cfc7a4db03cd82639e9e76bc65c7ed8a.jpg">
</details>

Собственно RC уже доступен https://mikrotik.com/download

<details> 
<summary>What's new in 6.40rc19 (2017-Jun-07 13:30):</summary>
<pre><code>What's new in 6.40rc19 (2017-Jun-07 13:30):

*) ike1 - send phase1 delete;
*) ike2 - added RADIUS attributes "Framed-Pool", "Framed-Ip-Address", "Framed-Ip-Netmask";
*) ipsec - added "firewall=add-notrack" peer option (CLI only);
*) l2tp-server - added "one-session-per-host" option;
*) ovpn - improved performance when receiving too many options;
*) wireless - fixed registration table "signal-strength" reporting for chains when using nv2;
</code></pre>
</details>

Накатываем RC либо ждём релиза

***


Завантажуємо сертифікати на Mikrotik та імпортуємо їх:

     /certificate import file-name=ca.crt
     /certificate import file-name=zaborona-help.crt
     /certificate import file-name=zaborona-help.key 

Створюємо інтерфейс для клієнта OpenVPN zaborona згідно із налаштуваннями vpn.zaborona.help 

     /interface ovpn-client add name="zaborona" connect-to=vpn.zaborona.help port=1194 add-default-route=no disabled=no certificate=zaborona-help.crt user="none" password="none" cipher=aes128

Перевіряємо інтерфейс:

     /interface ovpn-client monitor zaborona once

Результат повинен бути схожим на

        status: connected
        uptime: 5m26s
      encoding: AES-128-CBC/SHA1
           mtu: 1500

Через особливості клієнта OpenVPN на Mikrotik, маршрути не отримуються, їх потрібно додати ручками:
     
     # Routes IPv4
     # Yandex network
     /ip route
     add dst-address=5.45.192.0/18 gateway=zaborona
     add dst-address=5.255.192.0/18 gateway=zaborona
     add dst-address=37.9.64.0/18 gateway=zaborona
     add dst-address=37.140.128.0/18 gateway=zaborona
     add dst-address=77.75.152.0/21 gateway=zaborona
     add dst-address=77.88.0.0/18 gateway=zaborona
     add dst-address=84.201.128.0/18 gateway=zaborona
     add dst-address=87.250.224.0/19 gateway=zaborona
     add dst-address=93.158.128.0/18 gateway=zaborona
     add dst-address=95.108.128.0/17 gateway=zaborona
     add dst-address=100.43.64.0/19 gateway=zaborona
     add dst-address=109.235.160.0/21 gateway=zaborona
     add dst-address=130.193.32.0/19 gateway=zaborona
     add dst-address=141.8.128.0/18 gateway=zaborona
     add dst-address=178.154.128.0/17 gateway=zaborona
     add dst-address=185.32.185.0/24 gateway=zaborona
     add dst-address=185.32.186.0/24 gateway=zaborona
     add dst-address=185.71.76.0/22 gateway=zaborona
     add dst-address=199.21.96.0/22 gateway=zaborona
     add dst-address=199.36.240.0/22 gateway=zaborona
     add dst-address=213.180.192.0/19 gateway=zaborona
     
     # Mail.ru network
     add dst-address=5.61.16.0/21 gateway=zaborona
     add dst-address=5.61.232.0/21 gateway=zaborona
     add dst-address=79.137.157.0/24 gateway=zaborona
     add dst-address=79.137.183.0/24 gateway=zaborona
     add dst-address=94.100.176.0/20 gateway=zaborona
     add dst-address=95.163.32.0/19 gateway=zaborona
     add dst-address=95.163.248.0/21 gateway=zaborona
     add dst-address=128.140.168.0/21 gateway=zaborona
     add dst-address=178.22.88.0/21 gateway=zaborona
     add dst-address=178.237.16.0/20 gateway=zaborona
     add dst-address=185.5.136.0/22 gateway=zaborona
     add dst-address=185.16.148.0/22 gateway=zaborona
     add dst-address=185.16.244.0/22 gateway=zaborona
     add dst-address=188.93.56.0/21 gateway=zaborona
     add dst-address=194.186.63.0/24 gateway=zaborona
     add dst-address=195.211.20.0/22 gateway=zaborona
     add dst-address=195.211.128.0/22 gateway=zaborona
     add dst-address=195.218.168.0/24 gateway=zaborona
     add dst-address=208.87.94.0/24 gateway=zaborona
     add dst-address=217.20.144.0/20 gateway=zaborona
     add dst-address=217.69.128.0/20 gateway=zaborona
     
     # VK.com network
     add dst-address=87.240.128.0/18 gateway=zaborona
     add dst-address=93.186.224.0/20 gateway=zaborona
     add dst-address=95.142.192.0/20 gateway=zaborona
     add dst-address=95.213.0.0/18 gateway=zaborona
     add dst-address=185.29.130.0/24 gateway=zaborona
     add dst-address=185.32.248.0/22 gateway=zaborona
     
     # Kaspersky network
     add dst-address=77.74.176.0/21 gateway=zaborona
     add dst-address=91.103.64.0/21 gateway=zaborona
     add dst-address=93.159.224.0/21 gateway=zaborona
     add dst-address=185.54.220.0/23 gateway=zaborona
     add dst-address=185.85.12.0/24 gateway=zaborona
     add dst-address=185.85.14.0/23 gateway=zaborona
     
     # Routes IPv6
     # Yandex network
     /ipv6 route
     add dst-address=2001:678:384::/48 gateway=zaborona
     add dst-address=2620:10f:d000::/44 gateway=zaborona
     add dst-address=2a02:6b8::/32 gateway=zaborona
     add dst-address=2a02:5180::/32 gateway=zaborona
     
     # Mail.ru network
     add dst-address=2a00:1148::/32 gateway=zaborona
     add dst-address=2a00:a300::/32 gateway=zaborona
     add dst-address=2a00:b4c0::/32 gateway=zaborona
     
     # VK.com network
     add dst-address=2a00:bdc0::/36 gateway=zaborona
     add dst-address=2a00:bdc0:e003::/48 gateway=zaborona
     add dst-address=2a00:bdc0:e004::/46 gateway=zaborona
     add dst-address=2a00:bdc0:e008::/48 gateway=zaborona
     add dst-address=2a00:bdc0:f000::/36 gateway=zaborona
     
     # Kaspersky network
     add dst-address=2a03:2480::/33 gateway=zaborona
(можна просто скопіювати все разом в термінал та не вписувати кожну команду)

Список мереж, маршрути на які додавати, брати тут <https://github.com/zhovner/zaborona_help/blob/master/config/openvpn/ccd/DEFAULT> або тут <https://github.com/yurnov/firewall_list/blob/master/address-list>.

Якщо провайдер блокує відповіді сторонніх DNS (як от Google DNS чи OpenDNS) на заблоковані сайти, то додатково слід прописати маршрути до DNS через VPN:
     /ip route add dst-address=8.8.8.8/32 gateway=zaborona
     /ip route add dst-address=8.8.4.4/32 gateway=zaborona

Увага: з поки незрозумілих причин, клієнт OpenVPN на Mikrotik встановлює з’єднання не з першої спроби, у логах:

     10:25:04 ovpn,info zaborona: initializing...
     10:25:04 ovpn,info zaborona: connecting...
     10:25:06 ovpn,info zaborona: using encoding - AES-128-CBC/SHA1
     10:25:06 ovpn,info zaborona: terminating... - no ip address provided
     10:25:07 ovpn,info zaborona: initializing...
     10:25:07 ovpn,info zaborona: connecting...
     10:25:09 ovpn,info zaborona: using encoding - AES-128-CBC/SHA1
     10:25:09 ovpn,info zaborona: terminating... - no ip address provided
     10:25:09 ovpn,info zaborona: initializing...
     10:25:09 ovpn,info zaborona: connecting...
     10:25:12 ovpn,info zaborona: using encoding - AES-128-CBC/SHA1
     10:25:12 ovpn,info zaborona: terminating... - no ip address provided

Через деякий час (до 20-30 хвилин!!!) з’єднання відбувається:

    10:25:15 ovpn,info zaborona: initializing...
    10:25:15 ovpn,info zaborona: connecting...
    10:25:18 ovpn,info zaborona: using encoding - AES-128-CBC/SHA1
    10:25:19 ovpn,info zaborona: connected

Не забуваємо налаштувати NAT додавши правило "маскарадінгу"

     /ip firewall nat add chain=srcnat action=masquerade out-interface=zaborona

 Слід зауважити, якщо усі запити до DNS працюють через VPN, до встановлення з’єднання відповідей не буде!