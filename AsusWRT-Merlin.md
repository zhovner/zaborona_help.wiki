Перед настройкой роутера желательно проверить работу сервиса [на компьютере.](https://zaborona.help/windows.html)

***

Эта инструкция относится к роутерам с прошивкой [AsusWRT-Merlin](https://asuswrt.lostrealm.ca/)

***

1. Скачиваем файл настроек VPN:

Подключение к серверам Zaborona.help напрямую (у кого работает прямое подключение):

[zaborona-help.ovpn](https://zaborona.help/zaborona-help.ovpn)

Подключение к серверам Zaborona.help через Европу (у кого не работает прямое подключение):

[srv0.zaborona-help_maxroutes.ovpn](https://zaborona.help/openvpn-client-config/srv0.zaborona-help_maxroutes.ovpn)

[srv0.zaborona-help-UDP-no-encryption_maxroutes.ovpn](https://zaborona.help/openvpn-client-config/srv0.zaborona-help-UDP-no-encryption_maxroutes.ovpn)

2. Заходим в веб-интерфейс роутера. По умолчанию `http://192.168.1.1`  

![](https://imgur.com/g1OqcFW.jpg)

3. Переходим в пункт `IPv6` и меняем Тип подключения с `Отключить` на `Native`. Нажимаем кнопку `Применить`.

![](http://i.imgur.com/EnYj1XL.jpg)

4. Переходим в пункт `VPN` и нажимаем на вкладку `OpenVPN Clients`
  
![](http://imgur.com/arkXv3C.jpg)

5. Нажимаем кнопку `Обзор`, выбираем скачанный файл `zaborona-help.ovpn` и нажимаем кнопку `Отправить`  

6. Поле нажатия на кнопку `Ок` в поле `Server Address and Port` появится адрес `vpn.zaborona.help`

7. Проверяем, чтобы переключатель `Start with WAN` был в положении `Да`.

![](http://imgur.com/3fBEygv.jpg)

9. Нажимаем кнопку `Применить`.

10. Переводим ползунок `Service state` в положение `ON`.

Пример успешного подключения:

![](http://imgur.com/DipFW2X.jpg)
![](http://imgur.com/5xZ3HGx.jpg)
![](http://imgur.com/Oprya8O.jpg)

11. Заходим на страницу 'Локальная сеть' - 'DHCP-сервер' и прописываем настройки серверов DNS, как указано на картинке:
![](http://www.imageup.ru/img2/2961056/dns.jpg)

