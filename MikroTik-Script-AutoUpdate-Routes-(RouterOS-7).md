Скрипт автозагрузки маршрутов для OpenVPN без замены gateway.<br>
Скрипт будет находиться в разделе System -> Scripts с именем zaborona-route-autoupdate<br>
Чтобы файл с маршрутами сработал без правок, интерфейс для Забороны должен называться: zaborona ( [если вы настраивали по нашей инструкции](https://github.com/zhovner/zaborona_help/wiki/Mikrotik) )

```
/system script
add name=zaborona-route-autoupdate \
policy=ftp,read,write,policy,test source={

    :local url "https://zabotona.help/mikrotik-add-ranges.txt" \
    :local fileName "mikrotik-add-ranges.txt" \
    :local tag "zaborona-autoupdate" \
 \
    :log info ("[ZABORONA] Start routes autoupdate") \
 \
    # --- скачать файл --- \
    :log info ("[ZABORONA] Downloading routes file") \
    /tool fetch url=$url dst-path=$fileName mode=https \
 \
    :delay 5
 \
    :if ([:len [/file find name=$fileName]] = 0) do={ \
        :log error ("[ZABORONA] File not downloaded, abort") \
        :error "Download failed" \
    } \
 \
    # --- удалить старые маршруты --- \
    :local oldCount [:len [/ip route find comment=$tag]] \
    :log info ("[ZABORONA] Removing old routes: $oldCount") \
    /ip route remove [find comment=$tag] \
 \
    # --- импорт новых маршрутов --- \
    :log info ("[ZABORONA] Importing new routes") \
    /import $fileName \
 \
    :delay 5 \
 \
    # --- проверить результат --- \
    :local newCount [:len [/ip route find comment=$tag]] \
    :log info ("[ZABORONA] Routes after import: $newCount") \
 \
    # --- удалить файл --- \
    /file remove [find name=$fileName] \
    :log info ("[ZABORONA] Routes file removed") \
 \
    :log info ("[ZABORONA] Routes autoupdate finished") \
}
```

Добавить задание в планировщик, если необходимо автоматическое обновление маршутов:
```/system scheduler
add name=zaborona-route-autoupdate-job \
    start-time=03:00:00 \
    interval=7d \
    on-event="/system script run zaborona-route-autoupdate" \
```
Скрипт настроен на запуск раз в 7 дней в 3 часа ночи. Время запуска и периодичность запуска отредактируйте под себя, если необходимо. На сервере список маршрутов генерируется раз в неделю.

***

Чтобы файл с маршрутами сработал без правок, интерфейс для Забороны должен называться: zaborona ( [если вы настраивали по нашей инструкции](https://github.com/zhovner/zaborona_help/wiki/Mikrotik) ). Если у вас интерфейс называется по-другому, тогда вам нужно вручную (либо через скрипт) заменить в файле интерфейс с _gateway=zaborona_ на _gateway=ВАШ_ИНТЕРФЕЙС_ <br>

**Загрузить список вручную:**<br>
`/tool fetch url="https://zaborona.help/mikrotik-add-ranges.txt" dst-path=mikrotik-add-ranges.txt mode=https`

_Пример результата выполнения команды:_
```
[admin@MikroTik] > /tool fetch url="https://zaborona.help/mikrotik-add-ranges.txt" dst-path=mikrotik-add-ranges.txt mode=https
      status: finished
  downloaded: 1015KiB 
    duration: 1s     
```

**Проверить, что файл скачался:**<br>
`/file print where name="mikrotik-add-ranges.txt"`

_Пример результата выполнения команды:_
```
[admin@MikroTik] > /file print where name="mikrotik-add-ranges.txt"
Columns: NAME, TYPE, SIZE, LAST-MODIFIED
# NAME                     TYPE       SIZE       LAST-MODIFIED      
0 mikrotik-add-ranges.txt  .txt file  1015.3KiB  2025-12-18 01:34:48
```

**Импортировать маршруты:**<br>
`/import file-name=mikrotik-add-ranges.txt`

_Пример результата выполнения команды:_
```
[admin@MikroTik] > /import file-name=mikrotik-add-ranges.txt                                                                  
Script file loaded and executed successfully
```

**Проверить список маршрутов, которые применились:**<br>
`/ip route print where comment=zaborona-autoupdate`
<br>**либо узнать общее количество, без вывода списка маршрутов:**<br>
`:put [:len [/ip route find comment=zaborona-autoupdate]]`

_Пример результата выполнения команды:_
```
[admin@MikroTik] > /ip route print where comment=zaborona-autoupdate
Flags: D - dynamic; X - disabled, I - inactive, A - active; c - connect, s - static, r - rip, b - bgp, o - ospf, i - is-is, d - dhcp, v - vpn, m - modem, y - bgp-mpls-vpn>
H - hw-offloaded; + - ecmp 
 #       DST-ADDRESS        GATEWAY            ROUTING-TABLE                                                                                                        DISTAN>
 0  As   ;;; zaborona-autoupdate
         2.56.24.0/22       zaborona           main                                                                                                                       >
 1  As   ;;; zaborona-autoupdate
         2.56.88.0/22       zaborona           main                                                                                                                       >
 2  As   ;;; zaborona-autoupdate
         2.56.180.0/22      zaborona           main                                                                                                                       >
 3  As   ;;; zaborona-autoupdate
         2.57.0.0/24        zaborona           main                                                                                                                       >
 4  As   ;;; zaborona-autoupdate
         2.57.36.0/22       zaborona           main                                                                                                                       >
```

_Пример результата выполнения команды:_
```
[admin@MikroTik] > :put [:len [/ip route find comment=zaborona-autoupdate]]
8369
```

***

**Удалить маршруты (массово):**<br>
`/ip route remove [find comment=zaborona-autoupdate]`

***

**Удалить единичные маршруты (пример):**<br>
`/ip route remove [find dst-address=10.10.0.0/24]`
<br>Вместо 10.10.0.0/24 нужно подставить адрес сети, который нужно удалить. Например, если не нужно, чтобы сайт открывался через Заборону.

***
Скрипт автозагрузки маршрутов для OpenVPN/Wireguard **с заменой gateway** (для тех, кто понимает, для чего это нужно).<br>
Чтобы указать свой gateway на который нужно заменить перед импортом, укажите его в переменной:<br>:local iface **"ovpn-out1"**<br>
Добавить код в System -> Scripts с именем zaborona-route-autoupdate-and-rename<br>

```
/system script
add name=zaborona-route-autoupdate \
policy=ftp,read,write,policy,test source={
# ===== НАСТРОЙКИ ===== \
:local url "https://zaborona.help/mikrotik-add-ranges.txt" \
:local srcFile "mikrotik-add-ranges.txt" \
:local tmpFile "mikrotik-add-ranges.tmp" \
:local iface "ovpn-out1" \
 \
:log info "ROUTE-UPDATE: start" \
 \
# ===== СКАЧИВАНИЕ ===== \
/tool fetch url=$url dst-path=$srcFile mode=https \
 \
:if ([:len [/file find name=$srcFile]] = 0) do={ \
    :log error "ROUTE-UPDATE: download failed" \
    :error "Download failed" \
} \
 \
# ===== ЧТЕНИЕ ФАЙЛА ===== \
:local content [/file get $srcFile contents] \
 \
# ===== ЗАМЕНА gateway ===== \
# заменяем ЛЮБОЙ gateway=XXXX на gateway=$iface \
:local newContent "" \
:local lines [:toarray $content] \
 \
:foreach line in=$lines do={ \
    :if ([:len $line] > 0) do={ \
        :set line [:replace $line "gateway=" ("gateway=" . $iface)] \
        :set newContent ($newContent . $line . "\r\n") \
    } \
} \
 \
# ===== ЗАПИСЬ ВРЕМЕННОГО ФАЙЛА ===== \
/file remove [find name=$tmpFile] \
/file add name=$tmpFile contents=$newContent \
 \
:log info "ROUTE-UPDATE: gateway replaced" \
 \
# ===== УДАЛЕНИЕ СТАРЫХ МАРШРУТОВ ===== \
/ip route remove [find gateway=$iface] \
 \
# ===== ИМПОРТ ===== \
/import file-name=$tmpFile \
 \
:log info "ROUTE-UPDATE: done" \
}
```

Добавить задание в планировщик, если необходимо автоматическое обновление маршутов:
```
/system scheduler
add name=zaborona-autoupdate-update-job \
    start-time=03:00:00 \
    interval=7d \
    on-event="/system script run zaborona-route-autoupdate-and-rename"
```
Скрипт настроен на запуск раз в 7 дней в 3 часа ночи. Время запуска и периодичность запуска отредактируйте под себя, если необходимо. На сервере список маршрутов генерируется раз в неделю.