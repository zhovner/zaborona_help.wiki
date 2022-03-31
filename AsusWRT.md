Перед настройкой роутера желательно проверить работу сервиса [на компьютере.](https://zaborona.help/windows.html)

Информация: С недавнего времени, на стоковых прошивках наблюдаются проблемы с работой OpenVPN и Забороны (проблема связана с приоритетом маршрутов, которые нельзя изменить простым способом). Для корректной работы обхода блокировок, рекомендуется прошить роутер на альтернативную прошивку AsusWRT Merlin, Padavan, Tomato для корректной работы Забороны на роутерах Asus.

***


1. Скачиваем файл настроек VPN:

Подключение к серверам Zaborona.help напрямую (у кого работает прямое подключение):

TCP: [zaborona-help.ovpn](https://zaborona.help/zaborona-help.ovpn)

UDP: [zaborona-help-UDP-no-encryption.ovpn](https://zaborona.help/openvpn-client-config/zaborona-help-UDP-no-encryption.ovpn)

Подключение к серверам Zaborona.help через Европу (у кого не работает прямое подключение):

TCP: [srv0.zaborona-help_maxroutes.ovpn](https://zaborona.help/openvpn-client-config/srv0.zaborona-help_maxroutes.ovpn)

UDP: [srv0.zaborona-help-UDP-no-encryption_maxroutes.ovpn](https://zaborona.help/openvpn-client-config/srv0.zaborona-help-UDP-no-encryption_maxroutes.ovpn)

2. Заходим в веб-интерфейс роутера. По умолчанию `http://192.168.1.1`  
  
![](https://i.imgur.com/25rNjAK.png)


3. Переходим в пункт `VPN --> Дополнительные настройки` и нажимаем на вкладку `VPN Client`  
  
![](http://i.imgur.com/7dnVE45.png)  

4. Нажимаем кнопку `Add profile` и выбираем `OpenVPN`  
4.1. В после `Описание` вводим название `Zaborona`. Остальные поля оставляем пустые.  
4.2. Нажимаем кнопку `Обзор`, выбираем скачанный файл, например, `zaborona-help.ovpn` и нажимаем кнопку `Отправить`   
  
![](http://i.imgur.com/NXusRe9.png)  


5. Поcле нажатия на кнопку `Ок` в поле `VPN сервер список` появится подключение, напротив которого необходимо нажать кнопку `Connect`  
  
6. Если после проделанных манипуляций напротив подключения отображается голубой крестик необходимо:
6.1. Перейти в настройки IPv6 и отключить (в случае если провайдер не предоставляет подключение по данному протоколу)
6.2. В пункте "Интернет" меняем значение параметра "Режим DHCP запросов" с "агрессивный" на "нормальный"

Пример успешного подключения

![](http://i.imgur.com/VJ1dMOv.png)  

![](http://i.imgur.com/4NmKHyp.png)

7. Заходим на страницу 'Локальная сеть' - 'DHCP-сервер' и прописываем настройки серверов DNS, как указано на картинке:
![](http://www.imageup.ru/img2/2961056/dns.jpg)