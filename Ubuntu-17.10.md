Инструкция по настройке VPN соединения для дистрибутива Ubuntu 17.10 _(artful)_

#### Узнать свою версию Ubuntu вы можете с помощью команды "lsb_release -a"
```
$ lsb_release -a
No LSB modules are available.
Distributor ID:	Ubuntu
Description:	Ubuntu 17.10
Release:	17.10
Codename:	artful
```

***

## Обновление системы
Добавляем официальный "Universe" репозиторий в список используемых:
```
$ sudo add-apt-repository universe
```

Обновляем систему до актуального состояния:
```
$ sudo apt update
$ sudo apt upgrade
```
### Устанавливаем клиент openvpn и необходимые зависимости:

_начиная с версии 17.10, Ubuntu поставляется с рабочей средой Gnome, поэтому устанавливаем соотвествующий пакет_
```
$ sudo apt install network-manager-openvpn-gnome
```
_если вы используете другую рабочую среду, можете попробовать установить классическую версию_
```
$ sudo apt install network-manager-openvpn
```
_перезапускаем сервис менеджера сетевых соединений_
```
$ sudo systemctl restart network-manager
```

### Проверяем, что openvpn клиент установился корректно:
```
$ openvpn --version
OpenVPN 2.4.3 x86_64-pc-linux-gnu...
```

***

### Добавление конфигурации zaborona.help
1) Скачать файл конфигурации https://zaborona.help/zaborona-help.ovpn  
Сохранить его, но не запускать.
2) Переходим в настройки VPN соедиления:

![](https://cdn.pbrd.co/images/HbkqlIK.png)

3) Импортируем файл конфигурации:

![](https://cdn.pbrd.co/images/HbkrKTp.png)

4) Активируем чекбокс "Использовать это соединение только для ресурсов этой сети":

![](https://cdn.pbrd.co/images/HbkuFhT.png)

Поле этого можем активировать VPN соедениние.
