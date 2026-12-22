# Публикация сайта

## Данные GitHub Pages

| Параметр | Значение |
|---|---|
| Адрес сайта | `https://aaxees8.github.io/static-site-homework/` |
| Репозиторий | [`AaXeEs8/static-site-homework`](https://github.com/AaXeEs8/static-site-homework) |
| IP-адрес сайта (`nslookup aaxees8.github.io`) | IPv4: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`; IPv6: `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153` |
| HTTPS | Работает; GitHub Pages требует HTTPS для домена `aaxees8.github.io`; сайт отвечает `HTTP 200` |
| Кем выдан SSL-сертификат | Let’s Encrypt (`CN=YR2`, для `*.github.io`); проверено 22.12.2026 |

## Как работают DNS и HTTPS

DNS сопоставляет доменное имя сайта с IP-адресами серверов GitHub Pages.
Команда `nslookup aaxees8.github.io` показывает DNS-ответ. HTTPS шифрует
соединение между браузером и сайтом; браузер проверяет TLS-сертификат, чтобы
подтвердить подлинность сервера. GitHub Pages автоматически предоставляет
сертификат Let’s Encrypt для `*.github.io`.

## Публикация

Сайт опубликован из ветки `main` и папки `/ (root)` через **Settings → Pages**.
Настройка **Enforce HTTPS** включена GitHub для домена `aaxees8.github.io`.
