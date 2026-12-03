# moderation — модерация каналов

События раздела `[moderation]`: действия модератора в канале, группе,
теме, чате трансляции и чате конференции. В личных диалогах и избранном
не работают (`CHANNEL_TYPE_UNSUPPORTED`).

Модератор — участник с соответствующим правом в канале; создатель
сущности имеет те же возможности.

Ограничение участника (бан или мут), применённое из контекста темы,
действует на родительскую группу целиком — участник не может писать ни в
одной теме группы. Соответственно и снятие ограничения из контекста темы
снимает его с группы.

## `[moderation]: clean user messages` — удалить все сообщения участника

```json
{ "channel_id": "UUIDv7", "user_id": "UUIDv7" }
```

| Поле | Тип | Описание |
| --- | --- | --- |
| `channel_id` | `UUIDv7` | Канал, группа, тема, чат трансляции или чат конференции. |
| `user_id` | `UUIDv7` | Автор, чьи сообщения удаляются. |

Удаляет все сообщения автора в канале. Ответ:

```json
{ "removed": 42, "pts": 123 }
```

`removed` — сколько сообщений удалено, `pts` — новая точка ленты событий
канала; участникам также приходит событие ленты `messages_cleaned` (см.
[синхронизацию](../server-to-client/channels.md#синхронизация-и-события-канала)).
Ошибки: `ACCESS_DENIED`
(нет прав), `CHANNEL_NOT_FOUND`, `CHANNEL_TYPE_UNSUPPORTED`,
`CANNOT_CLEAN_SELF` (нельзя чистить свои сообщения),
`CANNOT_CLEAN_CREATOR`, `CANNOT_CLEAN_MODERATOR`.

## `[moderation]: ban member` — заблокировать участника

```json
{ "channel_id": "UUIDv7", "user_id": "UUIDv7", "reason": "спам" }
```

| Поле | Тип | Описание |
| --- | --- | --- |
| `channel_id` | `UUIDv7` | Канал, группа, тема, чат трансляции или чат конференции. |
| `user_id` | `UUIDv7` | Блокируемый участник. |
| `reason` | `string \| null` | Причина блокировки, до 255 символов. |

«Кик + бан»: подписка участника снимается, он не может писать в канал
и подписаться заново. Бан группы действует и на её темы. Причина
передаётся заблокированному в событии его личной ленты `channel_removed`
(поле `reason` в payload) и сохраняется для журнала модерации.
Ответ — пустой; участникам приходит событие ленты
`member_banned` (см. [синхронизацию](../server-to-client/channels.md#синхронизация-и-события-канала)).

Ошибки: `ACCESS_DENIED`, `CHANNEL_NOT_FOUND`, `CHANNEL_TYPE_UNSUPPORTED`,
`CANNOT_BAN_SELF` (нельзя забанить себя), `CANNOT_BAN_CREATOR`,
`CANNOT_BAN_MODERATOR`, `INVALID_REASON` (причина длиннее 255 символов).

## `[moderation]: unban member` — разблокировать участника

```json
{ "channel_id": "UUIDv7", "user_id": "UUIDv7" }
```

Снимает блокировку. Бан группы действует и на её темы, поэтому снятие
блокировки снимает его и у тем группы. Подписка не возвращается —
участник подписывается сам; повторный вызов не является ошибкой и ничего
не меняет.
Ответ — пустой; участникам приходит событие ленты `member_unbanned` (см.
[синхронизацию](../server-to-client/channels.md#синхронизация-и-события-канала)).
Ошибки: `ACCESS_DENIED`, `CHANNEL_NOT_FOUND`,
`CHANNEL_TYPE_UNSUPPORTED`.

## `[moderation]: restrict member` — замутить участника

```json
{ "channel_id": "UUIDv7", "user_id": "UUIDv7", "until": "2026-12-02T12:00:00.000Z", "reason": "спам" }
```

| Поле | Тип | Описание |
| --- | --- | --- |
| `channel_id` | `UUIDv7` | Канал, группа, тема, чат трансляции или чат конференции. |
| `user_id` | `UUIDv7` | Ограничиваемый участник. |
| `until` | `string \| null` | ISO-момент окончания мута; `null` либо поле отсутствует — навсегда. |
| `reason` | `string \| null` | Причина ограничения, до 255 символов. |

Мут: участник остаётся участником, но не может отправлять сообщения и
комментарии до момента `until` (навсегда — если `null`); читать чат он
по-прежнему может. Мут из контекста темы действует на родительскую группу.
Ответ — пустой; события: участникам — событие ленты `member_muted`
(`{ user_id, muted_until }`, где `muted_until` — ISO-момент либо `null`
(навсегда)); замученному — событие его личной ленты `member_muted` с
`{ channel_id, muted_until, reason }` (см.
[синхронизацию](../server-to-client/channels.md#синхронизация-и-события-канала)).
Истечение срока происходит без уведомлений (событие `member_unmuted` не
приходит): просроченный мут перестаёт действовать автоматически.

Ошибки: `ACCESS_DENIED`, `CHANNEL_NOT_FOUND`, `CHANNEL_TYPE_UNSUPPORTED`,
`CANNOT_RESTRICT_SELF` (нельзя замутить себя), `CANNOT_RESTRICT_CREATOR`,
`CANNOT_RESTRICT_MODERATOR`, `INVALID_REASON` (причина длиннее 255
символов), `INVALID_UNTIL` (неверный формат момента окончания).

## `[moderation]: unrestrict member` — снять мут

```json
{ "channel_id": "UUIDv7", "user_id": "UUIDv7" }
```

Снимает мут (включая действующий на группу из контекста темы). Повторный
вызов не является ошибкой и ничего не меняет. Ответ — пустой; события:
`member_unmuted` участникам (`{ user_id }`) и размученному
(`{ channel_id }` в его личной ленте) (см.
[синхронизацию](../server-to-client/channels.md#синхронизация-и-события-канала)).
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

| Поле | Тип | Описание |
| --- | --- | --- |
| `channel_id` | `UUIDv7` | Канал, группа, тема, чат трансляции или чат конференции. |
| `request_id` | `UUIDv7` | Клиентский ключ идемпотентности. |
| `actions` | `array` | Действия модерации, применяемые по очереди. |

Типы действий:

- `remove_message` — удалить сообщение для всех (`message_id`);
- `clean_user` — удалить все сообщения участника (`user_id`);
- `ban` — бан (`user_id`, опционально `reason`);
- `mute` — мут (`user_id`, опционально `until` и `reason`).

Действия применяются по очереди штатными операциями: каждое действие
проверяет права отдельно и публикует свои события ленты; отказ одного
действия (нет прав, цель — создатель или модератор, объект не найден) не
отменяет остальные. Ответ:

```json
{ "results": [ { "type": "ban", "status": "error", "code": "CANNOT_BAN_MODERATOR", "message": "..." } ], "pts": 123 }
```

- `results` — по строке на действие в порядке запроса: `status` = `ok`
  либо `error`, при ошибке — `code` и `message`;
- `pts` — финальная точка ленты событий канала (см.
  [синхронизацию](../server-to-client/channels.md#синхронизация-и-события-канала)).

Идемпотентность: повтор с тем же `request_id` в рамках того же канала
возвращает сохранённый результат без повторного применения действий
(ретраи и даблтап безопасны).

Ошибки самого запроса: `ACTIONS_REQUIRED` (пустой список действий),
`CHANNEL_ID_REQUIRED`, `CHANNEL_ID_INVALID`, `CHANNEL_NOT_FOUND`,
`REQUEST_ID_REQUIRED`, `INVALID_REQUEST_ID`, `USER_ID_REQUIRED`,
`INVALID_USER_ID`; неизвестный тип действия попадает в `results` строкой
со статусом `error` и кодом `ACTION_TYPE_INVALID`, не роняя запрос.

## `[moderation]: get log` — журнал модерации

```json
{ "channel_id": "UUIDv7", "cursor_id": "UUIDv7", "limit": 50 }
```

| Поле | Тип | Описание |
| --- | --- | --- |
| `channel_id` | `UUIDv7` | Канал, группа или тема (в теме — журнал самой темы). |
| `cursor_id` | `UUIDv7` | Необязательно: id записи, после которой нужна следующая страница; без поля — начало журнала (свежие записи первыми). |
| `limit` | `number` | Необязательно: размер страницы, 1–100, по умолчанию 50. |

Журнал действий модерации: кто, что сделал, с кем, когда и почему.
Доступно создателю сущности (для темы — и создателю родительской группы)
либо любому модератору сущности. Ответ:

```json
{
  "entries": [
    {
      "id": "UUIDv7",
      "action": "ban",
      "actor_id": "UUIDv7",
      "actor_name": "Имя",
      "target_user_id": "UUIDv7",
      "target_name": "Имя",
      "reason": "спам",
      "payload": { "reason": "спам", "request_id": "UUIDv7" },
      "created_at": "2026-12-02T12:00:00.000Z"
    }
  ],
  "next_cursor": "UUIDv7"
}
```

`action` — тип действия: `ban`, `unban`, `mute`, `unmute`, `clean_user`,
`remove_message`, `pin`, `unpin`, `edit_info`, `topic_create`, `topic_rename`,
`topic_delete`, `apply_actions`; `reason` — причина ограничения (если
указана), `payload` — детали действия (id сообщения, момент окончания мута,
список изменённых полей, id запроса батча); `next_cursor` — id последней
записи страницы либо `null`, если журнал закончился. Ошибки:
`ACCESS_DENIED`, `CHANNEL_NOT_FOUND`, `CHANNEL_ID_REQUIRED`,
`CHANNEL_ID_INVALID`, `USER_ID_REQUIRED`, `INVALID_USER_ID`,
`INVALID_CURSOR` (курсор указывает на чужую или несуществующую запись),
`INVALID_LIMIT`.
