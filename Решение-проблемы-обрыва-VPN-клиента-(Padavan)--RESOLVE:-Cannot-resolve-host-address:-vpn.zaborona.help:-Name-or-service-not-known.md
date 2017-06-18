# Предположительная причина проблемы
_Вероятно, скрипты установки DNS в прошивке вашего роутера написаны неправильно и не убирают DNS VPN на время переподключения. OpenVPN пытается получить IP-адрес домена vpn.zaborona.help через DNS-сервер внутри VPN, но VPN-соединение в это время не установлено._

## Пример ошибки. Роутер Xiaomi Router 3 (Padavan)

*  **Без всякой на то причины,не имея закономерности отваливается VPN-клиент с примерно таким логом ошибки:**
***


Jun 14 12:03:34 openvpn-cli[17660]: 239 variation(s) on previous 10 message(s) suppressed by --mute

Jun 14 12:03:34 openvpn-cli[17660]: read TCPv4_CLIENT: Connection timed out (code=145)

Jun 14 12:03:34 openvpn-cli[17660]: Connection reset, restarting [0]

Jun 14 12:03:34 openvpn-cli[17660]: SIGUSR1[soft,connection-reset] received, process restarting

Jun 14 12:03:34 openvpn-cli[17660]: Restart pause, 5 second(s)

Jun 14 12:03:39 openvpn-cli[17660]: NOTE: the current --script-security setting may allow this configuration to call user-defined scripts

Jun 14 12:03:39 openvpn-cli[17660]: Socket Buffers: R=[87380->87380] S=[16384->16384]

Jun 14 12:04:39 openvpn-cli[17660]: RESOLVE: Cannot resolve host address: vpn.zaborona.help: Name or service not known

Jun 14 12:05:39 openvpn-cli[17660]: RESOLVE: Cannot resolve host address: vpn.zaborona.help: Name or service not known

Jun 14 12:06:44 openvpn-cli[17660]: RESOLVE: Cannot resolve host address: vpn.zaborona.help: Name or service not known

Jun 14 12:07:49 openvpn-cli[17660]: RESOLVE: Cannot resolve host address: vpn.zaborona.help: Name or service not known

Jun 14 12:08:54 openvpn-cli[17660]: RESOLVE: Cannot resolve host address: vpn.zaborona.help: Name or service not known

Jun 14 12:09:59 openvpn-cli[17660]: RESOLVE: Cannot resolve host address: vpn.zaborona.help: Name or service not known

Jun 14 12:11:04 openvpn-cli[17660]: RESOLVE: Cannot resolve host address: vpn.zaborona.help: Name or service not known

Jun 14 12:12:09 openvpn-cli[17660]: RESOLVE: Cannot resolve host address: vpn.zaborona.help: Name or service not known

Jun 14 12:13:14 openvpn-cli[17660]: RESOLVE: Cannot resolve host address: vpn.zaborona.help: Name or service not known

Jun 14 12:14:19 openvpn-cli[17660]: RESOLVE: Cannot resolve host address: vpn.zaborona.help: Name or service not known

Jun 14 12:15:24 openvpn-cli[17660]: NOTE: --mute triggered...
* **После чего не то чтоб зайти в (Mail Yandex VK)....не заходит даже на обычные сайты вроде (Google) и.т.д выдавая такую ошибку:**
***

<a target="_blank" href="http://radikal.ru"><img src="http://s009.radikal.ru/i307/1706/1a/8565c3ca5792.png" /></a>

### Решение проблемы
* **Нужно заменить домен** _vpn.zaborona.help_ **в настройках роутера на один из IP адресов серверов которые собственно использует** _"zaborona.help"_ .` Например на 94.242.59.156` см. ниже
1. **В разделе VPN-клиент** `>>---> Удаленный VPN-сервер (IP или DNS-хост):`_(ввести вместо домена "vpn.zaborona.help")_**любой IP-адрес их сервера например** `"94.242.59.156"`(где и как смотреть список серверов zaborona опишу в конце)
<a target="_blank" href="http://radikal.ru"><img src="http://s016.radikal.ru/i336/1706/16/5e2b4eb256d1.png" /></a>
1. **Нажать**  _"Применить"_ **и пользоваться без обрывов =)**
### Посмотреть IP-адреса "vpn.zaborona.help" в любое время можно так:
***


* **У** _"vpn.zaborona.help"_ н**есколько А-записей на этом домене, то есть сразу много IP-адресов. Это сделано для балансировки нагрузки. Вы можете узнать все адреса используя сервис вроде** https://host-tracker.com .**В верхнем правом углу можно ввести адрес домена**  _"vpn.zaborona.help"_ ,**и он будет запрошен из множества локаций по всему миру. Так можно увидеть все IP адреса, на которые указывает доменное имя.После чего выбираем который нам нравится и пользуемся.** см. ниже
1. **В правом верхнем углу вводим адрес домена** _"vpn.zaborona.help"_ **и нажимаем** `GO`
<a target="_blank" href="http://radikal.ru"><img src="http://s014.radikal.ru/i328/1706/34/2be0fe675933.png" /></a>

2. **Ждем секунд 5** _(если вдруг появится проверка робот вы или нет,ставите галочку я не робот)_ **пока появятся ниже огромный список IP-адресов и выбираем который нравится.Тот который мы рассматривали в примере стоит девятым.**

<a target="_blank" href="http://radikal.ru"><img src="http://s019.radikal.ru/i644/1706/f4/e4bf6548af7d.png" /></a>

**Надеюсь информация кому-то станет полезной!**





