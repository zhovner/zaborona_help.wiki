Пользователи часто сталкиваются с ошибкой:

`Fri Apr 02 22:29:01 2021 Unrecognized option or missing or extra parameter(s) in ovpn: ncp-ciphers`
`Fri Apr 02 22:29:01 2021 DEPRECATED OPTION: --cipher set to 'AES-128-CBC' but missing in --data-ciphers (AES-256-GCM:AES-128-GCM). Future OpenVPN version will ignore --cipher for cipher negotiations. Add 'AES-128-CBC' to --data-ciphers or change --cipher 'AES-128-CBC' to --data-ciphers-fallback 'AES-128-CBC' to silence this warning.`

**До версии OpenVPN 2.4.10 и ниже**, может потребоваться дополнительно указать параметры:
`setenv opt ncp-ciphers AES-128-GCM:AES-128-CBC:AES-256-GCM:AES-256-CBC`

**В версии OpenVPN 2.5.0 и выше**, опция ncp-ciphers переименована в data-ciphers и старый вариант может не работать. Вам нужно будет переименовать этот параметр вручную.
Примерно это будет выглядеть так:
`setenv opt data-ciphers AES-128-GCM:AES-128-CBC:AES-256-GCM:AES-256-CBC`