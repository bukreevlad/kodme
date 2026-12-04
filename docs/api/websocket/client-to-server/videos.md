# videos — видео

События раздела `[video]`: загруженные видео пользовательской библиотеки.
Модуль включается флагом `server.modules.videos.video` в `config.yaml`.
Основной объект — [Video](../../objects/video.md). Трансляции описаны в
[broadcasts.md](./broadcasts.md), плейлисты — в [video-playlists.md](./video-playlists.md).

Общий порядок загрузки файла (подписанные цели → оригинал в хранилище →
завершение) — в [руководстве по файлам](../../guides/upload.md).

## `[video]: get upload url` — ссылка для загрузки файла

```json
{ "file_name": "video.mp4", "mime_type": "video/mp4", "size": 104857600 }
```

Право `videos.create`. Принимаются только видеофайлы — на файле другого
типа ошибка `FILE_KIND_UNSUPPORTED`. Имя файла, MIME и размер обязательны.

Ответ — цели загрузки: `{ "targets": [...], "document_id": "UUIDv7" }` —
**только оригинал**, превью, длительность и рендеринги качества создаст
сервер после завершения. Загрузите цель `POST`-ом по её `url` (см.
[руководство по файлам](../../guides/upload.md)).

## `[video]: save` — завершить загрузку

```json
{ "document_id": "UUIDv7", "title": "Мое видео", "about": null, "is_public": true }
```

Право `videos.create`. Создаёт запись библиотеки из загруженного документа:
`title` — 1–128 символов (кириллица/латиница/общие символы), `about` — до
255 символов, `is_public` — публичность (по умолчанию `false`).

Ответ — объект [Video](../../objects/video.md) новой записи (приходит,
когда файл готов к воспроизведению). Ошибки: `TITLE_REQUIRED`,
`INVALID_TITLE`, `DOCUMENT_NOT_FOUND`.

## `[video]: get items` — список видео

```json
{ "direction": "next", "cursor_id": null, "offset": 35, "owner_id": null }
```

`offset` — диапазон 1–100. Необязательное поле `owner_id` (`UUIDv7`) —
фильтр автора для его страницы: ответ содержит **только доступные
запрашивающему записи этого автора** (публичные, свои и открытые ему
по приглашению), чужая приватность не раскрывается; право
`videos.list_all` для запроса с `owner_id` не требуется.

Ответ — массив [Video](../../objects/video.md) **и** поле
`has_more: boolean` — есть ли продолжение в сторону `direction`
(для первой загрузки — есть ли более старые записи, новые сверху первой
страницы появятся только при следующем запросе с `direction: "next"`).

Состав списка: публичные видео, свои и открытые по приглашению
(`is_public = true` либо есть приглашение-вход). С правом
`videos.list_all` список полный, без него — только созданные собой.

Порядок массива — «новые сверху»:

| `direction` | Порядок | Ось пагинации |
| --- | --- | --- |
| не передан (первая загрузка) | от новых к старым | `cursor_id` не нужен |
| `"prev"` | от новых к старым | записи **старше** `cursor_id` |
| `"next"` | от старых к новым | записи **новее** `cursor_id` |

## `[video]: get settings` — настройки

```json
{ "video_id": "UUIDv7" }
```

*Только владелец.* Ответ — объект [Video](../../objects/video.md).

## `[video]: save settings` — изменение настроек

```json
{ "video_id": "UUIDv7", "title": "Новое", "about": null, "is_public": false }
```

*Только владелец.* Ответ — пустой. Ошибки: `TITLE_REQUIRED`,
`INVALID_TITLE`, `INVALID_ABOUT`, `ACCESS_DENIED`.

## `[video]: get upload thumb url` — ссылка для загрузки обложки

```json
{ "video_id": "UUIDv7", "file_name": "cover.jpg", "mime_type": "image/jpeg", "size": 102400 }
```

*Только владелец.* Ответ — цели загрузки: `{ "targets": [...], "document_id": "UUIDv7" }` —
**только оригинал** (см. [руководство по файлам](../../guides/upload.md)).

## `[video]: save thumb` — сохранить обложку

```json
{ "document_id": "UUIDv7", "video_id": "UUIDv7" }
```

*Только владелец.* Ответ — объект [File](../../objects/file.md) обложки.

## `[video]: remove thumb` — снять обложку

```json
{ "video_id": "UUIDv7" }
```

*Только владелец.* Идемпотентно: отсутствие обложки не ошибка.
Ответ — пустой.

## `[video]: remove` — удалить видео

```json
{ "video_id": "UUIDv7" }
```

*Только владелец.* Помечает видео удалённым и отзывает приглашения к нему;
карточка исчезает из списков. Ответ — пустой. Ошибка: `ACCESS_DENIED`.

## `[video]: create invite` — приглашение

```json
{ "video_id": "UUIDv7", "name": "Команде", "max_users": 0 }
```

*Только владелец.* Приглашение делает приватное видео доступным вошедшему
по ссылке. `max_users`: `0` — без лимита, диапазон 0–1000. Ответ — объект
[Invite](../../objects/invite.md).

## `[video]: get invites` — список приглашений

```json
{ "video_id": "UUIDv7", "direction": "next", "cursor_id": null, "offset": 35 }
```

*Только владелец.* `offset` — диапазон 1–300. Ответ — массив
[Invite](../../objects/invite.md) **и** поле `has_more: boolean`.

## `[video]: remove invite` — отозвать приглашение

```json
{ "video_id": "UUIDv7", "invite_id": "UUIDv7" }
```

*Только владелец.* Ответ — пустой. Ошибка: `INVITE_NOT_FOUND`.

## `[video]: subscribe with invite` — вход по приглашению

```json
{ "video_id": "UUIDv7", "invite": "ссылка_из_invite" }
```

Открывает приватное видео вошедшему по ссылке (повторный вход — no-op).
Ссылку получите из объекта Invite (поле `url` либо `link`), сам факт
просмотра сведений — событие `[invite]: get info`.

Ответ — пустой. Ошибки: `INVITE_REQUIRED`, `INVITE_EXPIRED`,
`INVITE_MAX_USES_EXCEEDED`, `INVITE_ENTITY_MISMATCH`, `ACCESS_DENIED`
(видео удалено или недоступно).
