Ошибка получения маршрутов: RouterOS 7.1 и 7.1.2 (Stable) wrong OVPN data.

Тестовый вариант, но пока без пуша маршрутов

Сервер: `vpn.zaborona.help` либо `srv0.vpn.zaboronahelp.pp.ua`

Порт: 1198

Протокол: tcp

Шифрование: cipher AES-128-CBC

Маршруты нужно прописывать вручную либо через скрипт: 
[Пример скрипта от пользователя @RomioDiver, который адаптировал скрипт под Заборону](https://github.com/zhovner/zaborona_help/issues/205#issuecomment-992999750) (Оригинал скрипта взят здесь: [Скрипт для Mikrotik ( uablacklist.net )](https://gist.github.com/uablacklist/b0e73deb75f2a1c43f035c59e5401e8c))
<br><br><br>
А так же можно попробовать (пуш маршрутов включен):

Сервер: `vpn.zaborona.help` либо `srv0.vpn.zaboronahelp.pp.ua`

Порт: 1198

Протокол: udp

Шифрование: cipher none