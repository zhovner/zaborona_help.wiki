**Автоматический запуск OpenVPN-подключения в Windows.**
После установки [OpenVPN](https://swupdate.openvpn.org/community/releases/openvpn-install-2.4.2-I601.exe) скопировать файл [zaborona-help.ovpn](https://zaborona.help/zaborona-help.ovpn) в папку C:\Users\\_Ваш Пользователь_\OpenVPN\config либо C:\Program Files\OpenVPN\config.
Если делался "Импорт конфигурации", то данный пункт можно пропустить.

В "Пуск" -("Все программы") - "Автозагрузка" скопировать  отредактированный ярлык с Рабочего стола, добавив к пути объекта  **--connect zaborona-help.ovpn** (с пробелом перед двумя тире)

![](https://image.prntscr.com/image/b0df31f62a814452a32a3fadf7c03475.png)

![](https://image.prntscr.com/image/7b6cad208a434a0b816e0e25aacfb575.png)

В настройках OpenVPN СНИМИТЕ галочку "Запускать при старте Windows". Да-да, нужно именно снять её, иначе будет конфликт с автозапуском, который мы настроили в предыдущих пунктах.

Также поставьте в настройках галочку "Тихое подключение", чтобы при старте Windows не вылезало надоедливое окно.

![](https://image.prntscr.com/image/7813ec90cc334591a5f9ccad816ec745.png)

Если всё сделано правильно, то после перезагрузки системы подключение должно установиться автоматически.
