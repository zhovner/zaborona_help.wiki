Скрипт автозагрузки маршрутов для RouterOS 7 для OpenVPN/Wireguard.<br>
Добавить код в System -> Scripts с именем zaboronahelp-route-update<br>
Так же укажите имя своего интерфейса, который используется для Zaborona, вместо шаблонного ovpn-out1.

```# ===== НАСТРОЙКИ =====
:local url "https://zaborona.help/mikrotik-add-ranges.txt"
:local fileName "mikrotik-add-ranges.txt"
:local iface "ovpn-out1"

:log info "ROUTE-UPDATE: start"

# ===== СКАЧИВАНИЕ ФАЙЛА =====
/tool fetch url=$url dst-path=$fileName mode=https

:if ([:len [/file find name=$fileName]] = 0) do={
    :log error "ROUTE-UPDATE: file download failed"
    :error "Download failed"
}

:log info "ROUTE-UPDATE: file downloaded"

# ===== УДАЛЕНИЕ СТАРЫХ МАРШРУТОВ =====
:local routesToDelete [/ip route find gateway=$iface]

:foreach r in=$routesToDelete do={
    /ip route remove $r
}

:log info ("ROUTE-UPDATE: removed " . [:len $routesToDelete] . " old routes")

# ===== ИМПОРТ НОВЫХ МАРШРУТОВ =====
/import file-name=$fileName

:log info "ROUTE-UPDATE: new routes imported"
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

***

Удалить маршруты вручную массово.<br>
Загрузить список вручную:<br>
`/tool fetch url="https://zaborona.help/mikrotik-del-ranges.txt" dst-path=mikrotik-add-ranges.txt mode=https`

Проверить, что файл скачался:<br>
`/file print where name="mikrotik-del-ranges.txt"`

Удалить маршруты (массово):<br>
`/import file-name=mikrotik-del-ranges.txt`