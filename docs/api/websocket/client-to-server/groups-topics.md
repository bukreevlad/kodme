# groups-topics — темы групп

События раздела `[group-topic]`. Тема — канал `kind: "topic"` внутри группы
(`kind: "group"`). Группа задаётся полем `group_id` (id канала группы).

## `[group-topic]: create` — создать тему

```json
{ "group_id": "UUIDv7", "name": "Обсуждения", "about": null, "visibility": "public", "posting_mode": "admins" }
```

| Поле | Тип | По умолчанию | Описание |
| --- | --- | --- | --- |
| `name` | `string` | — | Название, `^[а-яеЁА-Яa-zA-Z0-9-:_ .\/\\]{2,128}$`. |
| `about` | `string \| null` | `null` | Описание. |
| `visibility` | `string` | `"public"` | `"public"` \| `"private"` — публичность темы. |
| `posting_mode` | `string` | `"admins"` | Кто может писать: `"all"` — все подписанные участники, `"admins"` — только владелец и модераторы с правом публикации. |

Ответ: `{ "channel_id": "UUIDv7" }`.

## `[group-topic]: remove` — удалить тему

```json
{ "channel_id": "UUIDv7" }
```

*Только создатель.* Удаляет тему и её данные; все сообщения темы
удаляются для всех участников безвозвратно (клиент предупреждает об этом
в диалоге удаления). Ответ: `{ "removed_messages": 12 }` — число удалённых
сообщений темы.
Ошибка: `ACCESS_DENIED`.

## `[group-topic]: get settings` — настройки темы

```json
{ "channel_id": "UUIDv7" }
```

Создатель темы или группы либо модератор с правом `can_manage_topics`. Ответ:

```json
{
  "id": "UUIDv7",
  "owner_id": "UUIDv7",
  "kind": "topic",
  "name": "Обсуждения",
  "about": null,
  "created_at": "2026-09-21T12:34:56.789Z",
  "parent_channel_id": "UUIDv7",
  "visibility": "public",
  "posting_mode": "admins",
  "avatar": null,
  "can_edit_info": false,
  "can_manage_topics": true
}
```

Поля `can_edit_info` и `can_manage_topics` — права текущего пользователя
на управление профилем и темами.

## `[group-topic]: save settings` — изменить тему

```json
{ "channel_id": "UUIDv7", "name": "Новое", "about": null, "visibility": "public", "posting_mode": "admins" }
```

Сохранение частичное: присланные поля меняются, не присланные остаются
прежними (имя тоже можно не присылать — изменится только присланное).
Название и описание может менять создатель либо модератор с правом
управления темами (`can_manage_topics`; аватар — теми же правами,
событиями аватара ниже); `visibility`, `posting_mode`, ссылка, инвайты и
удаление темы — только создатель. Попытка не-создателя прислать поле,
доступное только создателю, — ошибка `EDIT_INFO_ONLY` (даже если значение
совпадает с текущим: клиент в режиме модератора должен присылать только
разрешённые поля). Ответ — пустой.

## `[group-topic]: get upload avatar url` / `[group-topic]: save avatar`

Ссылка загрузки и сохранение аватарки темы — как в [channels.md](./channels.md),
но доступ — создатель либо модератор с правом `can_manage_topics`.

## `[group-topic]: remove avatar` — удалить аватар

```json
{ "channel_id": "UUIDv7" }
```

Создатель либо модератор с правом `can_manage_topics`. Снимает ссылку на
аватар: файл и документ не удаляются,
аватар перестаёт отображаться. Повторный вызов идемпотентен (отсутствие
аватара — не ошибка). Ответ — пустой. Ошибка: `ACCESS_DENIED` (нет прав
менять аватар).