Перед настройкой роутера желательно проверить работу сервиса [на компьютере.](https://zaborona.help/windows.html)

Информация: С недавнего времени, на стоковых прошивках наблюдаются проблемы с работой OpenVPN и Забороны (проблема связана с приоритетом маршрутов, которые нельзя изменить простым способом). Для корректной работы обхода блокировок, рекомендуется прошить роутер на альтернативную прошивку AsusWRT Merlin, Padavan, Tomato для корректной работы Забороны на роутерах Asus.
UPD: 09.24 

***


1. Скачиваем файл настроек VPN:

Подключение к серверам Zaborona.help напрямую (у кого работает прямое подключение):

TCP: [zaborona-help.ovpn](https://zaborona.help/zaborona-help.ovpn)

UDP: [zaborona-help-UDP-no-encryption.ovpn](https://zaborona.help/openvpn-client-config/zaborona-help-UDP-no-encryption.ovpn)

Подключение к серверам Zaborona.help через Европу (у кого не работает прямое подключение):

TCP: [srv0.zaborona-help_maxroutes.ovpn](https://zaborona.help/openvpn-client-config/srv0.zaborona-help_maxroutes.ovpn)

UDP: [srv0.zaborona-help-UDP-no-encryption_maxroutes.ovpn](https://zaborona.help/openvpn-client-config/srv0.zaborona-help-UDP-no-encryption_maxroutes.ovpn)   

Альтернативная рабочая конфигурация для роутеров ASUS на стоке [скачать](https://github.com/mm7sale/trash_delta/blob/main/asus_max_router_zab.ovpn)

Ссылка на скачиваемые .opvn файлы [НАЖМИ](https://github.com/zhovner/zaborona_help/tree/master/openvpn-client-config)
2. Заходим в веб-интерфейс роутера. По умолчанию `http://192.168.1.1`  
  
![](https://i.imgur.com/25rNjAK.png)


3. Переходим в пункт `VPN --> Дополнительные настройки` и нажимаем на вкладку `VPN Client`  
  
![](http://i.imgur.com/7dnVE45.png)  

4. Нажимаем кнопку `Add profile` и выбираем `OpenVPN`  
4.1. В после `Описание` вводим название `Zaborona`. Остальные поля оставляем пустые.  
4.2. Нажимаем кнопку `Обзор`, выбираем скачанный файл, например, `zaborona-help.ovpn` и нажимаем кнопку `Загрузить` далее `Отправить/ОК`   
  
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
Основные ДНС-сервера:
Первичный DNS (OpenDNS) — 208.67.222.222
Вторичный DNS (OpenDNS) — 208.67.220.220
ИХ нужно вписывать вместо старых адрессов!

ВАЖНЫЕ ЗАМЕТКИ:
Если что то не идёт, нужно читать "Системный журнал"!
У меня была ошибка `rc_service: httpd 1035:notify_rc restart_vpncall
 vpnclient5: Get CA failed`- это значит что не правильно настроен файл
Потом была ошибка постоянной recconect `TCP: connect to [AF_INET]94.242.57.109:1196 failed: Operation timed out` - Это значило что неправильно установленные переменный для работы типо: DNS данные или Основные сервера ( Все эти данные есть на главной странице https://zaborona.help/extra.html)
в моём случае в файле zaborona-help.ovpn в строке 8 9 
`8 # Remote server here
 9 remote vpn.zaborona.help` `vpn.zaborobna.help` - заменил на `srv0.vpn.zaborona.help` с главной страницы
