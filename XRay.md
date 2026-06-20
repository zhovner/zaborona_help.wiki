Сервер:  
`xrproxy0.zaborona.help`  
`xrproxy0.zaboronahelp.ovh`  
`xrproxy0.zaboronahelp.pp.ua`  

Доменные имена и их зеркала направлены на несколько серверов. Рекомендуется использовать домен вместо IP-адреса, так как адреса серверов регулярно изменяются.

Порт — `443`  
Протокол — `VLESS Reality`  
Поток — `xtls-rprx-vision`  
ID — `1d924fbb-2b18-4701-99ad-af36f87c2a09`  
Шифрование — `none`  
Транспорт — `tcp`  
Тип заголовка — `none`  
TLS — `reality`  
SNI — `www.google.com`  
Открытый ключ — `-rYE7gtxreoDkCOMgFDeN3NLKmYxbpmiWLMo9A0j91A`  
ShortID — `224a4f954eb5b815`  

URL для быстрого подключения — `vless://1d924fbb-2b18-4701-99ad-af36f87c2a09@xrproxy0.zaborona.help:443?security=reality&type=tcp&flow=xtls-rprx-vision&pbk=-rYE7gtxreoDkCOMgFDeN3NLKmYxbpmiWLMo9A0j91A&sid=224a4f954eb5b815&sni=www.google.com#zaborona.help_XRay_Proxy`  

Копируете строку и в приложении XRay (например V2RayNG) выбираете пункт "Импортировать URL из буфера обмена".  

XRay пропускает запросы только к IP-адресам и доменам перечисленным в этом [списке](https://zaborona.help/ips.txt). Поэтому его не получится использовать для доступа к любым ресурсам в интернете.

Работает, как на компьютерах, так и на смартфонах.

Если вы хотите настроить исключения, вам нужно самостоятельно выбрать приложения, которые не должны взаимодействовать с XRay в настройках вашего конкретного приложения.