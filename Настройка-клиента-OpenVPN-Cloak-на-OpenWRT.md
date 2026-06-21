Настройка клиента Cloak на OpenWRT  
Рекомендуется роутер минимум с 128 МБ RAM и памятью более 16 Мб.  

На примере OpenWRT 22.03.5  
Необходимо скачать с [Github ](https://github.com/cbeuw/Cloak/releases/tag/v2.7.0)файл клиента для архитектуры вашего роутера.

Определяем архитектуру:  
`cat /sys/devices/system/cpu/modalias | grep -r -E -o ".{0,4}type.{0,6}"`  

На выходе получаем ответ похожего вида (В моём случае TP-Link Archer C6U):  
`cpu:type:mips:`  

Далее ищем пакет для архитектуры MIPS - [Release v2.7.0 · cbeuw/Cloak (github.com)](https://github.com/cbeuw/Cloak/releases/tag/v2.7.0).  
Так как в репозитории Github есть версии для Mips и mipsle рекомендую сверится с [OpenWRT Table of Hardware Wiki](https://openwrt.org/toh/hwdata/start) для вашего устройства.  

Для TP-Link Archer C6U - архитектура mipsle (он же mipsel)  
<img width="329" height="298" alt="TP-Link Archer C6U" src="https://github.com/user-attachments/assets/148a187a-bd46-47b5-8108-f665f29f2e8b" />


Скачиваем по ссылке на роутер при помощи wget:
```
cd /tmp  
wget https://github.com/cbeuw/Cloak/releases/download/v2.7.0/ck-client-linux-mipsle_softfloat-v2.7.0 -O ck-client
```  

В моём случае подошла версия mipsle-softfloat, если на более позднем этапе установки выдаст ошибку "line 1: syntax error: unexpected "(" , то сверьтесь ещё раз с [OpenWRT wiki](https://openwrt.org/toh/hwdata/start) и попробуйте версию mipsle.

Разрешаем запуск исполняемого файла:  
`chmod +x /tmp/ck-client`  

Проверяем работу программы:
`./ck-client --help`  

Если выдаёт справку по командам то движемся дальше, если выдаёт ошибку "line 1: syntax error: unexpected "(" то возвращаемся к началу п.4.

Далее перенесём файл ck-client в /usr/bin (ПЗУ) (Файл займет около 9Мб):  
`mv /tmp/ck-client /usr/bin/ck-client`  

Далее подготавливаем конфигурацию клиента.

Создадим папку конфигурации:  
`mkdir /etc/config/cloak`  

И сам файл /etc/config/cloak/ckclient.json:
```
{
"Transport": "direct",
"ProxyMethod": "openvpn",
"EncryptionMethod": "aes-gcm",
"UID": "w2S8IMf/T4/TAC7MJZQlWw==",
"PublicKey": "dnc7/Tbif51pXZ6EcWwc2367rHAbzVOzlzJ4qyS1uC4=",
"ServerName": "dl.google.com",
"NumConn": 4,
"BrowserSig": "chrome",
"StreamTimeout": 300
}
```

в примере:  
"UID" из "BypassUID" сервера - w2S8IMf/T4/TAC7MJZQlWw==  
"PublicKey" - dnc7/Tbif51pXZ6EcWwc2367rHAbzVOzlzJ4qyS1uC4=  

Сохраняем.

Далее создаём службу автозапуска Cloak:  
/etc/init.d/cloak:  
```
#!/bin/sh /etc/rc.common
USE_PROCD=1
#starts after network starts
START=89 #Number in rc.d queue, before S90OpenVPN
#stops before networking stops
STOP=90
PROG=/usr/bin/ck-client
#Enter your OpenVPN Server IP or Hostname
HOST="0.0.0.0"
#The default Port
PORT="1288"
CONFIG="/etc/config/cloak/ckclient.json"
start_service() {
procd_open_instance
procd_set_param user root
#For OpenVPN UDP
procd_set_param command "$PROG" -s "$HOST" -l "$PORT" -u -c "$CONFIG"
#For OpenVPN TCP (Uncomment and comment OpenVPN UDP)
#procd_set_param command "$PROG" -s "$HOST" -l "$PORT" -c "$CONFIG"
procd_set_param stdout 1
procd_set_param stderr 1
procd_set_param respawn ${respawn_threshold:-3600} ${respawn_timeout:-5} ${respawn_retry:-5}
procd_close_instance
echo "Cloak is working!"
}
stop_service() {
service_stop $PROG
echo "Cloak has stopped!"
}
reload_service() {
stop
sleep 5s
echo "Cloak restarted!"
start
}
```

Вносим в HOST IP адрес вашего OpenVPN сервера.
PORT меняем по желанию, по умолчанию 1288 (это локальный порт роутера 127.0.0.1 к которому будет подключаться клиент OpenVPN).
В зависимости от настроек вашего сервера рас/закомментируем строки OpenVPN UDP и TCP.

Делаем файл исполняемым:
`chmod +x /etc/init.d/cloak`  

Делаем автозапуск:
`ln -s /etc/init.d/cloak /etc/rc.d/S89Cloak`  

Запускаем:
`/etc/init.d/cloak start`

Далее переходим к настройке клиента OpenVPN.