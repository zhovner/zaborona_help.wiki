Если у вас возникают ошибки при установке ipv6 адресов, это означает проблемы с конфигурацией сети в операционной системе. Рекомендуется для начала попытаться исправить эти проблемы. 

Ошибки в журнале подключений OpenVPN при проблемах с протоколом IPv6:
```
C:\Windows\system32\netsh.exe interface ipv6 set address interface=6 2a00:1838:32:280::11bd store=active
ERROR: netsh command failed: returned error code 1
```

### Профиль настройки VPN без IPv6
Если решить проблему не удалось, можно попробовать профиль конфигурации с отключенным IPv6:
https://zaborona.help/zaborona-help-noipv6.ovpn

Импортируйте его так же как в инструкциях на главной странице http://zaborona.help