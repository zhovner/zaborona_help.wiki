## Решение

Если вы столкнулись с тем что обход заблокированных сайтов не работает в Chrome, но при этом они нормально работают в firefox или пингуются через другие программы, то скорее всего вам поможет отключение `Async DNS Resolver`.

1. Открываем Chrome
2. Вбиваем в адресную строку `chrome://flags`
3. В поиск вводим `dns`
4. Отключаем `Async DNS Resolver`

![photo_2020-02-07_10-55-38](https://user-images.githubusercontent.com/28621349/74015211-decc2980-4998-11ea-8f4d-f20cee247c06.jpg)

## Почему это произошло

> With the recent change by Google, it will often use Google’s DNS and not respect any other on-device DNS service which is running. This impacts not only DNS-Based Ad Blockers but also anybody using a VPN, as any DNS requests will leak. It presents a privacy concern to many, not just a nuisance to those who don’t want to see advertisements.

Источник: [xda-developers.com](https://www.xda-developers.com/fix-dns-ad-blocker-chrome/)