# music — треки

События раздела `[music]`: загруженные треки пользовательской библиотеки.
Модуль включается флагом `server.modules.music.enabled` в `config.yaml`.
Основной объект — [Track](../../objects/track.md). Плейлисты описаны в
[music-playlists.md](./music-playlists.md).

Общий порядок загрузки файла (подписанные цели → оригинал в хранилище →
завершение) — в [руководстве по файлам](../../guides/upload.md).

## `[music]: get upload url` — ссылка для загрузки файла

```json
{ "file_name": "track.mp3", "mime_type": "audio/mpeg", "size": 10485760 }
```

Право `music.create`. Принимаются только аудиофайлы — на файле другого
типа ошибка `FILE_KIND_UNSUPPORTED`. Имя файла, MIME и размер обязательны.

Ответ — цели загрузки: `{ "targets": [...], "document_id": "UUIDv7" }` —
**только оригинал**, теги, обложка и осциллограмма создадутся на сервере
после завершения. Загрузите цель `POST`-ом по её `url` (см.
[руководство по файлам](../../guides/upload.md)).

## `[music]: save` — завершить загрузку

```json
{ "document_id": "UUIDv7", "title": "Горький вкус", "artist": "Султан Лагучев", "is_public": true }
```

Право `music.create`. Создаёт запись библиотеки из загруженного документа:
`title` — 1–128 символов (кириллица/латиница/общие символы), `artist` — до
255 символов (пустая строка — сервер возьмёт исполнителя из тегов файла),
`is_public` — публичность (по умолчанию `false`).

Ответ — объект [Track](../../objects/track.md) новой записи (приходит,
когда файл готов к воспроизведению). Ошибки: `TITLE_REQUIRED`,
`INVALID_TITLE`, `INVALID_ARTIST`, `DOCUMENT_NOT_FOUND`.

## `[music]: get tracks` — список треков

```json
{ "direction": "next", "cursor_id": null, "offset": 50, "owner_id": null }
```

`offset` — диапазон 1–100. Необязательное поле `owner_id` (`UUIDv7`) —
фильтр автора для его страницы: ответ содержит **только доступные
запрашивающему записи этого автора** (публичные, свои и открытые ему
по приглашению), чужая приватность не раскрывается; право
`music.list_all` для запроса с `owner_id` не требуется.

Ответ — массив [Track](../../objects/track.md) **и** поле
`has_more: boolean` — есть ли продолжение в сторону `direction`
(для первой загрузки — есть ли более старые записи).

Состав списка: публичные треки, свои и открытые по приглашению.
С правом `music.list_all` список полный, без него — только созданные собой.

Порядок массива — «новые сверху»:

| `direction` | Порядок | Ось пагинации |
| --- | --- | --- |
| не передан (первая загрузка) | от новых к старым | `cursor_id` не нужен |
| `"prev"` | от новых к старым | записи **старше** `cursor_id` |
| `"next"` | от старых к новым | записи **новее** `cursor_id` |

## `[music]: get settings` — настройки

```json
{ "track_id": "UUIDv7" }
```

*Только владелец.* Ответ — объект [Track](../../objects/track.md).

## `[music]: save settings` — изменение настроек

```json
{ "track_id": "UUIDv7", "title": "Новое", "artist": "Исполнитель", "is_public": false }
```

*Только владелец.* Ответ — пустой. Ошибки: `TITLE_REQUIRED`,
`INVALID_TITLE`, `INVALID_ARTIST`, `ACCESS_DENIED`.

## `[music]: remove` — удалить трек

```json
{ "track_id": "UUIDv7" }
```

*Только владелец.* Помечает трек удалённым и отзывает приглашения к нему;
карточка исчезает из списков и плейлистов. Ответ — пустой.
Ошибка: `ACCESS_DENIED`.

## `[music]: create invite` — приглашение

```json
{ "track_id": "UUIDv7", "name": "Команде", "max_users": 0 }
```

*Только владелец.* Приглашение делает приватный трек доступным вошедшему
по ссылке. `max_users`: `0` — без лимита, диапазон 0–1000. Ответ — объект
[Invite](../../objects/invite.md).

## `[music]: get invites` — список приглашений

```json
{ "track_id": "UUIDv7", "direction": "next", "cursor_id": null, "offset": 35 }
```

*Только владелец.* `offset` — диапазон 1–300. Ответ — массив
[Invite](../../objects/invite.md) **и** поле `has_more: boolean`.

## `[music]: remove invite` — отозвать приглашение

```json
{ "track_id": "UUIDv7", "invite_id": "UUIDv7" }
```

*Только владелец.* Ответ — пустой. Ошибка: `INVITE_NOT_FOUND`.

## `[music]: subscribe with invite` — вход по приглашению

```json
{ "track_id": "UUIDv7", "invite": "ссылка_из_invite" }
```

Открывает приватный трек вошедшему по ссылке (повторный вход — no-op).
Ссылку получите из объекта Invite (поле `url` либо `link`), сам факт
просмотра сведений — событие `[invite]: get info`.

Ответ — пустой. Ошибки: `INVITE_REQUIRED`, `INVITE_EXPIRED`,
`INVITE_MAX_USES_EXCEEDED`, `INVITE_ENTITY_MISMATCH`, `ACCESS_DENIED`
(трек удалён или недоступен).
