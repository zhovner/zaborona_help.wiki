Скрипт автозагрузки маршрутов для RouterOS 7 для OpenVPN/Wireguard.<br>
Добавить код в System -> Scripts с именем zaboronahelp-route-update<br>
Так же укажите имя своего интерфейса, который используется для Zaborona, вместо шаблонного ovpn-out1.

```# ===== НАСТРОЙКИ =====
:local url "https://zaborona.help/mikrotik-add-ranges.txt"
:local srcFile "mikrotik-add-ranges.txt"
:local tmpFile "mikrotik-add-ranges.tmp"
:local iface "ovpn-out1"

:log info "ROUTE-UPDATE: start"

# ===== СКАЧИВАНИЕ =====
/tool fetch url=$url dst-path=$srcFile mode=https

:if ([:len [/file find name=$srcFile]] = 0) do={
    :log error "ROUTE-UPDATE: download failed"
    :error "Download failed"
}

# ===== ЧТЕНИЕ ФАЙЛА =====
:local content [/file get $srcFile contents]

# ===== ЗАМЕНА gateway =====
# заменяем ЛЮБОЙ gateway=XXXX на gateway=$iface
:local newContent ""
:local lines [:toarray $content]

:foreach line in=$lines do={
    :if ([:len $line] > 0) do={
        :set line [:replace $line "gateway=" ("gateway=" . $iface)]
        :set newContent ($newContent . $line . "\r\n")
    }
}

# ===== ЗАПИСЬ ВРЕМЕННОГО ФАЙЛА =====
/file remove [find name=$tmpFile]
/file add name=$tmpFile contents=$newContent

:log info "ROUTE-UPDATE: gateway replaced"

# ===== УДАЛЕНИЕ СТАРЫХ МАРШРУТОВ =====
/ip route remove [find gateway=$iface]

# ===== ИМПОРТ =====
/import file-name=$tmpFile

:log info "ROUTE-UPDATE: done"
```

Добавить задание в планировщик, если необходимо автоматическое обновление маршутов:
```/system scheduler
add name=zaboronahelp-route-update-job \
    start-time=03:00:00 \
    interval=7d \
    on-event="/system script run zaboronahelp-route-update"
```
Скрипт настроен на запуск раз в 7 дней в 3 часа ночи. Время запуска и периодичность запуска отредактируйте под себя, если необходимо. На сервере список маршрутов генерируется раз в неделю.

***

Загрузить список вручную:<br>
`/tool fetch url="https://zaborona.help/mikrotik-add-ranges.txt" dst-path=mikrotik-add-ranges.txt mode=https`

Проверить, что файл скачался:<br>
`/file print where name="mikrotik-add-ranges.txt"`

Импортировать маршруты:<br>
`/import file-name=mikrotik-add-ranges.txt`

Изменяем gateway у всех добавленных маршрутов:<br>
`/ip route set [find gateway=ovpn-out0-tmpl] gateway=<НУЖНЫЙ_ИНТЕРФЕЙС>`
<br>Обязательно укажите свой <НУЖНЫЙ_ИНТЕРФЕЙС> (например ovpn-out1), иначе маршруты работать не будут

***

Удалить маршруты (массово):<br>
`/ip route remove [find gateway=<НУЖНЫЙ_ИНТЕРФЕЙС>]`
<br>Обязательно укажите свой <НУЖНЫЙ_ИНТЕРФЕЙС> (например ovpn-out1), иначе маршруты удалены не будут

Удалить единичные маршруты (пример):<br>
`/ip route remove [find dst-address=10.10.0.0/24]`
<br>Вместо 10.10.0.0/24 нужно подставить адрес сети, который нужно удалить. Например, если не нужно, чтобы сайт открывался через Заборону.