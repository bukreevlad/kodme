# События сервера (S2C, push)

Сервер самостоятельно рассылает события соединениям, подписанным на комнаты
(см. [топики в connection.md](../../connection.md)). Формат push-кадра:

```json
{
  "type": "event",
  "event": "[domain]: action",
  "data": { ... },
  "timestamp": "2026-09-21T12:34:56.789Z"
}
```

Push-кадры не имеют `callbackId` и не требуют ответа.

## Доставка

| Куда | Что приходит |
| --- | --- |
| `user::<user_id>` | Личные события: новые и потерянные каналы, прочтения в диалогах, статусы онлайн. |
| `channel::<channel_id>` | События канала: лента событий `[channel]: feed` (сообщения, участники, изменения канала), typing. |
| `bot::<bot_id>` | Сообщения ботов. |
| `broadcast::<cast_id>` | Обновления статуса трансляции (комната подписывается событием `[broadcast]: open`). |
| `cast_online_chat::<cast_id>` | Сообщения чата онлайн-трансляции (`kind: "cast_chat"`). |
| `meet::<meet_id>` | Вход/выход участников конференции (комната подписывается через `[meet]: open`). |

Часть событий доставляется **на конкретное устройство или соединение**
получателя, а не через комнаты: `[call]: *` — участникам звонка,
`[secret-chat]: *` и `[secret-call]: *` — устройствам (`target_device_id`);
они описаны в [calls.md](./calls.md), [secret-chats.md](./secret-chats.md) и
[secret-calls.md](./secret-calls.md).

События, получаемые **самим ботом** через его соединение `/api/v1/wss/bot`
(`[message]: new / update / click button`),
описаны в [bots-to-server](../bots-to-server/README.md).

## Список событий

| Событие | Страница |
| --- | --- |
| `[channel]: feed` — лента событий канала (сообщения, участники, изменения) | [channels.md](./channels.md), [messages.md](./messages.md) |
| `[channel]: user typing` | [channels.md](./channels.md) |
| `[comment]: new`, `[comment]: update`, `[comment]: remove`, `[comment]: update post commenting` | [comments.md](./comments.md) |
| `[comment-member]: update last viewed comment` | [comments-members.md](./comments-members.md) |
| `[channel-member]: typing status`, `[channel-member]: update last viewed message`, `[channel-member]: update participant viewed message` | [channels-members.md](./channels-members.md) |
| `[user]: online status` | [users.md](./users.md) |
| `[user]: feed` — личная лента событий (каналы, профиль, папки) | [users.md](./users.md) |
| `[broadcast]: update` | [broadcasts.md](./broadcasts.md) |
| `[meet]: user enter`, `[meet]: user exit` | [meets.md](./meets.md) |
| `[call]: incoming` / `[call]: declined` | [calls.md](./calls.md) |
| `[secret-chat]: incoming` / `accepted` / `signal` / `closed` / `presence` | [secret-chats.md](./secret-chats.md) |
| `[secret-call]: signal` | [secret-calls.md](./secret-calls.md) |
| `[torrents-media]: torrent updated` — обновление карточки торрента (метаданные magnet, файлы) | [torrents-media.md](./torrents-media.md) |
| `[torrents-media]: stream updated` — уточнение звуковых дорожек и медиаданных файла после фоновой пробы | [torrents-media.md](./torrents-media.md) |

Прогресс загрузки файлов **не пушится**: шкалу клиент считает сам из своих
XHR-запросов к S3, сервер хранит только отметки
жизненного цикла загрузки (см. [руководство по файлам](../../guides/upload.md)).