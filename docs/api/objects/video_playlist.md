# VideoPlaylist — плейлист видео

Упорядоченный список видео. Управление — [video-playlists.md](../websocket/client-to-server/video-playlists.md),
видео — [Video](./video.md).

## `get_meta`

```json
{
  "id": "UUIDv7",
  "name": "Мой плейлист",
  "about": null,
  "is_public": false,
  "created_at": "2026-09-21T12:34:56.789Z",
  "owner_id": "UUIDv7",
  "thumbnail_document_id": null,
  "is_bot": false,
  "bot_owner_id": null,
  "created_display_name": "Иван Петров",
  "items_count": 3,
  "thumbnail": null,
  "top_videos": [
    {
      "video_id": "UUIDv7",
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
| `items_count` | `integer` | Число видео **доступных запрашивающему** (чужие приватные не считаются). |
| `thumbnail` | [File](./file.md) \| `null` | Обложка (если задана). |
| `top_videos` | массив | Первые 4 доступных видео (порядок по `position`): `video_id` и обложка (`document_id`, `token`, `thumbnails` — документ-обложка видео либо превью файла) — для сетки превью карточки. Только видео, доступные запрашивающему; у записи без видео — пустой массив. |
| `created_display_name` | `string` | Имя автора (у бота — его `link`). |

## Строка содержимого

Элемент плейлиста в ответе `[video-playlist]: get items`:

```json
{
  "item_id": "UUIDv7",
  "video_id": "UUIDv7",
  "position": 0,
  "added_at": "2026-09-21T12:34:56.789Z",
  "video": { "...meta Video": "..." }
}
```

`position` — порядок воспроизведения (меняется событием
`[video-playlist]: reorder items`); массив строк отдаётся в порядке добавления,
клиент выстраивает строки по `position`.
