# Track — трек в библиотеке

Запись загруженного трека. Управление — [music.md](../websocket/client-to-server/music.md),
плейлисты — [MusicPlaylist](./music_playlist.md).

## `get_meta`

```json
{
  "id": "UUIDv7",
  "title": "Горький вкус",
  "artist": "Султан Лагучев",
  "is_public": true,
  "created_at": "2026-09-21T12:34:56.789Z",
  "owner_id": "UUIDv7",
  "document_id": "UUIDv7",
  "is_bot": false,
  "bot_owner_id": null,
  "created_display_name": "Иван Петров",
  "file": { "...File": "...", "token": "JWT для чтения" }
}
```

| Поле | Тип | Описание |
| --- | --- | --- |
| `title` | `string` | Название, 1–128 символов. |
| `artist` | `string \| null` | Исполнитель: поле записи либо тег из файла. |
| `is_public` | `boolean` | Публичность: видно всем в разделе. Влияет только на библиотеку — файлы, уже поделенные в чатах, остаются доступными (см. `[message]: share document`). |
| `owner_id` | `UUIDv7` | Владелец. |
| `document_id` | `UUIDv7` | Документ аудиофайла. |
| `created_display_name` | `string` | Имя автора (у бота — его `link`). |
| `is_bot` / `bot_owner_id` | `boolean` / `UUIDv7 \| null` | Автор — бот и его владелец. |
| `file` | [File](./file.md) | Файл трека: `token`, `mime_type`, `metadata` (теги, обложка, осциллограмма, длительность). |

## Воспроизведение

Файл читается по адресу хранилища из `file.id` с `file.token`
(см. [HTTP storage](../http/storage.md)):

- без параметров — оригинал аудио для плеера;
- `size=<ширина>` — превью обложки из `file.metadata.thumbnails`.

Обложка трека — встроенная картинка альбома: она обработана сервером и
лежит в `file.metadata.thumbnails` (превью по ширинам, например 400/800).
Список может быть пустым: маленькому изображению превью не нужны.
`file.metadata.wave_form` — осциллограмма (список амплитуд 0..1),
`file.metadata.tags` — теги контейнера (`title`, `artist`, `album`),
`file.metadata.original.duration` — длительность в секундах.

Отсутствие `file` у записи означает, что файл недоступен — такую запись
сервер в списках не отдаёт.

Строка содержимого плейлиста оборачивает Track полями `item_id`,
`position`, `added_at` — см. [MusicPlaylist](./music_playlist.md).
