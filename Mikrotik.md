Завантажуємо сертифікати на Mikrotik та імпортуємо їх:

     /certificate import file-name=zaborona-help.crt
     /certificate import file-name=zaborona-help.crt
     /certificate import file-name=zaborona-help.key 

Створюємо інтерфейс для клієнта OpenVPN zaborona згідно із налаштуваннями vpn.zaborona.help 

     /interface ovpn-client add name="zaborona" connect-to=vpn.zaborona.help port=1194 add-default-route=no disabled=no certificate=zaborona-help.crt_0 user="none" password="none" cipher=aes128

Перевіряємо інтерфейс:

     /interface ovpn-client monitor zaborona once

Результат повинен бути схожим на

        status: connected
        uptime: 5m26s
      encoding: AES-128-CBC/SHA1
           mtu: 1500

Через особливості клієнта OpenVPN на Mikrotik, маршрути не отримуються, їх треба добавити руками:

    /ip route add dst-address=87.240.128.0/18 gateway=zaborona
    /ip route add dst-address=93.186.224.0/20 gateway=zaborona
    /ip route add dst-address=95.142.192.0/20 gateway=zaborona
    /ip route add dst-address=95.213.0.0/18 gateway=zaborona
    /ip route add dst-address=185.29.130.0/24 gateway=zaborona
    /ip route add dst-address=185.32.248.0/22 gateway=zaborona

Список мереж, маршрути на які добавляти брати <https://github.com/zhovner/zaborona_help/blob/master/config/openvpn/ccd/DEFAULT> або <https://github.com/yurnov/firewall_list/blob/master/address-list>.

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

 Слід зауважити, якщо усі запити до DNS працюють через VPN, до встановлення з’єднання відповідей не буде!