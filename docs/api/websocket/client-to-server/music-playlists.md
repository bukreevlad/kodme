# music-playlists — музыкальные плейлисты

События раздела `[music-playlist]`: плейлисты музыкальной библиотеки —
упорядоченные списки треков. Модуль включается флагом
`server.modules.music.playlists` в `config.yaml`. Основной объект —
[MusicPlaylist](../../objects/music_playlist.md). Треки — в
[music.md](./music.md).

## `[music-playlist]: create` — создать плейлист

```json
{ "name": "Мой плейлист", "about": null, "is_public": false }
```

Право `music.create`. `name` — 2–128 символов (кириллица/латиница/общие
символы), `about` — до 255 символов.

Ответ — объект [MusicPlaylist](../../objects/music_playlist.md) созданного
плейлиста (или `null`, если запись не собралась).

## `[music-playlist]: get playlists` — список плейлистов

```json
{ "direction": "next", "cursor_id": null, "offset": 50, "owner_id": null }
```

`offset` — диапазон 1–100. Необязательное поле `owner_id` (`UUIDv7`) —
фильтр автора для его страницы (семантика и защита приватности — как
в `[music]: get tracks`).

Ответ — массив [MusicPlaylist](../../objects/music_playlist.md) (включая
`top_tracks` — обложки первых треков для сетки карточки) **и** поле
`has_more: boolean`. Состав списка и порядок страниц — как у
`[music]: get tracks` (публичные, свои и открытые по приглашению; первая
страница — новые сверху).

## `[music-playlist]: get settings` — настройки

```json
{ "playlist_id": "UUIDv7" }
```

*Только владелец.* Ответ — объект [MusicPlaylist](../../objects/music_playlist.md).

## `[music-playlist]: save settings` — изменение настроек

```json
{ "playlist_id": "UUIDv7", "name": "Новое", "about": null, "is_public": true }
```

*Только владелец.* Ответ — пустой. Ошибки: `NAME_REQUIRED`,
`INVALID_NAME`, `INVALID_ABOUT`, `ACCESS_DENIED`.

## `[music-playlist]: remove` — удалить плейлист

```json
{ "playlist_id": "UUIDv7" }
```

*Только владелец.* Помечает плейлист удалённым и отзывает приглашения;
сами треки не затрагиваются. Ответ — пустой. Ошибка: `ACCESS_DENIED`.

## `[music-playlist]: get items` — содержимое плейлиста

```json
{ "playlist_id": "UUIDv7", "direction": "next", "cursor_id": null, "offset": 50 }
```

Доступ: публичный плейлист, владелец или вошедший по приглашению.
`offset` — диапазон 1–200.

Ответ — массив строк содержимого **и** поле `has_more: boolean`:

```json
{
  "item_id": "UUIDv7",
  "track_id": "UUIDv7",
  "position": 0,
  "added_at": "2026-09-21T12:34:56.789Z",
  "track": { "...meta Track": "..." }
}
```

| Поле | Тип | Описание |
| --- | --- | --- |
| `item_id` | `UUIDv7` | Id строки элемента (его же используют в `cursor_id`). |
| `track_id` | `UUIDv7` | Id трека. |
| `position` | `integer` | Порядок в плейлисте — задаёт очередь воспроизведения. |
| `added_at` | `ISO 8601` | Дата добавления. |
| `track` | [Track](../../objects/track.md) | Meta трека (недоступные ему треки опускаются). |

Массив отдаётся в порядке добавления (`item_id`), фактический порядок
воспроизведения задают `position`: клиент выстраивает строки по этому полю.
Пагинация — как в списках раздела (`"prev"` — старше `cursor_id`).

## `[music-playlist]: add item` — добавить трек

```json
{ "playlist_id": "UUIDv7", "track_id": "UUIDv7" }
```

*Только владелец плейлиста*; трек должен быть открыт запросившему
(публичный, свой либо по приглашению). Позиция — в конец. Повторное
добавление идемпотентно. Ответ — пустой. Ошибки: `ACCESS_DENIED`,
`TRACK_ID_REQUIRED`.

## `[music-playlist]: remove item` — убрать трек

```json
{ "playlist_id": "UUIDv7", "track_id": "UUIDv7" }
```

*Только владелец плейлиста.* Удаляет строку связки — сам трек и плейлист
остаются. Позиции остальных не пересчитываются (пропуски порядка не
мешают). Ответ — пустой. Ошибка: `ITEM_NOT_FOUND`.

## `[music-playlist]: reorder items` — изменить порядок

```json
{
  "playlist_id": "UUIDv7",
  "items": [ { "track_id": "UUIDv7", "position": 0 }, { "track_id": "UUIDv7", "position": 1 } ]
}
```

*Только владелец плейлиста.* `items` — 1–2000 элементов: `position` —
целое ≥ 0. Можно передавать часть списка (например, пару при обмене
соседних строк) — обновятся только переданные позиции, чужие и
несуществующие строки не затрагиваются. Ответ — пустой.

## `[music-playlist]: get upload thumb url` — ссылка для загрузки обложки

```json
{ "playlist_id": "UUIDv7", "file_name": "cover.jpg", "mime_type": "image/jpeg", "size": 102400 }
```

*Только владелец.* Ответ — цели загрузки: `{ "targets": [...], "document_id": "UUIDv7" }` —
**только оригинал** (см. [руководство по файлам](../../guides/upload.md)).

## `[music-playlist]: save thumb` — сохранить обложку

```json
{ "document_id": "UUIDv7", "playlist_id": "UUIDv7" }
```

*Только владелец.* Ответ — объект [File](../../objects/file.md) обложки.

## `[music-playlist]: remove thumb` — снять обложку

```json
{ "playlist_id": "UUIDv7" }
```

*Только владелец.* Идемпотентно. Ответ — пустой.

## `[music-playlist]: create invite` — приглашение

```json
{ "playlist_id": "UUIDv7", "name": "Команде", "max_users": 0 }
```

*Только владелец.* Приглашение делает приватный плейлист доступным
вошедшему по ссылке. `max_users`: `0` — без лимита, диапазон 0–1000.
Ответ — объект [Invite](../../objects/invite.md).

## `[music-playlist]: get invites` — список приглашений

```json
{ "playlist_id": "UUIDv7", "direction": "next", "cursor_id": null, "offset": 35 }
```

*Только владелец.* `offset` — диапазон 1–300. Ответ — массив
[Invite](../../objects/invite.md) **и** поле `has_more: boolean`.

## `[music-playlist]: remove invite` — отозвать приглашение

```json
{ "playlist_id": "UUIDv7", "invite_id": "UUIDv7" }
```

*Только владелец.* Ответ — пустой. Ошибка: `INVITE_NOT_FOUND`.

## `[music-playlist]: subscribe with invite` — вход по приглашению

```json
{ "playlist_id": "UUIDv7", "invite": "ссылка_из_invite" }
```

Открывает приватный плейлист вошедшему по ссылке (повторный вход — no-op).
Ссылку получите из объекта Invite (поле `url` либо `link`), сам факт
просмотра сведений — событие `[invite]: get info`.

Ответ — пустой. Ошибки: `INVITE_REQUIRED`, `INVITE_EXPIRED`,
`INVITE_MAX_USES_EXCEEDED`, `INVITE_ENTITY_MISMATCH`, `ACCESS_DENIED`
(плейлист удалён или недоступен).
