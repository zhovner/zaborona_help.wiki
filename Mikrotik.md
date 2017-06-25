# ⚠️ Описанный в этой инструкции метод работает некорректно ⚠️

В прошивке Mikrotik проблемы с работой openvpn клиента. Необходимо обращаться к разработчикам mikrotik и решать с ними эту проблему. Ломать настройки сервера zaborona, чтобы исправить проблемы в прошивке mikrotik мы не будем. 

Намного правильнее исправить проблему в прошивке. Это поможет всем кто в будущем столкнется с похожими проблемами. Для этого необходимо составить bug report в mikrotik и приложить наш клиентский конфиг.  
 

### Суть проблемы
потратил кучу времени, поднял серверную сторону, перебрал всё что можно. цель выяснить ПОЧЕМУ НЕ РАБОТАЕТ НА МИКРОТИК
```
vpn: initializing...
vpn: connecting...
vpn: using encoding - AES-128-CBC/SHA1
vpn: terminating... - no ip address provided
vpn: initializing...
```
выяснил: причина в большом количестве строк push "route , оставляя десяток строк всё работает.

Выход из ситуации: 
уважаемому автору проекта, сделать еще один ключ скажем public2 и файл в client-config-dir public2 сделать даже пустым, эти маршруты микротик не может использовать для себя и теперь этот большой файл еще и не дает поднять интерфейс.
ждем изменений.


***
По отзывам пользователей ошибку исправили в прошивке **6.40rc24**.
***


Завантажуємо сертифікати на Mikrotik та імпортуємо їх:

     /certificate import file-name=ca.crt
     /certificate import file-name=zaborona-help.crt
     /certificate import file-name=zaborona-help.key 

Створюємо інтерфейс для клієнта OpenVPN zaborona згідно із налаштуваннями vpn.zaborona.help 

     /interface ovpn-client add name="zaborona" connect-to=vpn.zaborona.help port=1194 add-default-route=no disabled=no certificate=zaborona-help.crt_0 user="none" password="none" cipher=aes128

Перевіряємо інтерфейс:

     /interface ovpn-client monitor zaborona once

Результат повинен бути схожим на

        status: connected
        uptime: 5m26s
      encoding: AES-128-CBC/SHA1
           mtu: 1500

Якщо провайдер блокує відповіді сторонніх DNS (як от Google DNS чи OpenDNS) на заблоковані сайти, то додатково слід прописати маршрути до DNS через VPN:
     /ip route add dst-address=8.8.8.8/32 gateway=zaborona
     /ip route add dst-address=8.8.4.4/32 gateway=zaborona

Увага: з поки незрозумілих причин, клієнт OpenVPN на Mikrotik встановлює з’єднання не з першої спроби, у логах:

     10:25:04 ovpn,info zaborona: initializing...
     10:25:04 ovpn,info zaborona: connecting...
     10:25:06 ovpn,info zaborona: using encoding - AES-128-CBC/SHA1
     10:25:06 ovpn,info zaborona: terminating... - no ip address provided
     10:25:07 ovpn,info zaborona: initializing...
     10:25:07 ovpn,info zaborona: connecting...
     10:25:09 ovpn,info zaborona: using encoding - AES-128-CBC/SHA1
     10:25:09 ovpn,info zaborona: terminating... - no ip address provided
     10:25:09 ovpn,info zaborona: initializing...
     10:25:09 ovpn,info zaborona: connecting...
     10:25:12 ovpn,info zaborona: using encoding - AES-128-CBC/SHA1
     10:25:12 ovpn,info zaborona: terminating... - no ip address provided

Через деякий час (до 20-30 хвилин!!!) з’єднання відбувається:

    10:25:15 ovpn,info zaborona: initializing...
    10:25:15 ovpn,info zaborona: connecting...
    10:25:18 ovpn,info zaborona: using encoding - AES-128-CBC/SHA1
    10:25:19 ovpn,info zaborona: connected

Не забуваємо налаштувати NAT додавши правило "маскарадінгу"

     /ip firewall nat add chain=srcnat action=masquerade out-interface=zaborona

 Слід зауважити, якщо усі запити до DNS працюють через VPN, до встановлення з’єднання відповідей не буде!