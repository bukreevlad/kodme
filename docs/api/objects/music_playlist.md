# MusicPlaylist — музыкальный плейлист

Упорядоченный список треков. Управление —
[music-playlists.md](../websocket/client-to-server/music-playlists.md),
треки — [Track](./track.md).

## `get_meta`

```json
{
  "id": "UUIDv7",
  "name": "Мой плейлист",
  "about": null,
  "is_public": false,
  "created_at": "2026-09-21T12:34:56.789Z",
  "owner_id": "UUIDv7",
  "is_bot": false,
  "bot_owner_id": null,
  "created_display_name": "Иван Петров",
  "items_count": 3,
  "thumbnail": null,
  "top_tracks": [
    {
      "track_id": "UUIDv7",
      "document_id": "UUIDv7",
      "token": "JWT для чтения",
      "thumbnails": [ { "width": 400, "...": "..." } ]
    }
  ]
}
```

| Поле | Тип | Описание |
| --- | --- | --- |
| `name` | `string` | Название, 2–128 символов. |
| `about` | `string \| null` | Описание, до 255 символов. |
| `is_public` | `boolean` | Публичность: видно всем в разделе. |
| `owner_id` | `UUIDv7` | Владелец. |
| `items_count` | `integer` | Число треков **доступных запрашивающему** (чужие приватные не считаются). |
| `thumbnail` | [File](./file.md) \| `null` | Обложка (если задана). |
| `top_tracks` | массив | Первые 4 доступных трека (порядок по `position`): `track_id`, `document_id`, `token` и `thumbnails` обложек — для сетки превью карточки. Только треки, доступные запрашивающему; у записи без треков — пустой массив. |
| `created_display_name` | `string` | Имя автора (у бота — его `link`). |

## Строка содержимого

Элемент плейлиста в ответе `[music-playlist]: get items`:

```json
{
  "item_id": "UUIDv7",
  "track_id": "UUIDv7",
  "position": 0,
  "added_at": "2026-09-21T12:34:56.789Z",
  "track": { "...meta Track": "..." }
}
```

`position` — порядок воспроизведения (меняется событием
`[music-playlist]: reorder items`); массив строк отдаётся в порядке добавления,
клиент выстраивает строки по `position`.
