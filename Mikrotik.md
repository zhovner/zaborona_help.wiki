<h3 style="color: red">!!! Увага: Оновлення ROS на версію 7.20 та вище (в тому числі 7.20rcX, 7.21betaX), призводить до непрацездатності openvpn з серверами Zaborona.help</h3><br>
Як з"явиться фікс зі сторони розробників, одразу буде повідомлено на цій сторінці<br><br>
На даний час, 16.12.2025, прошивка ROS 7.20.6 та 7.21rc2 мають обмеження на кількість маршрутів до 32 штук.<br><br>
Як тимчасове рішення, використовуйте порт 1198 для Mikrotik. Але при цьому у вас маршрутів не буде або буде їх мінімальна кількість, для коректного функціонування VPN-мережі. Буде використовуватись доступ до сайтів через DNS, тому потрібно, щоб були прописані тільки DNS від Zaborona.help в налаштуваннях роутера IP -> DNS. Всі інші потрібно прибрати, інакше працювати буде не коректно або взагалі не буде працювати.<br><br>
Друга альтернатива - вручну завантажити список маршрутів на роутер за інструкцією:

[MikroTik Script AutoUpdate Routes (RouterOS 7)](https://github.com/zhovner/zaborona_help/wiki/MikroTik-Script-AutoUpdate-Routes-(RouterOS-7))
<br>

**Версія прошивки Mikrotik, повинна бути не нижче 6.45.9, в іншому випадку оновіть прошивку.**<br>
**Якщо у Вас версія ROS 7.1 та вище, то ознайомтесь з інформацією, яка вказана [тут](https://github.com/zhovner/zaborona_help/wiki/%D0%9E%D1%88%D0%B8%D0%B1%D0%BA%D0%B0-%D0%BF%D0%BE%D0%BB%D1%83%D1%87%D0%B5%D0%BD%D0%B8%D1%8F-%D0%BC%D0%B0%D1%80%D1%88%D1%80%D1%83%D1%82%D0%BE%D0%B2:-RouterOS-7.1-wrong-OVPN-data).**<br>

**Для версій  MikroTik RouterOS 7.2rc1-7.2rc7 [налаштування знаходяться тут](https://github.com/zhovner/zaborona_help/issues/230#issuecomment-1081089147).** 
***

Шаблон конфігу вказано для версії прошивки 6.х (підходить і для 7.x)

Завантажуємо сертифікати на Mikrotik та імпортуємо їх:

     /tool fetch url=https://zaborona.help/ca.crt

     /certificate import file-name=ca.crt passphrase=""

     /tool fetch url=https://zaborona.help/zaborona-help.crt

     /certificate import file-name=zaborona-help.crt passphrase=""

     /tool fetch url=https://zaborona.help/zaborona-help.key

     /certificate import file-name=zaborona-help.key passphrase=""

     /certificate set [ find fingerprint="a16dff4e525339d0cf3a9d2883cfde959542eccc7875e7653b5f732d2085668a" ] name=zaborona-help.crt


Створюємо інтерфейс для клієнта OpenVPN zaborona згідно із налаштуваннями vpn.zaborona.help.

Підключення до Zaborona.help для ROS 6.x:

     /interface ovpn-client add name="zaborona" connect-to=srv0.vpn.zaboronahelp.pp.ua port=1196 add-default-route=no disabled=no certificate=zaborona-help.crt user="none" password="none" cipher=aes128

Підключення до Zaborona.help для ROS 7.x:

     /interface ovpn-client add name="zaborona" connect-to=srv0.vpn.zaboronahelp.pp.ua port=1196 add-default-route=no disabled=no certificate=zaborona-help.crt user="none" password="none" cipher=aes128-cbc

Перевіряємо інтерфейс:

     /interface ovpn-client monitor zaborona once

Результат повинен бути схожим на

        status: connected
        uptime: 5m26s
      encoding: AES-128-CBC/SHA1
           mtu: 1500

Не забуваємо налаштувати NAT додавши правило "маскарадінгу"


     /ip firewall nat add chain=srcnat action=masquerade out-interface=zaborona

Якщо так і не запрацює, то потрібно повністю відключити отримання DNS серверів від провайдера і додати альтернативні :

	/ip dhcp-client set use-peer-dns=no number=0
	/interface pppoe-client set use-peer-dns=no number=0
	/ip dns set allow-remote-requests=yes servers=1.1.1.1,1.0.0.1

Як будь-який WAN інтерфейс ovpn-client повинен бути в списку WAN :

	/interface list member add interface=zaborona list=WAN

Якщо провайдер блокує відповіді сторонніх DNS (як от Google DNS чи OpenDNS) на заблоковані сайти, то додатково слід прописати маршрути до DNS через VPN:

	/ip route add dst-address=208.67.222.222/32 gateway=zaborona
	/ip route add dst-address=208.67.220.220/32 gateway=zaborona

Слід зауважити, якщо усі запити до DNS працюють через VPN, до встановлення з’єднання відповідей не буде!