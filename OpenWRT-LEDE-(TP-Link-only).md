***
**Дисклеймер. Я не несу ответственность за "окирпичивание" роутера, сброс настроек и т.д. В моем конкретном случае данный способ работает. Данная статья не гарантирует, что у Вас после проделанных манипуляций все заработает как ожидалось.**
***
**Работоспособность экспериментальной прошивки проверена на *TP-Link TL-740N v4 (с 4 мегабайтами памяти)* но должно работать и на следующих моделях, так как собрано и заточено только под TP-Link'и:**
* *TP Link  WA701ND v1*
* *TP Link  WA701ND v2*
* *TP Link  WR740n v1*
* *TP Link  WR740n v2 (шить то же, что и для для TP Link  WR740n v1)*
* *TP Link  WR740n v3*
* *TP Link  WR740n v4*
* *TP Link  WR740n v5*
* *TP Link  WR740n v6*
* *TP Link  WR741ND v1*
* *TP Link  WR741ND v2*
* *TP Link  WR741ND v4*
* *TP Link  WR741ND v5*
* *TP Link  WR743ND v1*
* *TP Link  WR743ND v2*
* *TP Link  WR841 v1.5*
* *TP Link  WR841 v3*
* *TP Link  WR841 v5*
* *TP Link  WR841 v7*
* *TP Link  WR841 v8*
* *TP Link  WR841 v9*
* *TP Link  WR841 v10*
* *TP Link  WR841 v11*
* *TP Link  WR841 v12*
* *TP Link  WR841 v12*
* *TP Link  WR940n v4*
* *TP Link  WR941ND v2*
* *TP Link  WR941ND v3*
* *TP Link  WR941ND v4*
* *TP Link  WR941ND v5*
* *TP Link  WR941ND v6*
***
**Все прошивки имеют отличительные особенности:**

* *Оболочка LuCI (со стабильной 17.01 ветки)*
* *OpenVPN (mbed TLS) (для обхода блокировок, максимальная скорость около 10 Мбит\с)*
* *Dynamic DNS*
* *Universal Plug'n'Play*
* *Smart Queue Management с дополнительными скриптами (аналог QoS)*
* *IPv6 включен и работает*
* *Удален opkg (установить туда что-либо не получится, и так мало флеш-памяти)*
* *Удален дебаг ядра (меньше нагрузка на ЦП)*
* *Удален неиспользуемый мусор с библиотек ядра (чтобы влез на 4МB флеш)*
* *squashfs блок размером 1 Mib (максимальное сжатие)*
* *Скомпилировано с помощью GCC 6.3*
* *Система очень стабильная, перезагрузки не замечены*

***
**1. Качаете и устанавливаете кастомную прошивку OpenWRT LEDE [отсюда](https://github.com/AlexUnder2010/Stuff/tree/master/OpenVPN%20Experimental). Выбираете обязательно свою модель и ревизию, иначе получите кирпич. Дабы избежать всевозможных проблем, шить НЕ по воздуху - через кабель. Настройки с предыдущей прошивки не сохранятся, да и не нужно чтобы сохранялись.**
***
**ВНИМАНИЕ! Пометка "factory" в имени файла значит, что Вы устанавливаете прошивку впервые с родной прошивки TP-Link'а. Пометка "sysupgrade" в имени файла значит, что Вы можете обновить прошивку с любой текущей OpenWRT на предлагаемую кастомную.**
***
![](https://github.com/AlexUnder2010/Stuff/blob/master/99.png?raw=true)
***
**2. Заходим по новому адресу [http://192.168.1.1](http://192.168.1.1). Стандартный логин - root, пароль - пустое поле.**
***
**3. Теперь нужно загрузить конфиг в роутер. Качаем с [официального сайта](https://winscp.net/eng/download.php) програмку WinSCP - можно портативную. Запускаем программу, выбираем протокол SCP и прописываем адрес роутера - 192.168.1.1. Вводим наш логин и пароль (пустое поле).**
***

![](https://github.com/AlexUnder2010/Stuff/blob/master/11.png)
***
![](https://github.com/AlexUnder2010/Stuff/blob/master/22.png?raw=true)
***
Подключение к серверам Zaborona.help напрямую (у кого работает прямое подключение):

**4. Помещаем [конфиг](https://zaborona.help/openvpn-client-config/zaborona-help_maxroutes.ovpn) в папку /etc/openvpn/**

Подключение к серверам Zaborona.help через Европу (у кого не работает прямое подключение):

**4. Помещаем [конфиг](https://zaborona.help/openvpn-client-config/srv0.zaborona-help_maxroutes.ovpn) в папку /etc/openvpn/**
***
![](https://github.com/vip12/img/blob/master/33.png?raw=true)
***
**5. Идем по пути /etc/ и находим файл _rc.local_.**
![](https://github.com/vip12/img/blob/master/rc.png?raw=true)
 
**Открываем его и вписываем следующее:**

Подключение к серверам Zaborona.help напрямую (у кого работает прямое подключение):

_openvpn --config /etc/openvpn/zaborona-help_maxroutes.ovpn &_

Подключение к серверам Zaborona.help через Европу (у кого не работает прямое подключение):

_openvpn --config /etc/openvpn/srv0.zaborona-help_maxroutes.ovpn &_

_exit 0_
***
![](https://github.com/vip12/img/blob/master/44.png?raw=true)
***
**6. Закрываем программу и через браузер переходим в веб-морду - [http://192.168.1.1](http://192.168.1.1). Чтобы пропускать трафик через созданный туннель, необходимо создать новый интерфейс, который будет слушать входящий трафик. Для этого переходим в раздел _Network > Interfaces > Add new interface..._ Выдумываем ему имя (например, zaborona_help), протокол в выпадающем окне выбираем _Unmanaged_. _Cover the following interface_ выбираем _Custom Interface: tun0_ и нажимаем _Submit_**
***
![](https://github.com/AlexUnder2010/Stuff/blob/master/55.png?raw=true)
***
**7.  Переходим в раздел _Network > Interfaces >_ находим наш _tun0 > Edit > Firewall Settings >_ выбираем _WAN_ > сохраняем нажатием _Save & Apply_.**
***
![](https://github.com/AlexUnder2010/Stuff/blob/master/66.png?raw=true)
***
**8.  Переходим в раздел _Network > Interfaces > WAN (eth1) > Edit > Advanced Settings >_ снимаем галку _Use DNS servers advertised by peer_ и добавляем внешние DNS, т.е. не от провайдера - _74.82.42.42, 77.88.8.8_. Не забываем нажать _Save & Apply_.**
***
![](https://github.com/AlexUnder2010/Stuff/blob/master/77.png?raw=true)
***
**9. В обязательном порядке перезагружаем роутер. Для этого переходим в _System > Reboot_ и нажимаем _Perform reboot._**
***
**10. Ждем полной перезагрузки и полной загрузки всех компонентов и списков адресаций (может уйти до 5 минут при слабой скорости интернет-соединения).**