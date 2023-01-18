Инструкция вероятно подойдет и для других дистров на Plasma KDE
### ставим нужные пакеты 
`$ sudo pacman -S networkmanager-openvpn openvpn`
### Добавление конфигурации Zaborona VPN

### Скачать файл конфигурации VPN Zaborona 

Подключение к серверам Zaborona.help:

TCP: [srv0.zaborona-help_maxroutes.ovpn](https://zaborona.help/openvpn-client-config/srv0.zaborona-help_maxroutes.ovpn)

UDP: [srv0.zaborona-help-UDP-no-encryption_maxroutes.ovpn](https://zaborona.help/openvpn-client-config/srv0.zaborona-help-UDP-no-encryption_maxroutes.ovpn)

### 
* заходим в настройки сети
* выбираем добавить новое соединение
* импорт настроек vpn

![](http://i.imgur.com/Pg1k7Je.png)

* на вкладках IPv4 и IPv6 включить в маршрутах по 1 галочке, иначе весь трафик будет через vpn

![](http://i.imgur.com/cpICpXm.png)

## ENJOY