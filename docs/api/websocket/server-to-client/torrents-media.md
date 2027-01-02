# torrents-media — обновления торрентов (S2C)

События `[torrents-media]`, которые сервер шлёт клиенту самостоятельно.
Команда добавления описана в
[client-to-server/torrents-media.md](../client-to-server/torrents-media.md).

## `[torrents-media]: torrent updated` — обновление карточки торрента

Доставляется владельцу торрента (личная комната `user::<user_id>`) после
того, как сервер уточнил данные карточки — в частности, когда для
magnet-ссылки загружены метаданные и заполнен список файлов.

`data` — карточка [Torrent](../../objects/torrent.md) с полем `files`
(та же форма, что у элементов `get library`). Клиенту достаточно заменить
карточку с этим `id` в своем списке.

## `[torrents-media]: stream updated` — уточнение данных стрима файла

Доставляется пользователю (личная комната `user::<user_id>`), который
запросил `[torrents-media]: get stream` и получил ответ до завершения
фоновой пробы файла. Когда проба завершена, сервер присылает уточнённые
звуковые дорожки и медиаданные файла.

```json
{
  "file_id": "UUIDv7",
  "audio_tracks": [
    { "index": 0, "title": "Дубляж", "language": "rus", "path": null, "file_index": null },
    { "index": 1, "title": "Оригинал", "language": "eng", "path": null, "file_index": null }
  ],
  "media": {
    "duration_ms": 8325000,
    "width": 1920,
    "height": 1080,
    "video_codec": "H.264",
    "audio_codec": "AC3",
    "audio_channels": 6
  }
}
```

| Поле | Тип | Описание |
| --- | --- | --- |
| `file_id` | `UUIDv7` | Id файла торрента. |
| `audio_tracks` | `array` | Уточнённые звуковые дорожки в той же форме, что у `get stream`. |
| `media` | `object` | Уточнённые медиаданные файла (поля — как у `media` в `get stream`). |

Клиенту следует обновить данные открытого файла с этим `file_id`: список
`audio_tracks` (меню «Звук») и медиаданные, не перезапуская воспроизведение.
