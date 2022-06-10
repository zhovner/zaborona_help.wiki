**Автоматический запуск OpenVPN-подключения в Windows.**

**Вариант 1:**
После установки [OpenVPN](https://swupdate.openvpn.org/community/releases/openvpn-install-2.4.2-I601.exe) скопировать один из файлов:

Подключение к серверам Zaborona.help напрямую (у кого работает прямое подключение):

TCP: [zaborona-help.ovpn](https://zaborona.help/zaborona-help.ovpn)

UDP: [zaborona-help-UDP-no-encryption.ovpn](https://zaborona.help/openvpn-client-config/zaborona-help-UDP-no-encryption.ovpn)

Подключение к серверам Zaborona.help через Европу (у кого не работает прямое подключение):

TCP: [srv0.zaborona-help_maxroutes.ovpn](https://zaborona.help/openvpn-client-config/srv0.zaborona-help_maxroutes.ovpn)

UDP: [srv0.zaborona-help-UDP-no-encryption_maxroutes.ovpn](https://zaborona.help/openvpn-client-config/srv0.zaborona-help-UDP-no-encryption_maxroutes.ovpn)

В папку C:\Users\\_Ваш Пользователь_\OpenVPN\config либо C:\Program Files\OpenVPN\config.
Если делался "Импорт конфигурации", то данный пункт можно пропустить.

В "Пуск" -("Все программы") - "Автозагрузка" скопировать  отредактированный ярлык с Рабочего стола, добавив к пути объекта  **--connect zaborona-help.ovpn** (с пробелом перед двумя тире)

![](https://image.prntscr.com/image/b0df31f62a814452a32a3fadf7c03475.png)

![](https://image.prntscr.com/image/7b6cad208a434a0b816e0e25aacfb575.png)

В настройках OpenVPN СНИМИТЕ галочку "Запускать при старте Windows". Да-да, нужно именно снять её, иначе будет конфликт с автозапуском, который мы настроили в предыдущих пунктах.

Также поставьте в настройках галочку "Тихое подключение", чтобы при старте Windows не вылезало надоедливое окно.

![](https://image.prntscr.com/image/7813ec90cc334591a5f9ccad816ec745.png)

Если всё сделано правильно, то после перезагрузки системы подключение должно установиться автоматически.

***

Дополнительная инструкция, без использования GUI.

Для автоматического запуска соединения сразу после включения компьютера (без необходимости щелкать мышкой по значку в трее) необходимо:

- Файл конфигурации скопировать в папку : C:\Program Files\OpenVPN\config

- Запустить regedit.exe (Windows+R и ввести regedit.exe). В нем зайти в ветку: HKEY_CURRENT_USER\SOFTWARE\Microsoft\Windows\CurrentVersion\Run и в параметре OpenVPN-GUI сменить строку запуска:

а) для файла zaborona-help.ovpn

`"C:\Program Files\OpenVPN\bin\openvpn-gui.exe" --connect zaborona-help.ovpn --silent_connection 1`

б) для файла zaborona-help_maxroutes.ovpn

`"C:\Program Files\OpenVPN\bin\openvpn-gui.exe" --connect zaborona-help_maxroutes.ovpn --silent_connection 1`

в) для файла srv0.zaborona-help_maxroutes.ovpn

`"C:\Program Files\OpenVPN\bin\openvpn-gui.exe" --connect srv0.zaborona-help_maxroutes.ovpn --silent_connection 1`

г) для файла srv0.zaborona-help-UDP-no-encryption_maxroutes.ovpn

`"C:\Program Files\OpenVPN\bin\openvpn-gui.exe" --connect srv0.zaborona-help-UDP-no-encryption_maxroutes.ovpn --silent_connection 1`

***

**Вариант 2:**
В новых версиях OpenVPN, в папке профиля пользователя либо в папке, куда установлен OpenVPN, есть папка config-auto. Закидываете в нее нужный конфиг, в настройках программы ставите "Автозапуск" и при входе в систему, OpenVPN будет запускаться и подключаться к тому конфигу, который лежит в папке config-auto. Если конфигов несколько лежит, то насколько я понимаю по логике, он будет пытаться подключиться ко всем этим конфигам. Главное, чтобы не пересекались имена интерфейсов и самих интерфейсов в системе хватило для подключения