# moderation — модерация ботом

События раздела `[moderation]` для соединения бота. Бот действует как
модератор: доступ — для создателя сущности или бота-модератора с
соответствующим правом. Контракты совпадают с клиентскими версиями
(см. [moderation.md](../client-to-server/moderation.md)).

Работает в каналах, группах, темах, чатах трансляций и конференций;
личные диалоги и избранное не поддерживаются.

## `[moderation]: clean user messages` — удалить все сообщения участника

```json
{ "channel_id": "UUIDv7", "user_id": "UUIDv7" }
```

`user_id` — автор, чьи сообщения удаляются. Ответ — `{ "removed": 42,
"pts": 123 }`. Ошибки: `ACCESS_DENIED`, `CHANNEL_NOT_FOUND`,
`CHANNEL_TYPE_UNSUPPORTED`, `CANNOT_CLEAN_SELF`, `CANNOT_CLEAN_CREATOR`,
`CANNOT_CLEAN_MODERATOR`.

## `[moderation]: ban member` — заблокировать участника

```json
{ "channel_id": "UUIDv7", "user_id": "UUIDv7", "reason": "спам" }
```

«Кик + бан»: подписка снимается, участник не может писать и подписаться
заново; бан группы действует и на её темы. `reason` — причина блокировки
(`string | null`, до 255 символов): передаётся заблокированному в событии
его личной ленты `channel_removed` (поле `reason`) и сохраняется для
журнала модерации. Ответ — пустой. Ошибки: `ACCESS_DENIED`, `CHANNEL_NOT_FOUND`,
`CHANNEL_TYPE_UNSUPPORTED`, `CANNOT_BAN_SELF`, `CANNOT_BAN_CREATOR`,
`CANNOT_BAN_MODERATOR`, `INVALID_REASON`.

## `[moderation]: unban member` — разблокировать участника

```json
{ "channel_id": "UUIDv7", "user_id": "UUIDv7" }
```

Снимает блокировку (бан группы действует и на её темы — снятие снимает
его и у тем группы), подписка не возвращается. Ответ — пустой.
Ошибки: `ACCESS_DENIED`, `CHANNEL_NOT_FOUND`, `CHANNEL_TYPE_UNSUPPORTED`.

## `[moderation]: restrict member` — замутить участника

```json
{ "channel_id": "UUIDv7", "user_id": "UUIDv7", "until": "2026-12-02T12:00:00.000Z", "reason": "спам" }
```

Мут: участник остаётся участником, но не может отправлять сообщения и
комментарии до момента `until` (`string | null`, ISO-момент окончания;
`null` либо поле отсутствует — навсегда); читать чат он по-прежнему может.
`reason` — причина (`string | null`, до 255 символов). Мут из контекста
темы действует на родительскую группу; истечение срока происходит без
уведомлений. Ответ — пустой. Ошибки: `ACCESS_DENIED`, `CHANNEL_NOT_FOUND`,
`CHANNEL_TYPE_UNSUPPORTED`, `CANNOT_RESTRICT_SELF`, `CANNOT_RESTRICT_CREATOR`,
`CANNOT_RESTRICT_MODERATOR`, `INVALID_REASON`, `INVALID_UNTIL`.

## `[moderation]: unrestrict member` — снять мут

```json
{ "channel_id": "UUIDv7", "user_id": "UUIDv7" }
```

Снимает мут (включая действующий на группу из контекста темы); повторный
вызов не является ошибкой и ничего не меняет. Ответ — пустой.
Ошибки: `ACCESS_DENIED`, `CHANNEL_NOT_FOUND`, `CHANNEL_TYPE_UNSUPPORTED`.

## `[moderation]: apply actions` — пакетное применение действий

```json
{
  "channel_id": "UUIDv7",
  "request_id": "UUIDv7",
  "actions": [
    { "type": "remove_message", "message_id": "UUIDv7" },
    { "type": "clean_user", "user_id": "UUIDv7" },
    { "type": "ban", "user_id": "UUIDv7", "reason": "спам" },
    { "type": "mute", "user_id": "UUIDv7", "until": null, "reason": "спам" }
  ]
}
```

Типы действий: `remove_message` (удалить сообщение для всех, `message_id`),
`clean_user` (удалить все сообщения участника, `user_id`), `ban` (бан;
`user_id`, опционально `reason`), `mute` (мут; `user_id`, опционально
`until` и `reason`). Действия применяются по очереди штатными операциями:
каждое действие проверяет права отдельно и публикует свои события ленты;
отказ одного действия не отменяет остальные. Ответ:

```json
{ "results": [ { "type": "ban", "status": "error", "code": "CANNOT_BAN_MODERATOR", "message": "..." } ], "pts": 123 }
```

`results` — по строке на действие в порядке запроса (`status` = `ok`
либо `error`, при ошибке — `code` и `message`), `pts` — финальная точка
ленты событий канала. Идемпотентность: повтор с тем же `request_id` в
рамках того же канала возвращает сохранённый результат без повторного
применения действий. Ошибки самого запроса: `ACTIONS_REQUIRED`,
`CHANNEL_ID_REQUIRED`, `CHANNEL_ID_INVALID`, `CHANNEL_NOT_FOUND`,
`REQUEST_ID_REQUIRED`, `INVALID_REQUEST_ID`, `USER_ID_REQUIRED`,
`INVALID_USER_ID`; неизвестный тип действия попадает в `results` строкой
со статусом `error` и кодом `ACTION_TYPE_INVALID`, не роняя запрос.

## `[moderation]: get log` — журнал модерации

`{ "channel_id": "UUIDv7", "cursor_id": "UUIDv7", "limit": 50 }` — журнал
действий модерации сущности свежими первыми (создатель либо любой
модератор). Ответ `{ "entries": [ { "id", "action", "actor_id",
"actor_name", "target_user_id", "target_name", "reason", "payload",
"created_at" } ], "next_cursor" }` — `next_cursor` (id последней записи
страницы) передаётся в `cursor_id` следующего запроса, `null` — журнал
закончился. Ошибки: `ACCESS_DENIED`, `CHANNEL_NOT_FOUND`,
`CHANNEL_ID_REQUIRED`, `CHANNEL_ID_INVALID`, `USER_ID_REQUIRED`,
`INVALID_USER_ID`, `INVALID_CURSOR`, `INVALID_LIMIT`.
