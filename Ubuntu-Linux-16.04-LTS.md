Инструкция подходит только для Ubuntu 16.04 LTS (Xenial).  

### Узнать версию Ubuntu
```
$ lsb_release -a
No LSB modules are available.
Distributor ID:	Ubuntu
Description:	Ubuntu 16.04.2 LTS
Release:	16.04
Codename:	xenial
```

***

## Обновление системы

Перед началом установки обновите систему до актуального состояния:
```
$ sudo apt update
$ sudo apt upgrade
```

## Установка OpenVPN 
В репозиториях Ubuntu 16.04 находится устаревшая версия OpenVPN 2.3.  
Рекомендуется установить актуальную версию OpenVPN 2.4 из [официального репозитория openvpn.net.](https://community.openvpn.net/openvpn/wiki/OpenvpnSoftwareRepos)  

### Добавление репозитория
Перейти в режим суперпользователя root:  
```
sudo -s
```
Добавить GPG ключ для проверки подписи пакетов:  
```
wget -O - https://swupdate.openvpn.net/repos/repo-public.gpg|apt-key add -
```
Добавить репозиторий в apt sources list:  
```
echo "deb http://build.openvpn.net/debian/openvpn/release/2.4 xenial main" > /etc/apt/sources.list.d/openvpn-aptrepo.list
```
### Установка пакетов
Теперь можно установить пакет OpenVPN и плагин для Network Manager:
```
sudo apt  update
sudo apt install openvpn network-manager-openvpn-gnome
```
Чтобы Network Manager инициализировал плагин openvpn необходимо перелогиниться в системе или перезагрузиться.

## Добавление конфигурации Zaborona VPN
Скачать файл конфигурации VPN Zaborona https://zaborona.help/zaborona-help.ovpn  
Сохранить его но не запускать.  

Зайти в `системные настройки` и выбрать пункт `Сеть`:  
  
![](http://i.imgur.com/7wMga9n.png)

Добавить интерфейс `VPN` и выбрать `Импортировать конфигурацию из файла`:    

![](http://i.imgur.com/LmSRKRP.png)  
  
![](http://i.imgur.com/1tmbnYT.png)

Нажать `Создать` и выбрать скачанный файл `zaborona-help.ovpn`.  
Далее сохранить конфигурацию без изменений.  
  
![](http://i.imgur.com/7tX9bkN.png)





