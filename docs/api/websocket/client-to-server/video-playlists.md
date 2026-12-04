# video-playlists — плейлисты видео

События раздела `[video-playlist]`: плейлисты видео-библиотеки — упорядоченные
списки видео. Модуль включается флагом `server.modules.videos.playlists`
в `config.yaml`. Основной объект — [VideoPlaylist](../../objects/video_playlist.md).
Видео — в [videos.md](./videos.md).

## `[video-playlist]: create` — создать плейлист

```json
{ "name": "Мой плейлист", "about": null, "is_public": false }
```

Право `videos.create`. `name` — 2–128 символов (кириллица/латиница/общие
символы), `about` — до 255 символов.

Ответ — объект [Playlist](../../objects/video_playlist.md) созданного плейлиста
(или `null`, если запись не собралась).

## `[video-playlist]: get playlists` — список плейлистов

```json
{ "direction": "next", "cursor_id": null, "offset": 35, "owner_id": null }
```

`offset` — диапазон 1–100. Необязательное поле `owner_id` (`UUIDv7`) —
фильтр автора для его страницы (семантика и защита приватности — как
в `[video]: get items`).

Ответ — массив [Playlist](../../objects/video_playlist.md) **и** поле
`has_more: boolean`. Состав списка и порядок страниц — как у
`[video]: get items` (публичные, свои и открытые по приглашению; первая
страница — новые сверху).

## `[video-playlist]: get settings` — настройки

```json
{ "playlist_id": "UUIDv7" }
```

*Только владелец.* Ответ — объект [Playlist](../../objects/video_playlist.md).

## `[video-playlist]: save settings` — изменение настроек

```json
{ "playlist_id": "UUIDv7", "name": "Новое", "about": null, "is_public": true }
```

*Только владелец.* Ответ — пустой. Ошибки: `NAME_REQUIRED`,
`INVALID_NAME`, `INVALID_ABOUT`, `ACCESS_DENIED`.

## `[video-playlist]: remove` — удалить плейлист

```json
{ "playlist_id": "UUIDv7" }
```

*Только владелец.* Помечает плейлист удалённым и отзывает приглашения;
сами видео не затрагиваются. Ответ — пустой. Ошибка: `ACCESS_DENIED`.

## `[video-playlist]: get items` — содержимое плейлиста

```json
{ "playlist_id": "UUIDv7", "direction": "next", "cursor_id": null, "offset": 50 }
```

Доступ: публичный плейлист, владелец или вошедший по приглашению.
`offset` — диапазон 1–200.

Ответ — массив строк содержимого **и** поле `has_more: boolean`:

```json
{
  "item_id": "UUIDv7",
  "video_id": "UUIDv7",
  "position": 0,
  "added_at": "2026-09-21T12:34:56.789Z",
  "video": { "...meta Video": "..." }
}
```

| Поле | Тип | Описание |
| --- | --- | --- |
| `item_id` | `UUIDv7` | Id строки элемента (его же используют в `cursor_id`). |
| `video_id` | `UUIDv7` | Id видео. |
| `position` | `integer` | Порядок в плейлисте — задаёт очередь воспроизведения. |
| `added_at` | `ISO 8601` | Дата добавления. |
| `video` | [Video](../../objects/video.md) | Meta видео (недоступные ему видео опускаются). |

Массив отдаётся в порядке добавления (`item_id`), фактический порядок
воспроизведения задают `position`: клиент выстраивает строки по этому полю.
Пагинация — как в списках раздела (`"prev"` — старше `cursor_id`).

## `[video-playlist]: add item` — добавить видео

```json
{ "playlist_id": "UUIDv7", "video_id": "UUIDv7" }
```

*Только владелец плейлиста*; видео должно быть открыто запросившему
(публичное, своё либо по приглашению). Позиция — в конец. Повторное
добавление идемпотентно. Ответ — пустой. Ошибки: `ACCESS_DENIED`,
`VIDEO_ID_REQUIRED`.

## `[video-playlist]: remove item` — убрать видео

```json
{ "playlist_id": "UUIDv7", "video_id": "UUIDv7" }
```

*Только владелец плейлиста.* Удаляет строку связки — само видео и
плейлист остаются. Позиции остальных не пересчитываются (пропуски порядка
не мешают). Ответ — пустой. Ошибка: `ITEM_NOT_FOUND`.

## `[video-playlist]: reorder items` — изменить порядок

```json
{
  "playlist_id": "UUIDv7",
  "items": [ { "video_id": "UUIDv7", "position": 0 }, { "video_id": "UUIDv7", "position": 1 } ]
}
```

*Только владелец плейлиста.* `items` — 1–2000 элементов: `position` —
целое ≥ 0. Можно передавать часть списка (например, пару при обмене
соседних строк) — обновятся только переданные позиции, чужие и
несуществующие строки не затрагиваются. Ответ — пустой.

## `[video-playlist]: get upload thumb url` — ссылка для загрузки обложки

```json
{ "playlist_id": "UUIDv7", "file_name": "cover.jpg", "mime_type": "image/jpeg", "size": 102400 }
```

*Только владелец.* Ответ — цели загрузки: `{ "targets": [...], "document_id": "UUIDv7" }` —
**только оригинал** (см. [руководство по файлам](../../guides/upload.md)).

## `[video-playlist]: save thumb` — сохранить обложку

```json
{ "document_id": "UUIDv7", "playlist_id": "UUIDv7" }
```

*Только владелец.* Ответ — объект [File](../../objects/file.md) обложки.

## `[video-playlist]: remove thumb` — снять обложку

```json
{ "playlist_id": "UUIDv7" }
```

*Только владелец.* Идемпотентно. Ответ — пустой.

## `[video-playlist]: create invite` — приглашение

```json
{ "playlist_id": "UUIDv7", "name": "Команде", "max_users": 0 }
```

*Только владелец.* Приглашение делает приватный плейлист доступным
вошедшему по ссылке. `max_users`: `0` — без лимита, диапазон 0–1000.
Ответ — объект [Invite](../../objects/invite.md).

## `[video-playlist]: get invites` — список приглашений

```json
{ "playlist_id": "UUIDv7", "direction": "next", "cursor_id": null, "offset": 35 }
```

*Только владелец.* `offset` — диапазон 1–300. Ответ — массив
[Invite](../../objects/invite.md) **и** поле `has_more: boolean`.

## `[video-playlist]: remove invite` — отозвать приглашение

```json
{ "playlist_id": "UUIDv7", "invite_id": "UUIDv7" }
```

*Только владелец.* Ответ — пустой. Ошибка: `INVITE_NOT_FOUND`.

## `[video-playlist]: subscribe with invite` — вход по приглашению

```json
{ "playlist_id": "UUIDv7", "invite": "ссылка_из_invite" }
```

Открывает приватный плейлист вошедшему по ссылке (повторный вход — no-op).
Ссылку получите из объекта Invite (поле `url` либо `link`), сам факт
просмотра сведений — событие `[invite]: get info`.

Ответ — пустой. Ошибки: `INVITE_REQUIRED`, `INVITE_EXPIRED`,
`INVITE_MAX_USES_EXCEEDED`, `INVITE_ENTITY_MISMATCH`, `ACCESS_DENIED`
(плейлист удалён или недоступен).
