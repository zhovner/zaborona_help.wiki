_Протестовано з EdgeRouter X SFP v1.9.7+hotfix.4 (+ EdgeRouter ER-8/ERPro-8/EP-R8)_

* Логінимось на маршрутизатор по `ssh`

  `ssh ubnt@192.168.1.1`

  _Користувач за замовчуванням:_ `ubnt`

  _Пароль за замовчуванням:_ `ubnt`

  _IP адреса за замовчуванням:_ `192.168.1.1`

Підключення до Zaborona.help напряму (для тих, у кого працює пряме підключення):

* Завантажуємо файл налаштування VPN на роутер [zaborona-help.ovpn](https://zaborona.help/openvpn-client-config/zaborona-help_maxroutes.ovpn)

  `curl https://zaborona.help/zaborona-help.ovpn --output /config/zaborona-help_maxroutes.ovpn`

Підключення до Zaborona.help через Європу (для тих, у кого не працює пряме підключення):

* Завантажуємо один з файлів налаштування VPN на роутер:

[srv0.zaborona-help_maxroutes.ovpn](https://zaborona.help/openvpn-client-config/srv0.zaborona-help_maxroutes.ovpn) TCP

[srv0.zaborona-help-UDP-no-encryption_maxroutes.ovpn](https://zaborona.help/openvpn-client-config/srv0.zaborona-help-UDP-no-encryption_maxroutes.ovpn) UDP

  `curl https://zaborona.help/openvpn-client-config/srv0.zaborona-help_maxroutes.ovpn --output /config/srv0.zaborona-help_maxroutes.ovpn`

  або

  `curl https://zaborona.help/openvpn-client-config/srv0.zaborona-help-UDP-no-encryption_maxroutes.ovpn --output /config/srv0.zaborona-help-UDP-no-encryption_maxroutes.ovpn`

* Переводимо маршрутизатор в режим конфігурації

  `configure`

* Додаємо новий мережевий інтерфейс і присвоюємо йому завантажену конфігурацію

Підключення до Zaborona.help напряму (для тих, у кого працює пряме підключення):

  `set interfaces openvpn vtun0 config-file /config/zaborona-help_maxroutes.ovpn`

Підключення до Zaborona.help через Європу (для тих, у кого не працює пряме підключення):

  `set interfaces openvpn vtun0 config-file /config/srv0.zaborona-help_maxroutes.ovpn`

або

  `set interfaces openvpn vtun0 config-file /config/srv0.zaborona-help-UDP-no-encryption_maxroutes.ovpn`

* Зберігаємо зміни

  `commit`

  `save`

* Можна вийти з маршрутизатора

  `exit`

* Логінимося через веб-браузер http://192.168.1.1/ і переходимо на закладку _Dashbaord_

* Маємо +1 додатковий інтерфейс з типом `openvpn` і отриманою IP адресою

![](https://i.imgur.com/2T5QzBK.png)

* Переходимо на вкладку _Firewall/NAT_ --> _NAT_

* Додаємо нове правило NAT

  * `+ Add Source NAT rule`

  * `Description` - _zaborona-help.ovpn_

  * `Outbound Interface` - _vtun0_

  * `Translation` - _Use Masquerade_

  * `Protocol` - _All protocols_

  * `Save`

![](https://i.imgur.com/Q8gsLTO.png)

* Перевіряємо, чи можна зайти наприклад на 

[![VK](https://upload.wikimedia.org/wikipedia/commons/thumb/2/21/VK.com-logo.svg/192px-VK.com-logo.svg.png)](https://vk.com/)
[![Yandex](https://upload.wikimedia.org/wikipedia/commons/thumb/9/91/Yandex_logo_en.svg/130px-Yandex_logo_en.svg.png)](https://yandex.com)