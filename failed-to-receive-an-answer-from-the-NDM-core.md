Ошибка:

`[E] openvpn-up: bin::ndmf: failed to receive an answer from the NDM core. `

`[E] OpenVPN0: WARNING: Failed running command (--up/--down): external program exited with error status: 1 `

`[E] OpenVPN0: Exiting due to fatal error `

`[E] ndm: Service: "OpenVPN0": unexpectedly stopped. `



Проблема:

OpenVPN клиент на роутерах Keenetic не может обработать больше, чем 1100 штук маршрутов, которые передает сервер.
Установка параметра max-routes 25000, не влияет на результат.



Решение (на момент 2022-04-08, прошивка KeeneticOS 3.7.4):

Удалить не нужные маршруты либо, по возможности, объединить несколько подсетей в одну сеть побольше, чтобы общее количество маршрутов было не более 1100.