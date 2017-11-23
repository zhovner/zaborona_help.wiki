## Настройка доступа через файл автоматических настроек proxy.pac
### Первым делом нужно убедиться что провайдер не блокирует dns resolve заблокированных сайтов

Например в windows проверяем вводя команду **nslookup yandex.ru 8.8.8.8**.

В моём городе во всех местах, где я проверял, ip адреса от google public dns возвращались нормальные, не подменённые.

Пример **успешного** определения ip адреса заблокированного ресурса
![DNS resolve OK](https://i.imgur.com/CAOC2uB.png)

Пример **не успешного** определения ip адреса заблокированного ресурса
![DNS resolve ERROR](https://i.imgur.com/MrM9Osf.png)

### Если ресурсы успешно показывают свой ip адрес, то тогда устанавливаем например google public dns на постоянной основе.

Например в windows 10 это делается так:

![1](https://i.imgur.com/INnxxFg.png)
![2](https://i.imgur.com/NhOxrFG.png)
![3](https://i.imgur.com/yqozYhd.png)

### Устанавливаем файл автоматических настроек proxy.pac

В windows 10:

Нажимаем **Win + R** и вводим туда **inetcpl.cpl**

![1](https://i.imgur.com/ebts2hC.png)
![2](https://i.imgur.com/thZF29W.png)

На всякий случай в командной строке выполняем **ipconfig /flushdns**

![ipconfig](https://i.imgur.com/Ovrh0eA.png)