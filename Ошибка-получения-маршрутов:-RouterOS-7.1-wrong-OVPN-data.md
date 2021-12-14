Ошибка получения маршрутов: RouterOS 7.1 wrong OVPN data.

Тестовый вариант, но пока без пуша маршрутов

Сервер: vpn.zaborona.help

Порт: 1198

Протокол: tcp

Шифрование: cipher AES-256-CBC

Маршруты нужно ручками прописывать либо через скрипт добавить: 
[Пример скрипта от пользователя @RomioDiver, который адаптировал скрипт под Микротик](https://github.com/zhovner/zaborona_help/issues/205#issuecomment-992999750) (Оригинал скрипта взять здесь: [Скрипт для Mikrotik ( uablacklist.net )](https://gist.github.com/uablacklist/b0e73deb75f2a1c43f035c59e5401e8c))
<br><br><br>
А так же можно попробовать (пуш маршрутов включен):

Сервер: vpn.zaborona.help

Порт: 1198

Протокол: upd

Шифрование: cipher none