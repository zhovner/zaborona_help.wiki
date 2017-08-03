UPDATE 3.08.2017

```
Author: SolarW 

Добавление лишнего шлюза по умолчанию пофикшено в 6.41rc7.
*) ovpn-client - fixed incorrect netmask usage for pushed routes;
Вроде не оно но по факту исправлено.
Кстати инструкция для микротика упрощается до:
/tool fetch url="https://zaborona.help/ca.crt" mode=https
/tool fetch url="https://zaborona.help/zabor..." mode=https
/tool fetch url="https://zaborona.help/zabor..." mode=https
/certificate import file-name=ca.crt
/certificate import file-name=zaborona-help.crt
/certificate import file-name=zaborona-help.key 
/interface ovpn-client add name="zaborona" connect-to=vpn.zaborona.help port=1194 add-default-route=no disabled=no certificate=zaborona-help.crt_0 user="none" password="none" cipher=aes128
/ip firewall nat add chain=srcnat action=masquerade out-interface=zaborona```
```
Перед прошивкой этой RC стоит обратить внимание на новую реализацию моста с поддержкой hw-offload и обязательно сделать бэкап конфигурации, в противном случае при откате на 6.40 нужно будет заново настраивать интерфейс master-port.

> **Important note!!! Backup before upgrade!**
> **RouterOS (v6.40rc36-rc40 and) v6.41rc1+ contains new bridge implementation that supports hardware offloading (hw-offload).**
> **This update will convert all interface "master-port" configuration into new bridge configuration, and eliminate "master-port" option as such.**
> **Bridge will handle all Layer2 forwarding and the use of switch-chip (hw-offload) will be automatically turned on based on appropriate conditions.**
> **The rest of RouterOS Switch specific configuration remains untouched in usual menus for now.**
> **Please, note that downgrading to previous RouterOS versions will not restore "master-port" configuration, so use backups to restore configuration on downgrade.**

Предпочтительнее дождаться финальной 6.41.

***
По отзывам пользователей проблемы с OpenVPN были справлены в прошивке **v6.40**.  
Прежде чем сообщить о проблеме, убедитесь, что используете актуальную прошивку.  

```
What's new in v6.40 (2017-Jul-21 08:45
*) ovpn - added support for "push-continuation";
*) ovpn - added support for topology subnet for IP mode;
*) ovpn - fixed duplicate default gateway presence when receiving extra routes;
*) ovpn - improved performance when receiving too many options;
*) quickset - fixed incorrect VPN address value on arm and tilera;
```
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

Не забуваємо налаштувати NAT додавши правило "маскарадінгу"

     /ip firewall nat add chain=srcnat action=masquerade out-interface=zaborona

 Слід зауважити, якщо усі запити до DNS працюють через VPN, до встановлення з’єднання відповідей не буде!

***
Если после подключения добавляются маршруты по умолчанию (0.0.0.0/0), то вот скрипт для автоматического удаления этих маршрутов:

     :if ([:len [/ip route find dst-address=0.0.0.0/0 gateway~"192.168."]] > 0) do={
     /ip route remove [/ip route find dst-address=0.0.0.0/0 gateway~"192.168."]
     :log info ("Route 0.0.0.0 ovpn deleted");
     }

Добавьте его в Scheduler с периодичностью запуска 10 сек.

