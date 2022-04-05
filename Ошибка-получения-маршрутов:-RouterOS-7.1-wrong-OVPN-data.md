Помилка отримання маршрутів: RouterOS 7.1 и 7.1.2 (Stable) wrong OVPN data.

Тестовий варіант без отримання маршрутів:

Сервер: `vpn.zaborona.help` або `srv0.vpn.zaboronahelp.pp.ua`

Порт: 1198

Протокол: tcp

Шифрування: cipher AES-128-CBC

Маршрути потрібно прописувати вручну або через скрипт: 
[Приклад скрипту від користувача @RomioDiver, який адаптував скрипт під Заборону](https://github.com/zhovner/zaborona_help/issues/205#issuecomment-992999750) (Оригинал скрипту взято тут: [Скрипт для Mikrotik ( uablacklist.net )](https://gist.github.com/uablacklist/b0e73deb75f2a1c43f035c59e5401e8c))
<br><br><br>
Варіант з отриманням маршрутів по UDP:

Сервер: `vpn.zaborona.help` або `srv0.vpn.zaboronahelp.pp.ua`

Порт: 1198

Протокол: udp

Шифрування: cipher none