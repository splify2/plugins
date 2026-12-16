# Плагины Steer

Официальный каталог плагинов Steer для OpenWrt. Пакет `steer-core` уже содержит менеджер плагинов, адрес каталога и ключи проверки подписей.

[Чат в Telegram](https://t.me/ssplify) · [GitHub Issues](https://github.com/splify2/plugins/issues) · [CloudTips](https://pay.cloudtips.ru/p/fb925110) · [Криптовалюта](#поддержать-проект)

## Быстрый старт

На роутере со [Steer](https://github.com/splify2/steer) выполните `steer plugin list`. Если в списке нет `vless`, установите его по ID и проверьте файлы.

```sh
steer plugin install vless
steer plugin status vless
```

В [конфигурации Steer](https://github.com/splify2/steer/blob/main/docs/spec-v2.md) для этого выхода укажите `kind: tunnel` и `protocol: vless`. [Как добавить узлы VLESS](https://github.com/splify2/steer/blob/main/docs/vless.md).

## Поддержка

Вопросы задавайте в [Telegram](https://t.me/ssplify). В [issue](https://github.com/splify2/plugins/issues) укажите ID и версию плагина, архитектуру роутера и вывод `steer version --json`. Приложите команду и текст ошибки без ключей и ссылок подписок.

## Поддержать проект

[CloudTips](https://pay.cloudtips.ru/p/fb925110)

<details>
<summary>Донаты в криптовалюте</summary>

**Bitcoin (BTC)**

`bc1q0d2j8zgrfnr33j83y9hza3mk0py8xtpzg5wxxv`

<img src="docs/img/donate-btc.png" width="144" alt="QR для Bitcoin (BTC)">

**TON и USDT в сети TON**

`UQA_zsyjS1uVC4r0aGfCiY6skZvMsqeeUb7K425eq42KYVai`

<img src="docs/img/donate-ton.png" width="144" alt="QR для TON и USDT в сети TON">

В кошельке выберите Toncoin (TON) или USDT. Отправляйте USDT только в сети TON. Ethereum и Tron для этого адреса не подходят.

**Только ETH в сети Ethereum**

`0xD6dc71Eba770A4527a94FBa9D369cf6f2B2CFB15`

<img src="docs/img/donate-eth.png" width="144" alt="QR для ETH в сети Ethereum">

</details>

## Что есть в индексе

| ID | Назначение |
|---|---|
| `awg` | WireGuard и AmneziaWG |
| `hysteria2` | Hysteria 2 |
| `net1` | Общая библиотека протоколов |
| `obfs` | WireGuard поверх TCP для выхода `interface` |
| `proxy` | Trojan, Shadowsocks, SOCKS, HTTP и VMess |
| `vless` | VLESS и Reality |
| `warpbox` | Cloudflare WARP |
| `xsteer` | Подключение к сети нод Steer |

## Поиск и обновление

```sh
steer plugin repo list
steer plugin search
steer plugin update vless
```

Менеджер выбирает сборку под архитектуру и версию API ядра. У зависимостей свои версии. Например, `vless` 2.7.2 требует `net1` с диапазоном `^1.18.0`. Архивы из комплекта `steer-core` доступны без сети до их установки. После удаления плагина для повторной установки может понадобиться доступ к каталогу.

## Документация

- [Команды менеджера](https://github.com/splify2/steer/blob/main/docs/guide.md#плагины) · [SDK для авторов](https://github.com/splify2/plugin-sdk/blob/main/docs/guide.md)
- [Индекс](https://splify2.github.io/plugins/index.json) · [Подпись](https://splify2.github.io/plugins/index.json.sig) · [Зеркало индекса](https://cdn.jsdelivr.net/gh/splify2/plugins@gh-pages/index.json) · [Формат индекса](https://github.com/splify2/plugin-sdk/blob/main/docs/index.md)

## Для разработчиков

[Сборка релиза Steer](https://github.com/splify2/steer/blob/main/.github/workflows/release.yml) публикует индекс и архивы `.s2p` в [gh-pages](https://github.com/splify2/plugins/tree/gh-pages). Исходники плагинов находятся в [репозитории Steer](https://github.com/splify2/steer/tree/main/plugins).

## Лицензия

Для восьми плагинов в индексе указана `GPL-3.0-only`. Лицензия конкретного архива указана в его манифесте.
