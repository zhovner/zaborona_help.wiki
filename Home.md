# Инструкции по настройки [Zaborona VPN](https://zaborona.help)

На этой странице вы можете добавить свою инструкцию или исправить чужую.  
Вносите правки, если вы уверены в правильности ваших рекомендаций.

### Блокировка учетных записей на Github (Your account has been flagged)
Если ваш аккаунт на GitHub зарегистрирован недавно, или имеет низкую активность, вас могут автоматически заблокировать при попытке редактирования страницы в Wiki. Если это случилось, напишите [в поддержку GitHub](https://github.com/contact) и попросите разблокировать аккаунт.  [Как избежать блокировки GitHub](https://github.com/zhovner/zaborona_help/wiki/Как-избежать-блокировки-github)


Обсудить инструкции и задать вопросы можно в комментариях [здесь](https://zaborona.help/extra.html).  
Если вы нашли ошибку в настройке наших серверов — создайте [issue](https://github.com/zhovner/zaborona_help/issues)

***

**Внимание! Для корректной работы "Заборона VPN", у Вас должны быть прописаны наши ДНС сервера. Во время активного VPN соединения, все DNS-запросы уходят на наш VPN-сервер и обрабатываются на нем, не уходя дальше. Если VPN-соединение разрывается, то у Вас интернет продолжит работать, используя публичные сервера. После подключения к "Заборона VPN", у Вас автоматически установится ДНС-сервер нашей внутренней сети. Обычно его достаточно и дополнительных манипуляций не требуется для корректной работы обхода блокировок на ОС Windows, macOS и Android. Для роутеров и ОС Линукс, ДНС-сервера, указанные ниже, необходимо прописать вручную (в настройках DHCP-сервера либо в настройках WAN-подключения), так как эти системы не поддерживают автоматическое получение ДНС-серверов из конфигурационного файла. Прописывание наших ДНС-серверов необходимо для корректной работы обхода блокировки сайтов. При использовании любых других ДНС-серверов, не указанных здесь - обход блокировок будет работать не корректно либо не будет работать вообще.**

Рекомендуемые:
- [x] Первичный DNS (OpenDNS) — 208.67.222.222
- [x] Вторичный DNS (OpenDNS) — 208.67.220.220
***


## Роутеры 
* [AsusWRT](/zhovner/zaborona_help/wiki/AsusWRT)
* [AsusWRT-Merlin](/zhovner/zaborona_help/wiki/AsusWRT-Merlin)
* [DD-WRT](https://github.com/zhovner/zaborona_help/wiki/DD-WRT) 
* [OpenWRT Chaos Calmer](/zhovner/zaborona_help/wiki/OpenWRT-Chaos-Calmer-15.05.1)
* [Padavan](https://github.com/zhovner/zaborona_help/wiki/Padavan)
* [Mikrotik](https://github.com/zhovner/zaborona_help/wiki/Mikrotik)
* [VyOS](https://github.com/zhovner/zaborona_help/wiki/VyOS)
* [Zyxel Keenetic](https://github.com/zhovner/zaborona_help/wiki/Zyxel-Keenetic)
* [Zyxel Keenetic (new web interface)](https://github.com/zhovner/zaborona_help/wiki/Zyxel-Keenetic-(new-web-interface))
* [Tomato](https://github.com/zhovner/zaborona_help/wiki/Tomato)
* [OpenWRT LEDE (TP-Link only)](https://github.com/zhovner/zaborona_help/wiki/OpenWRT-LEDE-(TP-Link-only))
* [OpenWrt 18.06 — установка за 30 секунд.](https://github.com/zhovner/zaborona_help/wiki/OpenWrt-18.06-%E2%80%94-%D1%83%D1%81%D1%82%D0%B0%D0%BD%D0%BE%D0%B2%D0%BA%D0%B0-%D0%B7%D0%B0-30-%D1%81%D0%B5%D0%BA%D1%83%D0%BD%D0%B4.)
* [Ubiquiti EdgeRouters](https://github.com/zhovner/zaborona_help/wiki/Ubiquiti-EdgeRouters)
* [UniFi Security Gateway (При подключенном UniFi Controller)](https://github.com/zhovner/zaborona_help/wiki/UniFi-Security-Gateway-(%D0%9F%D1%80%D0%B8-%D0%BF%D0%BE%D0%B4%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD%D0%BD%D0%BE%D0%BC-UniFi-Controller))
* [Альтернативный вариант подмены ДНС серверов провайдера на ДНС сервера Zaborona (для всех роутеров)](https://github.com/zhovner/zaborona_help/wiki/%D0%90%D0%BB%D1%8C%D1%82%D0%B5%D1%80%D0%BD%D0%B0%D1%82%D0%B8%D0%B2%D0%BD%D1%8B%D0%B9-%D0%B2%D0%B0%D1%80%D0%B8%D0%B0%D0%BD%D1%82-%D0%BF%D0%BE%D0%B4%D0%BC%D0%B5%D0%BD%D1%8B-%D0%94%D0%9D%D0%A1-%D1%81%D0%B5%D1%80%D0%B2%D0%B5%D1%80%D0%BE%D0%B2-%D0%BF%D1%80%D0%BE%D0%B2%D0%B0%D0%B9%D0%B4%D0%B5%D1%80%D0%B0-%D0%BD%D0%B0-%D0%94%D0%9D%D0%A1-%D1%81%D0%B5%D1%80%D0%B2%D0%B5%D1%80%D0%B0-Zaborona)

## Поддерживаемые модели роутеров
Это те модели, на которые можно установить альтернативные прошивки. За неимением возможности протестировать все роутеры, на которые можно 100% установить OpenVPN-**клиент**, список дополняется по мере возможности по информации от самих пользователей.

Роутеры, которые поддерживают OpenVPN-**клиент** на стоковых (официальных) прошивках:
- [x] Mikrotik v6.40+
- [x] Keenetik v2.05+
- [x] EdgeRouter v2.0+

Информация предоставлена пользователями, которые используют разные роутеры для установки OpenVPN.

## Десктопные ОС
* [Ubuntu 17.10](https://github.com/zhovner/zaborona_help/wiki/Ubuntu-17.10)
* [Ubuntu Linux 16.04 LTS](https://github.com/zhovner/zaborona_help/wiki/Ubuntu-Linux-16.04-LTS)
* [Arch Linux KDE](https://github.com/zhovner/zaborona_help/wiki/Arch-Linux-KDE-gui)
* [Arch Linux no-GUI](https://github.com/zhovner/zaborona_help/wiki/Arch-Linux-%D0%B1%D0%B5%D0%B7-Network-Manager)
* [FreeBSD](https://github.com/zhovner/zaborona_help/wiki/FreeBSD)
* [Автоматическая настройка vpn.zaborona.help _(скрипт)_ для Windows (Установка\Настройка\Подключение)](https://github.com/zhovner/zaborona_help/wiki/Автоматическая-настройка-vpn.zaborona.help-для-Windows)
* [Автоматический запуск OpenVPN-подключения в Windows](https://github.com/zhovner/zaborona_help/wiki/Автоматический-запуск-OpenVPN-подключения-в-Windows)
* [Windows XP](https://github.com/zhovner/zaborona_help/wiki/Windows-XP)
* [ClearOS 7](https://github.com/zhovner/zaborona_help/wiki/ClearOS-7)
* [OpenVPNPortable](https://drive.google.com/file/d/0BzW47MLmwymyaURDQU1PT2ZDWEE) — При запуске устанавливает драйвера, при закрытии их удаляет. Уже настроено на zaborona.help.

## Мобильные ОС
* [Решение проблемы с Android 4.4](https://github.com/zhovner/zaborona_help/wiki/Android-4.4)
* [Не скачиваются приложения из Play Маркет](https://github.com/zhovner/zaborona_help/wiki/Не-скачиваются-приложения-из-Play-Маркет)
* [Не работает в Chrome для Android](https://github.com/zhovner/zaborona_help/wiki/Не-работает-в-Chrome-для-Android)

## Другое
* [Конфигурация без IPv6](https://github.com/zhovner/zaborona_help/wiki/%D0%9A%D0%BE%D0%BD%D1%84%D0%B8%D0%B3%D1%83%D1%80%D0%B0%D1%86%D0%B8%D1%8F-%D0%B1%D0%B5%D0%B7-IPv6) — для тех у кого возникает ошибка `netsh command failed`

* [Не работает yandex.UA](https://github.com/zhovner/zaborona_help/wiki/Yandex.UA)
* [Обход блокировок без VPN](https://github.com/ValdikSS/GoodbyeDPI)
* [Игнорировать выдаваемые DNS сервера (полезно для корпоративных сетей)](https://github.com/zhovner/zaborona_help/wiki/Ignore-DNS-Server)
* [Убрать определенные адреса из списка проксируемых вручную](https://github.com/zhovner/zaborona_help/wiki/%D0%9A%D0%B0%D0%BA-%D1%83%D0%B1%D1%80%D0%B0%D1%82%D1%8C-%D0%B0%D0%B4%D1%80%D0%B5%D1%81%D0%B0-%D0%B8%D0%B7-%D1%81%D0%BF%D0%B8%D1%81%D0%BA%D0%B0-%D0%BE%D0%B1%D1%85%D0%BE%D0%B4%D0%B0-%D0%B1%D0%BB%D0%BE%D0%BA%D0%B8%D1%80%D0%BE%D0%B2%D0%BE%D0%BA-%D0%B2%D1%80%D1%83%D1%87%D0%BD%D1%83%D1%8E)
* [Блокировка всего региона AS RU](https://github.com/zhovner/zaborona_help/wiki/%D0%91%D0%BB%D0%BE%D0%BA%D0%B8%D1%80%D0%BE%D0%B2%D0%BA%D0%B0-%D0%B2%D1%81%D0%B5%D0%B3%D0%BE-%D1%80%D0%B5%D0%B3%D0%B8%D0%BE%D0%BD%D0%B0-AS-RU)
* [Настройка BGP](https://github.com/zhovner/zaborona_help/wiki/Configuring-BGP)
* [Настройка XRay](https://github.com/zhovner/zaborona_help/wiki/XRay)
* [Настройка Cloak](https://github.com/zhovner/zaborona_help/wiki/Cloak)
* [MikroTik: Cкрипт слежения за сертификатом](https://github.com/zhovner/zaborona_help/wiki/Certificate-watchdog-for-MikroTik-RouterOS-7)

## Ошибки, которые могут появляться во время подключения к Zaborona.help
* [FATAL: All TAP Windows adapters on this system are currently in use](https://github.com/zhovner/zaborona_help/wiki/FATAL:-All-TAP-Windows-adapters-on-this-system-are-currently-in-use)
* [FATAL: There are no TAP Windows adapters on this system or FATAL: Blocking DNS failed](https://github.com/zhovner/zaborona_help/wiki/FATAL:-There-are-no-TAP-Windows-adapters-on-this-system-or-FATAL:-Blocking-DNS-failed.)
* [OpenVPN ROUTE: cannot add more than 100 routes. Please increase the max routes option in the client configuration file](https://github.com/zhovner/zaborona_help/wiki/OpenVPN-ROUTE:-cannot-add-more-than-100-routes.-Please-increase-the-max-routes-option-in-the-client-configuration-file)
* [RESOLVE: Cannot resolve host address: vpn.zaborona.help: Name or service not known](https://github.com/zhovner/zaborona_help/wiki/%D0%A0%D0%B5%D1%88%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BF%D1%80%D0%BE%D0%B1%D0%BB%D0%B5%D0%BC%D1%8B-%D0%BE%D0%B1%D1%80%D1%8B%D0%B2%D0%B0-VPN-%D0%BA%D0%BB%D0%B8%D0%B5%D0%BD%D1%82%D0%B0-(Padavan)--RESOLVE:-Cannot-resolve-host-address:-vpn.zaborona.help:-Name-or-service-not-known)
* [У меня не работает Webmoney, при этом работают Mail.ru, ОК, ВК, Касперский, Dr. Web. Что мне делать?](https://github.com/zhovner/zaborona_help/wiki/%D0%A3-%D0%BC%D0%B5%D0%BD%D1%8F-%D0%BD%D0%B5-%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%B0%D0%B5%D1%82-Webmoney,-%D0%BF%D1%80%D0%B8-%D1%8D%D1%82%D0%BE%D0%BC-%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D0%B0%D1%8E%D1%82-Mail.ru,-%D0%9E%D0%9A,-%D0%92%D0%9A,-%D0%9A%D0%B0%D1%81%D0%BF%D0%B5%D1%80%D1%81%D0%BA%D0%B8%D0%B9,-Dr.-Web.-%D0%A7%D1%82%D0%BE-%D0%BC%D0%BD%D0%B5-%D0%B4%D0%B5%D0%BB%D0%B0%D1%82%D1%8C%3F)
* [Unrecognized option or missing or extra parameter(s) in ovpn: ncp ciphers](https://github.com/zhovner/zaborona_help/wiki/Unrecognized-option-or-missing-or-extra-parameter(s)-in-ovpn:-ncp-ciphers)
* [Ошибка получения маршрутов: RouterOS 7.1 wrong OVPN data](https://github.com/zhovner/zaborona_help/wiki/%D0%9E%D1%88%D0%B8%D0%B1%D0%BA%D0%B0-%D0%BF%D0%BE%D0%BB%D1%83%D1%87%D0%B5%D0%BD%D0%B8%D1%8F-%D0%BC%D0%B0%D1%80%D1%88%D1%80%D1%83%D1%82%D0%BE%D0%B2:-RouterOS-7.1-wrong-OVPN-data)
* [Ошибка получения маршрутов: KeeneticOS - failed to receive an answer from the NDM core](https://github.com/zhovner/zaborona_help/wiki/failed-to-receive-an-answer-from-the-NDM-core)
* [Unrecognized option or missing or extra parameter(s) in configuration: block outside dns](https://github.com/zhovner/zaborona_help/wiki/Unrecognized-option-or-missing-or-extra-parameter(s)-in-configuration:-block-outside-dns)
* [Unrecognized option or missing or extra parameter(s) in configuration: data ciphers](https://github.com/zhovner/zaborona_help/wiki/Unrecognized-option-or-missing-or-extra-parameter(s)-in--configuration:-data-ciphers)
* [На мобильном устройстве не открываются сайты, хотя vpn включен](https://github.com/zhovner/zaborona_help/wiki/%D0%9D%D0%B0-%D0%BC%D0%BE%D0%B1%D0%B8%D0%BB%D1%8C%D0%BD%D0%BE%D0%BC-%D1%83%D1%81%D1%82%D1%80%D0%BE%D0%B9%D1%81%D1%82%D0%B2%D0%B5-%D0%BD%D0%B5-%D0%BE%D1%82%D0%BA%D1%80%D1%8B%D0%B2%D0%B0%D1%8E%D1%82%D1%81%D1%8F-%D1%81%D0%B0%D0%B9%D1%82%D1%8B,-%D1%85%D0%BE%D1%82%D1%8F-vpn-%D0%B2%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD)
* [На ПК не открываются сайты, хотя vpn включен](https://github.com/zhovner/zaborona_help/wiki/%D0%9D%D0%B0-%D0%9F%D0%9A-%D0%BD%D0%B5-%D0%BE%D1%82%D0%BA%D1%80%D1%8B%D0%B2%D0%B0%D1%8E%D1%82%D1%81%D1%8F-%D1%81%D0%B0%D0%B9%D1%82%D1%8B,-%D1%85%D0%BE%D1%82%D1%8F-vpn-%D0%B2%D0%BA%D0%BB%D1%8E%D1%87%D0%B5%D0%BD)
* [OpenVPN настроен на роутере, но есть проблема с открытием сайтов](https://github.com/zhovner/zaborona_help/wiki/OpenVPN-%D0%BD%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B5%D0%BD-%D0%BD%D0%B0-%D1%80%D0%BE%D1%83%D1%82%D0%B5%D1%80%D0%B5,-%D0%BD%D0%BE-%D0%B5%D1%81%D1%82%D1%8C-%D0%BF%D1%80%D0%BE%D0%B1%D0%BB%D0%B5%D0%BC%D0%B0-%D1%81-%D0%BE%D1%82%D0%BA%D1%80%D1%8B%D1%82%D0%B8%D0%B5%D0%BC-%D1%81%D0%B0%D0%B9%D1%82%D0%BE%D0%B2)