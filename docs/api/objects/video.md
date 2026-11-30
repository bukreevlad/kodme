# Video — видео в библиотеке

Запись загруженного видео. Управление — [videos.md](../websocket/client-to-server/videos.md),
плейлисты — [Playlist](./playlist.md).

## `get_meta`

```json
{
  "id": "UUIDv7",
  "title": "Мое видео",
  "about": null,
  "is_public": true,
  "source": "upload",
  "broadcast_id": null,
  "created_at": "2026-09-21T12:34:56.789Z",
  "owner_id": "UUIDv7",
  "document_id": "UUIDv7",
  "thumbnail_document_id": null,
  "is_bot": false,
  "bot_owner_id": null,
  "created_display_name": "Иван Петров",
  "thumbnail": null,
  "file": { "...File": "...", "token": "JWT для чтения" }
}
```

| Поле | Тип | Описание |
| --- | --- | --- |
| `title` | `string` | Название, 1–128 символов. |
| `about` | `string \| null` | Описание, до 255 символов. |
| `is_public` | `boolean` | Публичность: видно всем в разделе. Влияет только на библиотеку — файлы, уже поделенные в чатах, остаются доступными (см. `[message]: share document`). |
| `source` | `string` | Происхождение: `"upload"` — загрузка, `"recording"` — запись трансляции (когда запись эфиров доступна). |
| `broadcast_id` | `UUIDv7 \| null` | Исходная трансляция (для `source: "recording"`). |
| `owner_id` | `UUIDv7` | Владелец. |
| `document_id` | `UUIDv7` | Документ файла видео. |
| `created_display_name` | `string` | Имя автора (у бота — его `link`). |
| `is_bot` / `bot_owner_id` | `boolean` / `UUIDv7 \| null` | Автор — бот и его владелец. |
| `thumbnail` | [File](./file.md) \| `null` | Обложка (если задана). |
| `file` | [File](./file.md) | Файл видео: `token`, `mime_type`, `metadata` (превью, длительность, `renditions` — качества). |

## Воспроизведение

Файл читается по адресу хранилища из `file.id` с `file.token`
(см. [HTTP storage](../http/storage.md)): параметр `rendition=<метка>`
отдаёт качество из `file.metadata.renditions`, `size=<ширина>` — превью.
Отсутствие `file` у записи означает, что файл недоступен — такую запись
сервер в списках не отдаёт.

Строка содержимого плейлиста оборачивает Video полями `item_id`,
`position`, `added_at` — см. [Playlist](./playlist.md).
