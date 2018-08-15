Данная инструкция написана для Ubuntu 16.04, но эти шаги работают также и для последующих релизов Ubuntu (вплоть до 18.04).

#### Узнать версию Ubuntu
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
В более новых релизах Ubuntu можно устанавливать `openvpn`,`network-manager-openvpn` и `network-manager-openvpn-gnome` сразу из репозиториев Ubuntu.


#### Добавление репозитория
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
#### Установка пакета
Теперь можно установить пакет OpenVPN :
```
sudo apt update
sudo apt install openvpn
```

## Установка GUI
Для настройки OpenVPN с помощью графического интерфейса нужно установить плагин для Network Manager:
```
sudo apt install network-manager-openvpn-gnome
```
Чтобы Network Manager инициализировал плагин openvpn необходимо перелогиниться в системе или перезагрузиться.

## Добавление конфигурации Zaborona VPN
Скачать файл конфигурации VPN Zaborona https://zaborona.help/zaborona-help.ovpn  
Сохранить его но не запускать.  

Зайти в `системные настройки` и выбрать пункт `Сеть`:  
  
![](http://i.imgur.com/L26i8me.png)

Добавить интерфейс `VPN` и выбрать `Импортировать конфигурацию из файла`:    

![](http://i.imgur.com/2tZtWnt.png)  
  
![](http://i.imgur.com/iYOz7Nr.png)

Нажать `Создать` и выбрать скачанный файл `zaborona-help.ovpn`.  
Далее сохранить конфигурацию без изменений.  
  
![](http://i.imgur.com/5iFWfqh.png)

VPN подключение создано.

Заходим в свойства созданного VPN, нажимаем вкладку "Параметры IPv4", нажимаем кнопку "Маршруты". Ставим чекбокс
"Использовать это соединение только для ресурсов этой сети".

![](http://i.imgur.com/vflwgfZ.png)

Для корректной работы (скрин из xfce4):

![](http://storage4.static.itmages.com/i/17/0601/h_1496290955_5877045_cc7f9887f0.png)

Тоже самое проделываем во вкладке "Параметры IPv6"

![](https://i.imgur.com/LXVp2lI.png)

Теперь его можно активировать:  
  
![](http://i.imgur.com/bJ1LBEB.png)

## Настройка автоматического подключения

Для автоматического подключения после перезагрузки:
1. Выберите в списке подключений Вашу обычную сеть.
2. Нажмите "Параметры".
3. Перейдите на вкладку "Основное".
4. Поставьте галочку "Автоматически подключаться к VPN при использовании этого соединения".
5. Выберите "Zaborona-help".
6. Нажмите "Сохранить". 

## Проблемы

Если соединение к заблокированным ресурсам сбрасывается(сайт перестаёт грузиться) или имеется [подобная проблема](https://github.com/zhovner/zaborona_help/issues/52), отключите dnsmasq и перезагрузите NetworkManager:

```sudo sed -i '/dns=dnsmasq/c\#dns=dnsmasq' /etc/NetworkManager/NetworkManager.conf && sudo service network-manager restart```

Если только часть заблокированных сайтов открывается, а другая (в частности Яндекс и Mail.Ru) - нет, то попробуйте вручную прописать DNS сервера в настройках VPN подключения: `74.82.42.42` и `77.88.8.8`. (см. https://medium.com/@zaborona/%D1%80%D0%B5%D1%88%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BF%D1%80%D0%BE%D0%B1%D0%BB%D0%B5%D0%BC-%D1%81-yandex-ua-%D0%B8-mail-ru-a954cae5156c)

https://medium.com/@zaborona/%D1%80%D0%B5%D1%88%D0%B5%D0%BD%D0%B8%D0%B5-%D0%BF%D1%80%D0%BE%D0%B1%D0%BB%D0%B5%D0%BC-%D1%81-yandex-ua-%D0%B8-mail-ru-a954cae5156c