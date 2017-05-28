Перед настройкой роутера желательно проверить работу сервиса [на компьютере.](https://zaborona.help/windows.html)

***

Эта инструкция относится к роутерам с прошивкой [AsusWRT-Merlin](https://asuswrt.lostrealm.ca/)

***

1. Скачиваем файл настроек VPN [zaborona-help.ovpn](https://zaborona.help/zaborona-help.ovpn)

2. Заходим в веб-интерфейс роутера. По умолчанию `http://192.168.1.1`  

![](https://imgur.com/g1OqcFW.jpg)

3. Переходим в пункт `VPN` и нажимаем на вкладку `OpenVPN Clients`
  
![](http://imgur.com/arkXv3C.jpg)

4. Нажимаем кнопку `Обзор`, выбираем скачанный файл `zaborona-help.ovpn` и нажимаем кнопку `Отправить`  

5. Поле нажатия на кнопку `Ок` в поле `Server Address and Port` появится адрес `vpn.zaborona.help`

6. Проверяем, чтобы переключатель `Start with WAN` был в положении `Да`.

![](http://imgur.com/3fBEygv.jpg)

7. Проматываем страницу вниз и в поле `Пользовательские конфигурации` добавляем строки:

>pull-filter ignore "ifconfig-ipv6"

>pull-filter ignore "route-ipv6"


![](http://imgur.com/mHa0j7L.jpg)

8. Нажимаем кнопку `Применить`.

9. Переводим ползунок `Service state` в положение `ON`.

Пример успешного подключения:

![](http://imgur.com/DipFW2X.jpg)
![](http://imgur.com/5xZ3HGx.jpg)
![](http://imgur.com/Oprya8O.jpg)

