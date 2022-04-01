Произведена оптимизация маршрутов с целью улучшения качества предоставления доступа к заблокированным сайтам в Украине. Сайты разделены на две категории.

0. Подключение к серверам Zaborona.help напрямую (у кого работает прямое подключение):
1. Если нужны только соцсети и больше ничего, используйте обычный файл конфигурации, который находится по адресу: [zaborona-help.ovpn](https://zaborona.help/zaborona-help.ovpn) (его так же можно найти на страницах сайта https://zaborona.help)
2. Если нужны соцсети, WebMoney и доступ к другим сайтам, используйте файл конфигурации, который находится по адресу: [zaborona-help_maxroutes.ovpn](https://zaborona.help/openvpn-client-config/zaborona-help_maxroutes.ovpn) (его так же можно найти на страницах сайта https://zaborona.help).

Подключение к серверам Zaborona.help через Европу (у кого не работает прямое подключение):
1. TCP: [srv0.zaborona-help_maxroutes.ovpn](https://zaborona.help/openvpn-client-config/srv0.zaborona-help_maxroutes.ovpn)
2. UDP: [srv0.zaborona-help-UDP-no-encryption_maxroutes.ovpn](https://zaborona.help/openvpn-client-config/srv0.zaborona-help-UDP-no-encryption_maxroutes.ovpn)

_Можно заменить номер порта с 1194 на 1196 без переустановки файла конфигурации для OpenVPN._

Заметка для Windows: У Вас должна быть версия **OpenVPN-клиента не ниже 2.4.3**. Иначе ничего не заработает. Ссылки на актуальную версию можно найти по адресу: https://zaborona.help/windows.html)

Обратите так же внимание на то что, нужен именно **OpenVPN Community Клиент**. Если у Вас есть **OpenVPN Connect клиент**, то он может отказаться работать на нестандартных портах.